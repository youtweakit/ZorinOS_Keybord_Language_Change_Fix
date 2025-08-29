## ZorinOS Keyboard Layout Switch Fix

This document provides comprehensive documentation for the public interface of the repository's script `keyboard_zorin_fix.sh`. It explains what the script does, how to use it safely, and how to troubleshoot or revert changes.

### What the script does

- **Goal**: Change the GNOME keyboard layout switch shortcut from WIN+SPACE to the classic ALT+SHIFT.
- **Scope**:
  - Sets system-wide defaults using dconf system database (`/etc/dconf/db/local.d`).
  - Applies the settings for the current user.
  - Applies the settings for all existing users on the machine.
  - Cleans legacy XKB toggles in `/etc/default/keyboard` and restarts related services.
- **Effect**:
  - Input sources are set to `US` and `RU`.
  - Hotkeys configured:
    - `switch-input-source`: `<Alt>Shift_L`, `<Alt>Shift_R`
    - `switch-input-source-backward`: `<Shift>Alt_L`, `<Shift>Alt_R`

### Public interface (CLI)

- **Entrypoint**: `./keyboard_zorin_fix.sh`
- **Arguments/flags**: None. The script is designed to be run as-is.
- **Exit codes**:
  - `0` on success
  - Non-zero if a required utility is missing or a step fails (with `set -euo pipefail`)
- **Output**: Structured progress messages `[n/7]` describing each step.

### Prerequisites

- Linux distribution with GNOME (tested on ZorinOS based on Ubuntu).
- Utilities available on the system:
  - `dconf`, `gsettings`, `dbus-run-session`
- Recommended tools (for manual inspection): `gnome-tweaks`, `dconf-editor`.

Install recommended tools on Debian/Ubuntu-based systems:

```bash
sudo apt update && sudo apt install -y gnome-tweaks dconf-editor
```

### Usage

Run the script from the repository root:

```bash
/bin/bash ./keyboard_zorin_fix.sh
```

What you will see:

```text
[1/7] Checking utilities...
[2/7] Preparing dconf profile and system defaults...
[3/7] Compiling dconf system defaults...
[4/7] Cleaning /etc/default/keyboard from old XKB toggles...
[5/7] Applying for CURRENT user...
[6/7] Applying for all existing users...
[7/7] Done.
Please relogin to GNOME (log out and back in) for hotkeys to take effect.
```

After completion, log out and back in for hotkeys to take full effect.

### Security and permissions

- The script requires `sudo` privileges for system-wide configuration steps (creating `/etc/dconf` entries, editing `/etc/default/keyboard`, restarting services).
- Per-user changes are applied under each user's context using `dbus-run-session`.

### Idempotency and safety

- The script is designed to be safely re-runnable. Running it multiple times will reapply the same settings.
- It does not remove user-specific customizations outside of the settings listed above.

### Detailed step breakdown

1) Check required utilities exist.
2) Ensure `/etc/dconf/profile/user` includes `system-db:local` and create `/etc/dconf/db/local.d/00-input-alt-shift` with desired defaults.
3) Run `sudo dconf update` to compile system defaults.
4) Reset `XKBOPTIONS` in `/etc/default/keyboard`, reconfigure and restart keyboard services.
5) Apply GNOME dconf keys for the current user.
6) Apply the same keys for all existing users using their own bus sessions.
7) Print instructions to relogin.

### Examples

- Basic run:

```bash
/bin/bash ./keyboard_zorin_fix.sh
```

- Run with explicit shell and capture logs:

```bash
bash -x ./keyboard_zorin_fix.sh | tee fix-keyboard.log
```

### Compatibility

- Tested on ZorinOS (GNOME) derived from Ubuntu.
- Should work on other GNOME-based distributions that use dconf and the same key paths.

### Known implications

- Default ZorinOS keyboard shortcuts related to layout switching may no longer work after applying these changes, since they are replaced with ALT+SHIFT.

### Troubleshooting

- Missing utilities error:
  - Install them: `sudo apt install -y dconf-cli dbus-x11`
- Keys did not take effect immediately:
  - Log out and back into your GNOME session.
  - Verify values using:

```bash
dconf read /org/gnome/desktop/input-sources/sources
dconf read /org/gnome/desktop/input-sources/xkb-options
dconf read /org/gnome/desktop/wm/keybindings/switch-input-source
dconf read /org/gnome/desktop/wm/keybindings/switch-input-source-backward
```

- Verify system defaults file is present:

```bash
sudo grep -R "\[org/gnome/desktop/input-sources\]" -n /etc/dconf/db/local.d || true
```

### Reverting the changes

To restore GNOME defaults for the current user:

```bash
dconf reset -f /org/gnome/desktop/wm/keybindings/
dconf reset -f /org/gnome/desktop/input-sources/
```

To remove system-wide defaults added by this script:

```bash
sudo rm -f /etc/dconf/db/local.d/00-input-alt-shift
sudo dconf update
```

Optionally, restore `/etc/default/keyboard` from a backup if you had one, or leave `XKBOPTIONS` empty as the script sets.

### Internal API surface (for maintainers)

While this repository does not expose libraries or modules, the script follows a clear sequence and provides a stable entrypoint for automation tools that need to ensure ALT+SHIFT behavior. Wrapping it from configuration management tools (e.g., Ansible) can be done by executing the script as a command and checking for exit code `0`.

