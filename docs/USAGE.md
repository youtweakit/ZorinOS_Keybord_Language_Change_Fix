### Keyboard Layout Toggle Fix — Usage Guide

This guide explains how to run `keyboard_zorin_fix.sh` to switch GNOME keyboard layout toggling to Alt+Shift and standardize input sources to US and RU.

---

#### Prerequisites

- GNOME-based desktop environment (ZorinOS recommended)
- `sudo` privileges
- Packages:

```bash
sudo apt update
sudo apt install -y dconf-cli dbus-user-session gnome-tweaks dconf-editor
```

---

#### Download

Place the script in a working directory. Example using `curl`:

```bash
curl -L -o keyboard_zorin_fix.sh https://raw.githubusercontent.com/<your-user>/<your-repo>/main/keyboard_zorin_fix.sh
chmod +x keyboard_zorin_fix.sh
```

If you already cloned the repository, skip the download.

---

#### Run

```bash
bash ./keyboard_zorin_fix.sh
```

You will be prompted for your password for `sudo` actions.

Expected output resembles:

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

Log out and back in to ensure GNOME hotkeys are reloaded.

---

#### Verify

1) Check input sources:

```bash
gsettings get org.gnome.desktop.input-sources sources
# Expected: [('xkb', 'us'), ('xkb', 'ru')]
```

2) Check toggle bindings:

```bash
gsettings get org.gnome.desktop.wm.keybindings switch-input-source
gsettings get org.gnome.desktop.wm.keybindings switch-input-source-backward
# Expected to contain Alt+Shift combinations
```

3) Try switching layouts using Alt+Shift on your keyboard.

---

#### Examples

- Re-run safely to reapply settings:

```bash
bash ./keyboard_zorin_fix.sh
```

- Customize layouts (e.g., US + DE) after running:

```bash
dconf write /org/gnome/desktop/input-sources/sources "[(\'xkb\',\'us\'),(\'xkb\',\'de\')]"
```

- Change toggle to Ctrl+Shift:

```bash
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Control>Shift_L','<Control>Shift_R']"
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source-backward "['<Shift>Control_L','<Shift>Control_R']"
```

---

#### Notes

- This script overwrites existing GNOME input source lists and toggle bindings.
- System-wide defaults are set and user overrides are applied for current and existing users.
- After major GNOME upgrades, you may need to rerun the script.

