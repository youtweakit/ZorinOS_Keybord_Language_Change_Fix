### Keyboard Layout Toggle Fix — API Reference

This repository provides a single, non-interactive Bash script `keyboard_zorin_fix.sh` that configures GNOME on ZorinOS (and compatible GNOME-based systems) to switch keyboard layouts with Alt+Shift instead of Super+Space. It also standardizes the layouts to English (US) and Russian.

The script is designed to be idempotent: running it multiple times reapplies the same settings without harm.

---

#### Invocation

```bash
bash ./keyboard_zorin_fix.sh
```

- No flags or arguments are supported.
- Prints clearly delineated steps `[1/7] ... [7/7]` to stdout.
- Requires the ability to perform `sudo` for system-wide changes.

Exit status:
- `0` on success
- Non-zero on error (the script uses `set -euo pipefail`)

---

#### Requirements

- OS: ZorinOS (GNOME) or other GNOME-based distributions
- Desktop: GNOME Shell with `dconf`
- Utilities (validated at runtime): `dconf`, `gsettings`, `dbus-run-session`
- Privileges: `sudo` access for system configuration

Recommended packages (by distribution family):
- Ubuntu/Zorin/Pop!_OS: `sudo apt install dconf-cli dbus-user-session gnome-tweaks dconf-editor`

---

#### What the script changes

1) Ensures a system dconf profile is present

- Creates `/etc/dconf/profile/user` if missing with:

```
user-db:user
system-db:local
```

2) Defines system-wide defaults in `/etc/dconf/db/local.d/00-input-alt-shift`

```
[org/gnome/desktop/input-sources]
sources=[('xkb','us'),('xkb','ru')]
xkb-options=@as []

[org/gnome/desktop/wm/keybindings]
switch-input-source=['<Alt>Shift_L','<Alt>Shift_R']
switch-input-source-backward=['<Shift>Alt_L','<Shift>Alt_R']
```

- Compiles system defaults with: `sudo dconf update`

3) Cleans legacy XKB toggles in `/etc/default/keyboard`

- If present, rewrites `XKBOPTIONS=""`
- If absent, creates a sane default file (US and RU layouts) and reconfigures keyboard:
  - `sudo dpkg-reconfigure -f noninteractive keyboard-configuration`
  - `sudo systemctl restart keyboard-setup`

4) Applies settings to the current user (user dconf database)

```
dconf write /org/gnome/desktop/input-sources/xkb-options "@as []"
dconf write /org/gnome/desktop/input-sources/sources "[(\'xkb\',\'us\'),(\'xkb\',\'ru\')]"
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Alt>Shift_L','<Alt>Shift_R']"
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source-backward "['<Shift>Alt_L','<Shift>Alt_R']"
```

5) Applies settings to all existing users on the system

- Iterates over `/home/*` and, for each valid user account, runs the same `dconf write` commands in a per-user DBus session:

```
sudo -u "$user" dbus-run-session -- bash -lc "... dconf write ..."
```

---

#### Scope and impact

- System defaults: Affect new logins and future users by way of the `system-db:local` dconf database.
- Current user: Immediate user-level overrides are applied.
- Existing users: Current settings are written so users do not need to log in for the first time to inherit defaults.
- A log out/in is recommended for hotkeys to take effect in GNOME Shell.

Changes you should expect:
- Keyboard layout switch shortcuts become: `Alt+Shift` (both left/right variants supported)
- GNOME input source list becomes exactly: US English and Russian
- XKB options are cleared at both system and user level to prevent conflicts

Limitations:
- Existing custom input sources and related keybindings will be overwritten.
- The layout list is fixed to `us,ru` by default.

---

#### Files and keys modified

System files:
- `/etc/dconf/profile/user` (created if missing)
- `/etc/dconf/db/local.d/00-input-alt-shift` (created/overwritten)
- `/etc/default/keyboard` (normalized)

dconf keys:
- `/org/gnome/desktop/input-sources/sources`
- `/org/gnome/desktop/input-sources/xkb-options`
- `/org/gnome/desktop/wm/keybindings/switch-input-source`
- `/org/gnome/desktop/wm/keybindings/switch-input-source-backward`

---

#### Idempotency and safety

- The script is safe to re-run. It will reapply the same values.
- Because it uses `set -euo pipefail`, it exits on the first failure, preventing partial application in most error scenarios.

---

#### Example run output

```
[1/7] Checking utilities...
[2/7] Preparing dconf profile and system defaults...
[3/7] Compiling dconf system defaults...
[4/7] Cleaning /etc/default/keyboard from old XKB toggles...
[5/7] Applying for CURRENT user...
[6/7] Applying for all existing users...
[7/7] Done.
Please relogin to GNOME (log out and back in) for hotkeys to take effect.
```

---

#### Customization (advanced)

To change layouts from US/RU to another pair (example: US and DE) after running the script, you can update the keys manually:

```bash
dconf write /org/gnome/desktop/input-sources/sources "[(\'xkb\',\'us\'),(\'xkb\',\'de\')]"
```

To set a different toggle (example: Ctrl+Shift):

```bash
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Control>Shift_L','<Control>Shift_R']"
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source-backward "['<Shift>Control_L','<Shift>Control_R']"
```

