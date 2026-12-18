# Android emulator on the E-cores

**Problem:** on an Intel hybrid CPU (performance + efficiency cores), the Android emulator spreads over every core, including the P-cores. Builds, the editor, the browser and Metro end up competing with it, and the fans spin up.

Pinning it with `taskset -c <E-cores> emulator ...` works only for that one command. Android Studio's Device Manager, `react-native run-android`, Expo, scripts and coding agents start the emulator their own way (often `nohup`, or the full `$ANDROID_HOME/emulator/emulator` path), so a shell alias or wrapper misses them.

## How it works

`emulator-ecores` is a small watcher that runs as a systemd user service. Every 3 seconds it looks for `qemu-system-*` processes, which is what the emulator actually runs as. If any of their threads may run outside the E-cores, it pins the whole process (all threads) to the E-cores with `taskset -a`. Threads the emulator starts later inherit the pinning, so each emulator is normally pinned once, within a few seconds of starting.

The E-core list comes from the kernel (`/sys/devices/cpu_atom/cpus`), so nothing is hardcoded. On a Core Ultra laptop that list leaves out the low-power E-cores (`/sys/devices/cpu_lowpower/cpus`), which are too slow for the emulator anyway. Check yours:

```bash
for t in core atom lowpower; do echo "$t: $(cat /sys/devices/cpu_$t/cpus 2>/dev/null)"; done
# e.g.  core: 0-5   atom: 6-13   lowpower: 14-15
```

It's worth also lowering the emulator's virtual CPU count so it fits on the E-cores comfortably. In the AVD's `config.ini` (`~/.android/avd/<name>.avd/config.ini`), or Device Manager → Edit → Advanced → Multi-core CPU:

```ini
hw.cpu.ncore=4
```

## Install

```bash
install -Dm755 emulator-ecores ~/.local/bin/emulator-ecores
install -Dm644 emulator-ecores.service ~/.config/systemd/user/emulator-ecores.service
systemctl --user daemon-reload
systemctl --user enable --now emulator-ecores
```

## Check

Start an emulator any way you like, wait a few seconds, then:

```bash
taskset -cp $(pgrep '^qemu-system-')        # should list only the E-cores, e.g. 6-13
journalctl --user -u emulator-ecores -o cat  # "pinned ... to CPUs 6-13"
```

To run it once by hand, without the service: `emulator-ecores --once`.

## Tuning

Set these with `systemctl --user edit emulator-ecores`:

```ini
[Service]
Environment=EMULATOR_CPUS=6-13
Environment=EMULATOR_ECORES_INTERVAL=3
```

| Variable | Default | Meaning |
|---|---|---|
| `EMULATOR_CPUS` | the kernel's E-core list | CPUs to keep the emulator on. Required on CPUs without `/sys/devices/cpu_atom` (AMD, older Intel) |
| `EMULATOR_ECORES_INTERVAL` | `3` | Seconds between checks |

## Gotchas

- **Pin, don't starve.** Give the emulator at least as many E-cores as its `hw.cpu.ncore`, or it'll feel slower than before.
- **You can still move it back.** If you widen an emulator's affinity by hand while the service runs, the service pins it again within a few seconds. Stop the service first if you want it on all cores.
- **Other qemu VMs** (`qemu-system-*` from virt-manager, GNOME Boxes, etc.) get pinned too. Stop the service while you use those, or change the `pgrep` pattern in the script.

## Uninstall

```bash
systemctl --user disable --now emulator-ecores
rm ~/.local/bin/emulator-ecores ~/.config/systemd/user/emulator-ecores.service
```
