### Keyboard Layout Toggle Fix — Troubleshooting

Use this guide if Alt+Shift toggling or input sources do not behave as expected after running `keyboard_zorin_fix.sh`.

---

#### Quick checks

1) Confirm required utilities are available:

```bash
command -v dconf && command -v gsettings && command -v dbus-run-session
```

2) Verify dconf keys for the current user:

```bash
gsettings get org.gnome.desktop.input-sources sources
gsettings get org.gnome.desktop.input-sources xkb-options
gsettings get org.gnome.desktop.wm.keybindings switch-input-source
gsettings get org.gnome.desktop.wm.keybindings switch-input-source-backward
```

3) Verify system defaults exist and are compiled:

```bash
test -f /etc/dconf/profile/user && echo OK || echo Missing
sudo test -f /etc/dconf/db/local.d/00-input-alt-shift && echo OK || echo Missing
```

If you edit system defaults, recompile:

```bash
sudo dconf update
```

4) Log out and back in to reload GNOME keybindings.

---

#### Common issues

- GNOME extensions override keybindings
  - Temporarily disable extensions and test again.
  - Check `gnome-tweaks` Keyboard & Extensions settings.

- Wayland vs X11 session differences
  - Ensure you are using a standard GNOME session.
  - Log out and choose GNOME (Wayland or Xorg) consistently.

- Other software rewrites keyboard config
  - Tools like `ibus`, language tools, or vendor utilities may alter keybindings; rerun the script after changes.

- Existing users not updated
  - Ensure each `/home/<user>` is a valid account; the script skips non-user dirs.
  - Rerun the script after adding new users to apply settings.

---

#### Reverting changes

1) Restore default GNOME toggle (Super+Space) for current user:

```bash
dconf reset /org/gnome/desktop/wm/keybindings/switch-input-source
dconf reset /org/gnome/desktop/wm/keybindings/switch-input-source-backward
```

2) Remove user-level input source override (keeps layouts as configured by system):

```bash
dconf reset /org/gnome/desktop/input-sources/sources
dconf reset /org/gnome/desktop/input-sources/xkb-options
```

3) Remove system defaults file and recompile:

```bash
sudo rm -f /etc/dconf/db/local.d/00-input-alt-shift
sudo dconf update
```

4) Optionally restore `/etc/default/keyboard` to distribution defaults (example for US only):

```bash
sudo bash -c 'cat >/etc/default/keyboard <<EOF
XKBMODEL="pc105"
XKBLAYOUT="us"
XKBVARIANT=""
XKBOPTIONS=""
BACKSPACE="guess"
EOF'
sudo dpkg-reconfigure -f noninteractive keyboard-configuration || true
sudo systemctl restart keyboard-setup || true
```

---

#### Getting more info

- Inspect effective values using `dconf dump`:

```bash
dconf dump /org/gnome/desktop/input-sources/
dconf dump /org/gnome/desktop/wm/keybindings/
```

- Explore keys interactively with `dconf-editor` (GUI).

- Check GNOME Shell logs for keybinding errors or conflicts:

```bash
journalctl --user -b | grep -i gnome | cat
```

