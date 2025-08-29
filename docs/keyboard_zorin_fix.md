# Keyboard Layout & Hot-key Fix for Zorin OS / Ubuntu GNOME

`keyboard_zorin_fix.sh` is a convenience script that configures GNOME so that you can switch between **US** and **Russian** keyboard layouts using `Alt + Shift` (both directions) – the traditional Windows-style hot-key – while removing any previously applied `setxkbmap`/`XKBOPTIONS` tweaks that may conflict with GNOME settings.

The script is designed for Zorin OS 17 but works on any modern Ubuntu/Debian distro that uses **GNOME Shell ≥ 3.36** and **dconf** for configuration (including vanilla Ubuntu and Pop! 40).

---

## Table of Contents

1. Prerequisites
2. What the Script Does
3. Quick Start
4. Detailed Usage
5. How It Works – Step-by-Step Walkthrough
6. FAQ
7. Troubleshooting

---

## 1  Prerequisites

The script must be executed **as a user with `sudo` privileges`**. It relies on the following utilities which are pre-installed on virtually all GNOME systems:

* `dconf` – command-line interface to dconf
* `gsettings` – provides a high-level wrapper (used indirectly)
* `dbus-run-session` – run commands in their own D-Bus session (for per-user updates)

The script checks for them automatically and aborts with an informative message if any of them is missing.

---

## 2  What the Script Does

At a high level the script performs **seven** atomic steps:

| Step | Description |
|------|-------------|
| 1 | Verify that required command-line utilities are available. |
| 2 | Create a system-wide *dconf* profile (`/etc/dconf/profile/user`) pointing to `system-db:local` if it doesn’t already exist. |
| 3 | Install default system settings in `/etc/dconf/db/local.d/00-input-alt-shift` that: <br>• Add US and RU layouts <br>• Clear `xkb-options` <br>• Bind *both* directions of `Alt + Shift` to layout switching. |
| 4 | Compile the system database via `dconf update`. |
| 5 | Remove legacy XKB options from `/etc/default/keyboard`, then reconfigure the `keyboard-configuration` package and restart the `keyboard-setup` service. |
| 6 | Apply identical settings for the **current** logged-in user via `dconf write`. |
| 7 | Iterate through every existing `/home/$USER` directory and apply the settings for each user account using `dbus-run-session`. |

When finished, the script prints **“Done.”** accompanied by a reminder to log out and back in so that GNOME reloads the new key-bindings.

---

## 3  Quick Start

```bash
# 1. Clone or download the repository
$ git clone https://github.com/<your-org>/zorin-keyboard-fix.git
$ cd zorin-keyboard-fix

# 2. Make the script executable (if necessary)
$ chmod +x keyboard_zorin_fix.sh

# 3. Run it (will prompt for sudo password once)
$ sudo ./keyboard_zorin_fix.sh
```

That’s it! After the script finishes, log out of GNOME and log back in. You should now be able to press `Alt` + `Shift` to cycle the keyboard layout in either direction.

---

## 4  Detailed Usage

The script does **not** accept command-line flags; everything is auto-detected. However, you can chain GNU/Linux standard flags such as `-h` or `--help` yourself, e.g. `bash -x keyboard_zorin_fix.sh` for a debug trace.

**Idempotent:** You can safely run the script multiple times. If configuration files already contain the desired lines the commands become no-ops.

**Dry-Run:** If you’d like to preview the actions without making changes, simply read the code – the logic is straightforward and heavily commented (see [How It Works](#5--how-it-works--step-by-step-walkthrough)).

---

## 5  How It Works – Step-by-Step Walkthrough

Below is a condensed excerpt of the relevant code with inline comments:

```bash
#!/usr/bin/env bash
set -euo pipefail

# [1/7] Utilities
for bin in dconf gsettings dbus-run-session; do
  command -v "$bin" >/dev/null || {
    echo "Required utility: $bin"; exit 1; }
done

# [2/7] Setup dconf profile & defaults
sudo mkdir -p /etc/dconf/db/local.d /etc/dconf/profile
if [ ! -f /etc/dconf/profile/user ]; then
  echo -e "user-db:user\nsystem-db:local" | sudo tee /etc/dconf/profile/user
fi
sudo bash -c 'cat > /etc/dconf/db/local.d/00-input-alt-shift <<"EOF"
[org/gnome/desktop/input-sources]
sources=[('xkb','us'),('xkb','ru')]
xkb-options=@as []

[org/gnome/desktop/wm/keybindings]
switch-input-source=["<Alt>Shift_L","<Alt>Shift_R"]
switch-input-source-backward=["<Shift>Alt_L","<Shift>Alt_R"]
EOF'

# [3/7] Compile database
dconf update
# ... etc ...
```

For the full annotated source code open [`keyboard_zorin_fix.sh`](../keyboard_zorin_fix.sh).

---

## 6  FAQ

**Q : Does this work on Wayland?**  
A : Yes. The settings are GNOME-Shell-level, not X-specific.

**Q : I use a different language than Russian – can I customise it?**  
A : Absolutely. Edit the *sources* array under `org/gnome/desktop/input-sources` in the system file created by step 2, then rerun `dconf update`.

**Q : How can I revert the changes?**  
A : Delete `/etc/dconf/db/local.d/00-input-alt-shift`, remove `system-db:local` from `/etc/dconf/profile/user`, and run `dconf update`. Alternatively restore your pre-script backups if you made any.

---

## 7  Troubleshooting

1. **Layouts haven’t changed after reboot**  
   Run `gsettings get org.gnome.desktop.input-sources sources` — if the array doesn’t list `us` and `ru`, try rerunning the script as root.

2. **Alt + Shift still opens a window or does nothing**  
   Some GNOME extensions or window managers (e.g. KWin) may override the binding. Disable them or re-bind their shortcuts.

3. **`Required utility` error**  
   Install the missing tool – e.g. `sudo apt install dconf-cli`. On Fedora use `dnf` instead of `apt`.


---

© 2024 Your Name — Licensed under the MIT License. Feel free to open pull requests for additional layouts or features.