# CLI: keyboard_zorin_fix.sh

This repository exposes a single public command-line script that applies system and user-level settings to change the GNOME keyboard layout switch shortcut to Alt+Shift on Zorin OS (and generally GNOME-based systems).

## Overview

- Changes system dconf defaults to set layouts to `us` and `ru`, and sets input switch shortcuts to Alt+Shift.
- Cleans and reconfigures `/etc/default/keyboard` to avoid conflicting XKB toggles.
- Applies the same settings for the current user and iterates over existing users in `/home/*` to apply user-level dconf writes.
- Compiles dconf database and restarts keyboard services where applicable.

## Requirements

System utilities required by the script:

- `dconf`
- `gsettings`
- `dbus-run-session`

Administrative privileges are needed because the script writes to `/etc/dconf`, `/etc/default/keyboard`, and restarts system services. It also writes user-level settings for each user on the system.

## Installation

No installation is required; clone or download the repository and run the script directly.

```bash
git clone https://example.com/your/repo.git
cd repo
sudo /bin/bash ./keyboard_zorin_fix.sh
```

## Usage

Run the script with bash. Use `sudo` to ensure system-level changes can be applied:

```bash
sudo /bin/bash ./keyboard_zorin_fix.sh
```

### What the script does, step by step

1. Checks required binaries (`dconf`, `gsettings`, `dbus-run-session`).
2. Creates `/etc/dconf/db/local.d` and `/etc/dconf/profile` if missing; ensures `system-db:local` is present in `/etc/dconf/profile/user`.
3. Writes system defaults at `/etc/dconf/db/local.d/00-input-alt-shift`:
   - `org/gnome/desktop/input-sources` → sources = `us, ru`; `xkb-options = []`
   - `org/gnome/desktop/wm/keybindings` → sets Alt+Shift switching bindings
4. Runs `sudo dconf update` to compile the system database.
5. Cleans `/etc/default/keyboard` by setting `XKBOPTIONS=""`, ensures sane defaults for layout and model, then runs:
   - `dpkg-reconfigure -f noninteractive keyboard-configuration`
   - `systemctl restart keyboard-setup`
6. Applies the same settings for the current user via `dconf write`.
7. Iterates over `/home/*` to apply the same `dconf write` commands for each existing user using `dbus-run-session`.
8. Prints a completion message and instructs to relogin to GNOME.

## Interface

The script is a CLI with no arguments. Invocation:

```bash
keyboard_zorin_fix.sh
```

### Parameters

- None

### Return codes

- `0`: success
- `1`: missing required utility or other error

### Idempotency

The script can be run multiple times without adverse effects; it will converge the system and user dconf keys to the desired values.

## Outputs

The script prints progress messages such as `[1/7] Checking utilities...` and any missing utility message will abort execution with exit status 1. At the end, it prompts to relogin for changes to take effect.

## Side Effects and Notes

- System defaults are changed globally for all users via dconf system-db.
- Default keyboard configuration in `/etc/default/keyboard` is sanitized; any XKB toggles set previously may be cleared.
- Zorin OS default keyboard shortcuts might no longer work as originally configured.
- A GNOME session relogin is required for hotkey changes to take effect.

## Examples

Run on a fresh Zorin OS install to set Alt+Shift switching for all users:

```bash
sudo /bin/bash ./keyboard_zorin_fix.sh
```

Verify settings for the current user after running:

```bash
dconf read /org/gnome/desktop/wm/keybindings/switch-input-source
# Expected: ['<Alt>Shift_L', '<Alt>Shift_R']

dconf read /org/gnome/desktop/input-sources/sources
# Expected: [('xkb', 'us'), ('xkb', 'ru')]
```

Re-run safely if needed; the script is designed to be idempotent for the configured keys.

