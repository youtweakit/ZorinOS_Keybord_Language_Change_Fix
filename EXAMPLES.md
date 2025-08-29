# Usage Examples - ZorinOS Keyboard Language Change Fix

This document provides practical examples and scenarios for using the `keyboard_zorin_fix.sh` script.

## Basic Usage Scenarios

### Scenario 1: Fresh ZorinOS Installation

**Situation**: You've just installed ZorinOS and want to switch from WIN+SPACE to ALT+SHIFT for keyboard layout switching.

```bash
# Step 1: Update system and install dependencies
sudo apt update
sudo apt install gnome-tweaks dconf-editor

# Step 2: Download and prepare the script
wget https://raw.githubusercontent.com/YOUR_REPO/keyboard_zorin_fix.sh
chmod +x keyboard_zorin_fix.sh

# Step 3: Run the script
sudo ./keyboard_zorin_fix.sh

# Step 4: Log out and back in
gnome-session-quit --logout
```

**Expected Output**:
```
[1/7] Checking utilities...
[2/7] Preparing dconf profile and system defaults...
[3/7] Compiling dconf system defaults...
[4/7] Cleaning /etc/default/keyboard from old XKB toggles...
[5/7] Applying for CURRENT user...
[6/7] Applying for all existing users...
  -> your_username
[7/7] Done.
Please relogin to GNOME (log out and back in) for hotkeys to take effect.
```

### Scenario 2: Multi-User System

**Situation**: You're an administrator setting up keyboard shortcuts for multiple users on a shared computer.

```bash
# Check existing users
ls /home/
# Output: alice bob charlie admin

# Run the script (affects all users)
sudo ./keyboard_zorin_fix.sh

# Verify settings for each user
for user in alice bob charlie admin; do
    echo "Checking settings for $user:"
    sudo -u "$user" dconf read /org/gnome/desktop/wm/keybindings/switch-input-source
done
```

**Expected Result**: All users will have ALT+SHIFT keyboard switching after their next login.

### Scenario 3: Corporate Environment Deployment

**Situation**: Deploy the fix across multiple ZorinOS workstations in an office.

```bash
#!/bin/bash
# deploy_keyboard_fix.sh - Mass deployment script

HOSTS=("workstation1" "workstation2" "workstation3")
SCRIPT_PATH="/tmp/keyboard_zorin_fix.sh"

for host in "${HOSTS[@]}"; do
    echo "Deploying to $host..."
    
    # Copy script to remote host
    scp keyboard_zorin_fix.sh admin@$host:$SCRIPT_PATH
    
    # Execute remotely
    ssh admin@$host "sudo chmod +x $SCRIPT_PATH && sudo $SCRIPT_PATH"
    
    # Cleanup
    ssh admin@$host "rm $SCRIPT_PATH"
    
    echo "Completed: $host"
done
```

## Advanced Customization Examples

### Example 1: Adding German Layout

**Requirement**: Support US, Russian, and German keyboard layouts.

```bash
# Create a customized version of the script
cp keyboard_zorin_fix.sh keyboard_zorin_fix_custom.sh

# Edit the sources arrays (lines 20 and 46)
# Change from:
# sources=[('xkb','us'),('xkb','ru')]
# To:
# sources=[('xkb','us'),('xkb','ru'),('xkb','de')]
```

**Modified Script Sections**:
```bash
# Line 20 modification
sudo bash -c "cat <<'EOF' > /etc/dconf/db/local.d/00-input-alt-shift
[org/gnome/desktop/input-sources]
sources=[('xkb','us'),('xkb','ru'),('xkb','de')]
xkb-options=@as []
# ... rest unchanged

# Line 46 modification  
dconf write /org/gnome/desktop/input-sources/sources "[('xkb','us'),('xkb','ru'),('xkb','de')]"
```

### Example 2: Custom Keyboard Shortcuts

**Requirement**: Use Ctrl+Shift instead of Alt+Shift for switching.

```bash
# Modify the keybinding sections
# Lines 24-25:
switch-input-source=['<Ctrl>Shift_L','<Ctrl>Shift_R']
switch-input-source-backward=['<Shift>Ctrl_L','<Shift>Ctrl_R']

# Lines 47-48:
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source "['<Ctrl>Shift_L','<Ctrl>Shift_R']"
dconf write /org/gnome/desktop/wm/keybindings/switch-input-source-backward "['<Shift>Ctrl_L','<Shift>Ctrl_R']"
```

### Example 3: French + English Configuration

**Requirement**: Configure for French and English layouts only.

```bash
# Modified sources configuration
sources=[('xkb','fr'),('xkb','us')]

# Complete customized section:
sudo bash -c "cat <<'EOF' > /etc/dconf/db/local.d/00-input-alt-shift
[org/gnome/desktop/input-sources]
sources=[('xkb','fr'),('xkb','us')]
xkb-options=@as []

[org/gnome/desktop/wm/keybindings]
switch-input-source=['<Alt>Shift_L','<Alt>Shift_R']
switch-input-source-backward=['<Shift>Alt_L','<Shift>Alt_R']
EOF"
```

## Testing and Verification Examples

### Example 1: Pre-Installation Testing

**Verify your system before running the script:**

```bash
# Check current keyboard settings
echo "Current layout switching:"
dconf read /org/gnome/desktop/wm/keybindings/switch-input-source

echo "Current layouts:"
dconf read /org/gnome/desktop/input-sources/sources

echo "Current XKB options:"
dconf read /org/gnome/desktop/input-sources/xkb-options

# Check system utilities
echo "Checking dependencies:"
for cmd in dconf gsettings dbus-run-session; do
    if command -v "$cmd" > /dev/null; then
        echo "✓ $cmd found"
    else
        echo "✗ $cmd missing"
    fi
done
```

### Example 2: Post-Installation Verification

**Verify the installation was successful:**

```bash
#!/bin/bash
# verify_installation.sh

echo "=== Keyboard Fix Verification ==="

# Check keyboard shortcuts
shortcuts=$(dconf read /org/gnome/desktop/wm/keybindings/switch-input-source)
expected="['<Alt>Shift_L', '<Alt>Shift_R']"

if [ "$shortcuts" = "$expected" ]; then
    echo "✓ Keyboard shortcuts configured correctly"
else
    echo "✗ Keyboard shortcuts incorrect: $shortcuts"
fi

# Check layouts
layouts=$(dconf read /org/gnome/desktop/input-sources/sources)
expected_layouts="[('xkb', 'us'), ('xkb', 'ru')]"

if [ "$layouts" = "$expected_layouts" ]; then
    echo "✓ Keyboard layouts configured correctly"
else
    echo "✗ Keyboard layouts incorrect: $layouts"
fi

# Check XKB options
xkb_options=$(dconf read /org/gnome/desktop/input-sources/xkb-options)
if [ "$xkb_options" = "@as []" ]; then
    echo "✓ XKB options cleared correctly"
else
    echo "✗ XKB options not cleared: $xkb_options"
fi

# Check system files
if [ -f /etc/dconf/db/local.d/00-input-alt-shift ]; then
    echo "✓ System configuration file created"
else
    echo "✗ System configuration file missing"
fi

echo "=== Verification Complete ==="
```

## Integration Examples

### Example 1: Ansible Playbook

**Deploy using Ansible for infrastructure automation:**

```yaml
---
- name: Deploy ZorinOS Keyboard Fix
  hosts: zorin_workstations
  become: yes
  tasks:
    - name: Install required packages
      apt:
        name:
          - gnome-tweaks
          - dconf-editor
          - dconf-cli
        state: present
        update_cache: yes

    - name: Copy keyboard fix script
      copy:
        src: keyboard_zorin_fix.sh
        dest: /tmp/keyboard_zorin_fix.sh
        mode: '0755'

    - name: Run keyboard fix script
      shell: /tmp/keyboard_zorin_fix.sh
      args:
        creates: /etc/dconf/db/local.d/00-input-alt-shift

    - name: Cleanup script
      file:
        path: /tmp/keyboard_zorin_fix.sh
        state: absent

    - name: Notify users to relogin
      debug:
        msg: "Keyboard fix applied. Users need to log out and back in."
```

### Example 2: Docker Environment

**For containerized ZorinOS desktop environments:**

```dockerfile
# Dockerfile for ZorinOS desktop with keyboard fix
FROM zorinos/desktop:latest

# Install dependencies
RUN apt-get update && apt-get install -y \
    gnome-tweaks \
    dconf-editor \
    dconf-cli \
    && rm -rf /var/lib/apt/lists/*

# Copy and run keyboard fix
COPY keyboard_zorin_fix.sh /tmp/
RUN chmod +x /tmp/keyboard_zorin_fix.sh && \
    /tmp/keyboard_zorin_fix.sh && \
    rm /tmp/keyboard_zorin_fix.sh

# Set environment for GNOME
ENV XDG_CURRENT_DESKTOP=GNOME
ENV XDG_SESSION_TYPE=x11
```

### Example 3: System Image Preparation

**Prepare a master image with the fix pre-applied:**

```bash
#!/bin/bash
# prepare_master_image.sh

set -euo pipefail

echo "Preparing ZorinOS master image with keyboard fix..."

# Update system
apt update && apt upgrade -y

# Install all dependencies
apt install -y gnome-tweaks dconf-editor dconf-cli glib2.0-bin

# Apply keyboard fix
./keyboard_zorin_fix.sh

# Create documentation for users
cat > /etc/skel/Desktop/keyboard_info.txt << 'EOF'
Keyboard Layout Switching Information
=====================================

This system has been configured with ALT+SHIFT keyboard layout switching.

Shortcuts:
- Alt + Shift: Switch to next layout
- Shift + Alt: Switch to previous layout

Available layouts: US English, Russian

For support, see: /usr/share/doc/keyboard-fix/
EOF

# Clean up
apt autoremove -y
apt autoclean

echo "Master image preparation complete!"
```

## Troubleshooting Examples

### Example 1: Debugging Script Execution

**Run with full debugging when issues occur:**

```bash
#!/bin/bash
# debug_run.sh

# Create a log file
LOG_FILE="/tmp/keyboard_fix_debug.log"
exec > >(tee -a "$LOG_FILE")
exec 2>&1

echo "Starting debug run at $(date)"
echo "System: $(uname -a)"
echo "User: $(whoami)"
echo "GNOME version: $(gnome-shell --version)"

# Run with debug flags
set -xvs
bash -x ./keyboard_zorin_fix.sh

echo "Debug run completed at $(date)"
echo "Log saved to: $LOG_FILE"
```

### Example 2: Selective User Application

**Apply settings to specific users only:**

```bash
#!/bin/bash
# selective_user_fix.sh

TARGET_USERS=("alice" "bob" "charlie")

echo "Applying keyboard fix to specific users..."

for user in "${TARGET_USERS[@]}"; do
    if id "$user" &>/dev/null; then
        echo "Applying to user: $user"
        sudo -u "$user" dbus-run-session -- bash -c "
            dconf write /org/gnome/desktop/input-sources/xkb-options '@as []' && \
            dconf write /org/gnome/desktop/input-sources/sources \"[('xkb','us'),('xkb','ru')]\" && \
            dconf write /org/gnome/desktop/wm/keybindings/switch-input-source \"['<Alt>Shift_L','<Alt>Shift_R']\" && \
            dconf write /org/gnome/desktop/wm/keybindings/switch-input-source-backward \"['<Shift>Alt_L','<Shift>Alt_R']\"
        "
        echo "✓ Applied to $user"
    else
        echo "✗ User $user not found"
    fi
done
```

## Performance and Monitoring Examples

### Example 1: Performance Measurement

**Measure script execution time:**

```bash
#!/bin/bash
# performance_test.sh

start_time=$(date +%s.%N)

# Run the keyboard fix
./keyboard_zorin_fix.sh

end_time=$(date +%s.%N)
duration=$(echo "$end_time - $start_time" | bc)

echo "Script execution time: ${duration} seconds"

# Additional metrics
echo "System load: $(uptime)"
echo "Memory usage: $(free -h)"
echo "Disk usage: $(df -h /etc)"
```

### Example 2: Change Monitoring

**Monitor dconf changes during execution:**

```bash
#!/bin/bash
# monitor_changes.sh

# Start monitoring in background
dconf watch / > /tmp/dconf_changes.log &
MONITOR_PID=$!

echo "Starting change monitoring (PID: $MONITOR_PID)"

# Run the script
./keyboard_zorin_fix.sh

# Stop monitoring
kill $MONITOR_PID
wait $MONITOR_PID 2>/dev/null

echo "Changes recorded in /tmp/dconf_changes.log:"
cat /tmp/dconf_changes.log
```

## Automation Examples

### Example 1: Cron-based Health Check

**Automatically verify keyboard settings weekly:**

```bash
#!/bin/bash
# keyboard_health_check.sh

# Add to crontab: 0 9 * * 1 /usr/local/bin/keyboard_health_check.sh

LOG="/var/log/keyboard_health.log"

echo "$(date): Checking keyboard configuration" >> "$LOG"

# Check shortcuts
current_shortcuts=$(dconf read /org/gnome/desktop/wm/keybindings/switch-input-source)
expected_shortcuts="['<Alt>Shift_L', '<Alt>Shift_R']"

if [ "$current_shortcuts" != "$expected_shortcuts" ]; then
    echo "$(date): WARNING - Keyboard shortcuts incorrect!" >> "$LOG"
    echo "Expected: $expected_shortcuts" >> "$LOG"
    echo "Current: $current_shortcuts" >> "$LOG"
    
    # Optionally auto-fix
    # /usr/local/bin/keyboard_zorin_fix.sh
fi

echo "$(date): Health check completed" >> "$LOG"
```

### Example 2: System Service Integration

**Create a systemd service for automatic fixes:**

```ini
# /etc/systemd/system/keyboard-fix.service
[Unit]
Description=ZorinOS Keyboard Layout Fix
After=graphical.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/keyboard_zorin_fix.sh
RemainAfterExit=yes
User=root

[Install]
WantedBy=graphical.target
```

```bash
# Enable the service
sudo systemctl enable keyboard-fix.service
sudo systemctl start keyboard-fix.service
```

These examples demonstrate the versatility and practical applications of the keyboard fix script in various environments and use cases.