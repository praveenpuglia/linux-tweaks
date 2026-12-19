# herdr tab names that follow what's running

**Problem:** [herdr](https://github.com/herdrdev/herdr) (the agent-aware terminal multiplexer) names a tab once, when you create it, and never changes it. A tab where you started Claude Code stays "zsh" or whatever you typed, so with a few agents open you can't tell the tabs apart. herdr 0.9 has no setting to name tabs automatically.

## How it works

`herdr-tab-titles` is a small watcher that runs as a systemd user service. Every 2 seconds it asks herdr (through its CLI, over herdr's local socket) for the tabs and panes, and renames each tab after its focused pane:

1. **An agent is running** (Claude Code, Codex, etc.): the agent's terminal title. For Claude Code that's the session name, e.g. "Fix login redirect".
2. **A program is running**: the program's name, e.g. `npm` or `nvim`.
3. **The shell is idle**: the folder name, or `~` in your home folder.

Names are cut to 32 characters. If you rename a tab yourself (prefix, then Shift+T), the watcher sees that the name isn't the one it set and leaves that tab alone.

It needs only Python 3 and the `herdr` binary, found on `PATH` or in `~/.local/bin`.

## Install

```bash
install -Dm755 herdr-tab-titles ~/.local/bin/herdr-tab-titles
install -Dm644 herdr-tab-titles.service ~/.config/systemd/user/herdr-tab-titles.service
systemctl --user daemon-reload
systemctl --user enable --now herdr-tab-titles
```

New tabs no longer need a name typed in, so turn herdr's prompt off. In `~/.config/herdr/config.toml`, add to the existing `[ui]` section (a second `[ui]` header is a config error):

```toml
[ui]
prompt_new_tab_name = false
```

Then `herdr config check && herdr server reload-config`.

## Check

```bash
herdr-tab-titles --test                        # self-check, prints "ok"
herdr-tab-titles --once                        # rename once by hand
herdr tab list                                 # labels should match what's running
journalctl --user -u herdr-tab-titles -o cat   # errors, if any
```

## Gotchas

- **Your own names are forgotten when herdr restarts.** The watcher keeps track of hand-renamed tabs in memory only, so after a herdr server restart (or a restart of the service) it names those tabs automatically again.
- **Split tabs follow the focused pane**, so the name changes as you move between panes.
- **It doesn't start herdr.** With no herdr server running, the CLI calls just fail and the watcher tries again 2 seconds later.

## Uninstall

```bash
systemctl --user disable --now herdr-tab-titles
rm ~/.local/bin/herdr-tab-titles ~/.config/systemd/user/herdr-tab-titles.service
```

Then remove `prompt_new_tab_name = false` from the herdr config if you want the name prompt back.
