# Troubleshooting Guide - ZorinOS Keyboard Language Change Fix

This guide helps you resolve common issues when using the `keyboard_zorin_fix.sh` script.

## Common Issues

### 1. "Required utility: [utility_name]" Error

**Problem**: The script exits with an error message about missing utilities.

**Solution**: Install the missing dependencies:

```bash
# For dconf-related errors
sudo apt update
sudo apt install dconf-cli dconf-editor

# For gsettings-related errors
sudo apt install glib2.0-bin

# For general GNOME tools
sudo apt install gnome-tweaks

# Install all recommended packages at once
sudo apt install gnome-tweaks dconf-editor dconf-cli glib2.0-bin
```

**Verification**:
```bash
# Check if utilities are available
command -v dconf && echo "dconf: OK"
command -v gsettings && echo "gsettings: OK"
command -v dbus-run-session && echo "dbus-run-session: OK"
```

### 2. Permission Denied Errors

**Problem**: Script fails with permission errors when trying to modify system files.

**Symptoms**:
```
mkdir: cannot create directory '/etc/dconf/db/local.d': Permission denied
```

**Solutions**:

1. **Run with sudo** (recommended):
   ```bash
   sudo ./keyboard_zorin_fix.sh
   ```

2. **Check sudo privileges**:
   ```bash
   sudo -l
   # Should show sudo permissions
   ```

3. **Add user to sudo group** (if needed):
   ```bash
   sudo usermod -a -G sudo $USER
   # Log out and back in after this change
   ```

### 3. Changes Not Taking Effect

**Problem**: Script runs successfully but keyboard shortcuts don't change.

**Solutions**:

1. **Log out and back in** (most common solution):
   - Press `Ctrl+Alt+T` to open terminal
   - Run: `gnome-session-quit --logout`
   - Log back in

2. **Restart GNOME Shell** (alternative):
   - Press `Alt+F2`
   - Type `r` and press Enter
   - Or run: `busctl --user call org.gnome.Shell /org/gnome/Shell org.gnome.Shell Eval s 'Meta.restart("Restarting...")'`

3. **Full system restart**:
   ```bash
   sudo reboot
   ```

4. **Manual verification**:
   ```bash
   # Check if settings were applied
   dconf read /org/gnome/desktop/wm/keybindings/switch-input-source
   # Expected: ['<Alt>Shift_L', '<Alt>Shift_R']
   
   dconf read /org/gnome/desktop/input-sources/sources
   # Expected: [('xkb', 'us'), ('xkb', 'ru')]
   ```

### 4. Script Hangs or Takes Too Long

**Problem**: Script appears to hang during execution, especially at user application steps.

**Symptoms**:
- Script stops responding at "[6/7] Applying for all existing users..."
- No output for extended periods

**Solutions**:

1. **Check for user permission issues**:
   ```bash
   # Manually test user context switching
   sudo -u $USER dbus-run-session -- dconf read /
   ```

2. **Kill hung processes**:
   ```bash
   # Find and kill any hung dconf processes
   ps aux | grep dconf
   sudo killall dconf-service
   ```

3. **Run script in verbose mode**:
   ```bash
   # Add debugging to see what's happening
   bash -x ./keyboard_zorin_fix.sh
   ```

4. **Skip problematic users**:
   - Manually edit the script to exclude specific users if needed
   - Add user validation before processing

### 5. Conflicts with Existing Keyboard Settings

**Problem**: Other keyboard management tools interfere with the script's changes.

**Common Conflicting Tools**:
- IBus input method
- Fcitx input method
- Custom GNOME Extensions
- System-wide XKB configurations

**Solutions**:

1. **Disable conflicting input methods**:
   ```bash
   # Check current input method
   echo $XDG_CURRENT_DESKTOP
   
   # Disable IBus (if running)
   ibus exit
   
   # Remove from autostart
   rm -f ~/.config/autostart/ibus.desktop
   ```

2. **Reset GNOME input settings**:
   ```bash
   # Reset to defaults first
   dconf reset -f /org/gnome/desktop/input-sources/
   dconf reset -f /org/gnome/desktop/wm/keybindings/
   
   # Then run the script again
   sudo ./keyboard_zorin_fix.sh
   ```

3. **Check for GNOME Extensions**:
   ```bash
   # List enabled extensions
   gnome-extensions list --enabled
   
   # Disable keyboard-related extensions temporarily
   gnome-extensions disable keyboard-extension-name
   ```

### 6. Script Works But Layouts Are Wrong

**Problem**: ALT+SHIFT switching works but wrong layouts are configured.

**Symptoms**:
- Only English layout available
- Unexpected layouts (not US/Russian)
- Layouts in wrong order

**Solutions**:

1. **Manually set desired layouts**:
   ```bash
   # For US + Russian
   dconf write /org/gnome/desktop/input-sources/sources "[('xkb','us'),('xkb','ru')]"
   
   # For US + German
   dconf write /org/gnome/desktop/input-sources/sources "[('xkb','us'),('xkb','de')]"
   
   # For multiple layouts
   dconf write /org/gnome/desktop/input-sources/sources "[('xkb','us'),('xkb','ru'),('xkb','de')]"
   ```

2. **Verify available layouts**:
   ```bash
   # List available keyboard layouts
   localectl list-x11-keymap-layouts | grep -E "(us|ru|de|fr|es)"
   ```

3. **Custom layout modification**:
   - Edit the script before running
   - Modify lines 20 and 46 to include your preferred layouts
   - Example for US + French:
     ```bash
     sources=[('xkb','us'),('xkb','fr')]
     ```

## Advanced Troubleshooting

### Debug Mode Execution

Run the script with detailed debugging:

```bash
# Enable bash debugging
set -x
sudo bash -x ./keyboard_zorin_fix.sh

# Or with more verbose output
sudo bash -xvs ./keyboard_zorin_fix.sh
```

### Manual Configuration Check

Verify each configuration step manually:

```bash
# 1. Check dconf profile
cat /etc/dconf/profile/user

# 2. Check system settings
cat /etc/dconf/db/local.d/00-input-alt-shift

# 3. Check keyboard hardware config
cat /etc/default/keyboard

# 4. Check user settings
dconf dump /org/gnome/desktop/input-sources/
dconf dump /org/gnome/desktop/wm/keybindings/
```

### System State Verification

```bash
# Check GNOME version
gnome-shell --version

# Check dconf version
dconf --version

# Check systemd services
systemctl status keyboard-setup
systemctl status gdm

# Check user session
echo $XDG_SESSION_TYPE
echo $DESKTOP_SESSION
```

## Recovery and Rollback

### Restore ZorinOS Defaults

If you want to revert the changes:

```bash
# Method 1: Reset GNOME settings
dconf reset -f /org/gnome/desktop/input-sources/
dconf reset -f /org/gnome/desktop/wm/keybindings/

# Method 2: Restore typical ZorinOS shortcuts
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Super>space']"
dconf write /org/gnome/desktop/input-sources/xkb-options "['grp:win_space_toggle']"

# Method 3: Remove system configuration
sudo rm -f /etc/dconf/db/local.d/00-input-alt-shift
sudo dconf update
```

### Complete System Reset

For a complete reset (⚠️ **Use with caution**):

```bash
# Remove all custom configurations
sudo rm -rf /etc/dconf/db/local.d/
sudo rm -f /etc/dconf/profile/user

# Reset all user configurations
for user in $(ls /home/); do
    sudo -u "$user" dconf reset -f /org/gnome/desktop/input-sources/
    sudo -u "$user" dconf reset -f /org/gnome/desktop/wm/keybindings/
done

# Reconfigure keyboard from scratch
sudo dpkg-reconfigure keyboard-configuration
```

## Getting Help

### Collect System Information

Before asking for help, collect this information:

```bash
# System info
uname -a
lsb_release -a
gnome-shell --version

# GNOME session info
echo "Session: $XDG_SESSION_TYPE"
echo "Desktop: $XDG_CURRENT_DESKTOP"

# Current keyboard settings
dconf dump /org/gnome/desktop/input-sources/
dconf dump /org/gnome/desktop/wm/keybindings/

# System keyboard config
cat /etc/default/keyboard
ls -la /etc/dconf/db/local.d/
```

### Log Files to Check

- **System logs**: `/var/log/syslog`, `/var/log/auth.log`
- **GNOME logs**: `~/.local/share/gnome-shell/gnome-shell.log`
- **dconf logs**: Use `dconf watch /` to monitor changes

### Common Log Entries

Look for these patterns in logs:
- `dconf-service`: dconf-related errors
- `gnome-shell`: GNOME Shell keyboard errors
- `keyboard-setup`: Hardware keyboard configuration issues
- `gdm`: Display manager keyboard problems

## Frequently Asked Questions

### Q: Can I add more than two keyboard layouts?

**A**: Yes, modify the script to include additional layouts:
```bash
sources=[('xkb','us'),('xkb','ru'),('xkb','de'),('xkb','fr')]
```

### Q: Will this work on other Ubuntu derivatives?

**A**: Yes, it should work on any Ubuntu-based distribution using GNOME with dconf support.

### Q: Can I customize the keyboard shortcuts?

**A**: Yes, modify lines 24-25 and 47-48 in the script. Use `dconf-editor` to explore available options.

### Q: How do I verify the script worked?

**A**: Test the shortcuts after logging out/in:
- `Alt+Shift` should switch between layouts
- Check the layout indicator in the top panel

### Q: Is it safe to run the script multiple times?

**A**: Yes, the script is idempotent and safe to run multiple times.

### Q: How do I add custom layouts not in the script?

**A**: 
1. Find your layout code: `localectl list-x11-keymap-layouts`
2. Modify the `sources` arrays in the script
3. Run the script with your changes