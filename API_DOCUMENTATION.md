# ZorinOS Keyboard Language Change Fix - API Documentation

## Overview

The `keyboard_zorin_fix.sh` script is a comprehensive bash utility that fixes keyboard layout switching in ZorinOS by changing the default WIN+SPACE shortcut to the classic ALT+SHIFT combination. The script modifies both system-wide and user-specific settings to ensure consistent behavior across all users.

## Script Interface

### Entry Point
```bash
./keyboard_zorin_fix.sh
```

### Exit Codes
- `0`: Success - All operations completed successfully
- `1`: Error - Missing required utilities or permission issues

### Dependencies
The script requires the following system utilities:
- `dconf` - Configuration management system
- `gsettings` - GNOME settings management
- `dbus-run-session` - D-Bus session management
- `sudo` - Administrative privileges

## Public Functions and Operations

### 1. Utility Validation
**Purpose**: Validates that all required system utilities are available
**Location**: Lines 4-7
```bash
for bin in dconf gsettings dbus-run-session; do
  command -v "$bin" >/dev/null || { echo "Required utility: $bin"; exit 1; }
done
```
**Behavior**: 
- Checks each required utility using `command -v`
- Exits with code 1 if any utility is missing
- Prints the name of the missing utility to stderr

### 2. System Configuration Setup
**Purpose**: Creates system-wide dconf profile and directories
**Location**: Lines 9-16
```bash
sudo mkdir -p /etc/dconf/db/local.d /etc/dconf/profile
```
**Files Created/Modified**:
- `/etc/dconf/profile/user` - dconf user profile configuration
- `/etc/dconf/db/local.d/` - Directory for system-wide settings

### 3. Keyboard Settings Configuration
**Purpose**: Defines system-wide keyboard layout and switching settings
**Location**: Lines 18-26
**Configuration Applied**:
```ini
[org/gnome/desktop/input-sources]
sources=[('xkb','us'),('xkb','ru')]
xkb-options=@as []

[org/gnome/desktop/wm/keybindings]
switch-input-source=['<Alt>Shift_L','<Alt>Shift_R']
switch-input-source-backward=['<Shift>Alt_L','<Shift>Alt_R']
```

### 4. System Database Compilation
**Purpose**: Compiles dconf system database for immediate effect
**Location**: Line 29
```bash
sudo dconf update
```

### 5. Keyboard Configuration Cleanup
**Purpose**: Removes conflicting XKB options from system keyboard configuration
**Location**: Lines 31-42
**Files Modified**: `/etc/default/keyboard`
**Services Restarted**: `keyboard-setup`

### 6. Current User Settings Application
**Purpose**: Applies keyboard settings to the currently logged-in user
**Location**: Lines 44-48
**Settings Applied**:
- Input sources: US and Russian layouts
- XKB options: Cleared
- Switch shortcuts: Alt+Shift combinations

### 7. All Users Settings Application
**Purpose**: Applies settings to all existing system users
**Location**: Lines 50-61
**Behavior**:
- Iterates through all home directories in `/home/`
- Validates user existence with `id -u`
- Uses `sudo -u` and `dbus-run-session` for safe user context switching

## Configuration Parameters

### Supported Keyboard Layouts
- **Primary**: `us` (US English)
- **Secondary**: `ru` (Russian)

### Keyboard Shortcuts
| Action | Primary Shortcut | Secondary Shortcut |
|--------|-----------------|-------------------|
| Switch Forward | `<Alt>Shift_L` | `<Alt>Shift_R` |
| Switch Backward | `<Shift>Alt_L` | `<Shift>Alt_R` |

### XKB Options
- **Value**: Empty array (`@as []`)
- **Purpose**: Disables conflicting ZorinOS default shortcuts

## System Requirements

### Operating System
- **Primary**: ZorinOS (any version with GNOME)
- **Compatible**: Ubuntu-based distributions with GNOME desktop

### Permissions Required
- **sudo access**: Required for system-wide configuration changes
- **User session access**: Required for per-user settings application

### File System Access
The script requires read/write access to:
- `/etc/dconf/` - System configuration
- `/etc/default/keyboard` - Keyboard hardware configuration
- `/home/*/` - User home directories (read-only for enumeration)

## Error Handling

### Missing Utilities
```bash
command -v "$bin" >/dev/null || { echo "Required utility: $bin"; exit 1; }
```
**Response**: Immediate exit with descriptive error message

### Permission Errors
- Handled by `sudo` commands
- No explicit error handling (relies on `set -euo pipefail`)

### User Context Errors
- Individual user failures don't stop the overall process
- Uses `|| continue` for user enumeration failures

## Side Effects and Warnings

### Disabled Features
⚠️ **Warning**: Default ZorinOS keyboard shortcuts may not work after running this script

### System Changes
1. **Global dconf profile**: Creates/modifies system-wide dconf configuration
2. **Keyboard hardware settings**: Modifies `/etc/default/keyboard`
3. **Service restart**: Restarts `keyboard-setup` service
4. **User settings**: Modifies all user dconf databases

### Persistence
- Changes persist across reboots
- Changes apply to new users created after script execution
- Requires manual reversal if unwanted

## Usage Examples

### Basic Usage
```bash
# Download and make executable
chmod +x keyboard_zorin_fix.sh

# Run the script
sudo ./keyboard_zorin_fix.sh
```

### Installation with Dependencies
```bash
# Install required packages
sudo apt install gnome-tweaks dconf-editor

# Run the fix
sudo ./keyboard_zorin_fix.sh

# Log out and back in for changes to take effect
```

### Verification
```bash
# Check current keyboard settings
dconf read /org/gnome/desktop/wm/keybindings/switch-input-source

# Expected output: ['<Alt>Shift_L', '<Alt>Shift_R']
```

## Troubleshooting

### Common Issues

1. **"Required utility: dconf" error**
   ```bash
   sudo apt install dconf-cli
   ```

2. **"Required utility: gsettings" error**
   ```bash
   sudo apt install glib2.0-bin
   ```

3. **Changes not taking effect**
   - Log out and back in to GNOME session
   - Restart the system if logout doesn't work

4. **Permission denied errors**
   - Ensure script is run with `sudo`
   - Check that current user has sudo privileges

### Recovery

To revert changes manually:
```bash
# Reset to ZorinOS defaults (approximate)
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Super>space']"
dconf write /org/gnome/desktop/input-sources/xkb-options "['grp:win_space_toggle']"
```

## Technical Details

### Script Safety Features
- `set -euo pipefail` - Strict error handling
- Utility validation before execution
- Safe user context switching with `dbus-run-session`

### Performance Considerations
- Single execution affects all users
- No cleanup of temporary files (none created)
- Minimal system resource usage

### Compatibility
- **GNOME Shell**: All versions with dconf support
- **dconf**: Version 0.14+ recommended
- **systemd**: Required for service management