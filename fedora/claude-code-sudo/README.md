# Claude Code: sudo with a password dialog

**Problem:** Claude Code can't run `sudo`. It fails with "a terminal is required to read the password", even right after you've run `sudo` yourself in the same terminal.

## Why

- Claude Code runs each command without a terminal (no tty), so sudo has nowhere to ask for a password.
- sudo remembers your password per terminal, and Claude's commands don't run in yours, so authenticating in your shell doesn't carry over.

The usual workarounds give away too much: `NOPASSWD: ALL` or a global sudo timestamp hands passwordless root to anything running as you, `sudo claude` makes the whole session root, and pasting the password into the chat puts it in the transcript.

## Fix

```bash
./setup-claude-sudo
```

It detects GNOME or KDE from `XDG_CURRENT_DESKTOP` (or pass `--gnome` / `--kde`) and:

1. Installs the desktop's password dialog: `zenity` on GNOME, `ksshaskpass` on KDE.
2. Installs [`sudo-askpass`](sudo-askpass) to `~/.local/bin`, a small helper that sudo calls for the password. It uses the dialog that matches the running desktop.
3. Adds to `~/.claude/settings.json`, keeping everything else in it (a backup is saved as `settings.json.bak`):
   ```json
   {
     "env": { "SUDO_ASKPASS": "/home/you/.local/bin/sudo-askpass" },
     "permissions": { "ask": ["Bash(sudo:*)"] }
   }
   ```
4. Adds a note to `~/.claude/CLAUDE.md` telling Claude to use `sudo -A` and never handle the password itself.
5. Runs a test: a dialog appears, and after your password it checks that sudo got root. Skip it with `--no-test`.

Then restart Claude Code.

## What running a sudo command looks like

1. Claude proposes `sudo -A dnf install foo`.
2. Claude Code stops and asks you to approve that exact command. The `ask` rule makes this happen even if you've allowed Bash broadly; ask rules win over allow rules.
3. A password dialog opens. The password goes straight from the dialog to sudo, never through Claude.
4. The command runs. Cancel either step and nothing runs.

Each Claude command runs in a fresh shell, so expect the dialog every time. That's the point: no root is left cached for anything else to use.

If Claude forgets `-A`, plain `sudo` just fails for lack of a terminal. Nothing runs, so remind it.

## Limits

- Needs a graphical session. Start Claude Code from a terminal inside your desktop, not over SSH or from a tmux server started outside it, or the dialog has nowhere to appear (sudo then fails, which is safe).
- Running Claude Code with `--dangerously-skip-permissions` or in bypass mode skips the approval step, leaving the password dialog as the only check.
- If the test fails mentioning `requiretty`, a rule in `/etc/sudoers.d/` requires a terminal. Fedora doesn't ship one.

Written for Fedora 44 (sudo 1.9). The sudo flow, settings merge and uninstall were tested with stand-in dialogs; not yet confirmed on a real GNOME and KDE desktop.

## Undo

```bash
./setup-claude-sudo --uninstall
```

Removes the helper, the two settings and the CLAUDE.md note, and leaves anything else in those files alone. `zenity` or `ksshaskpass` stays installed.
