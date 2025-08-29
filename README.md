## ZorinOS Keyboard Language Change Fix

Simple bash script that changes the keyboard layout switch from WIN+SPACE to the classic ALT+SHIFT on GNOME-based systems (tested on ZorinOS).

### Quick start

1) Install recommended tools (optional, for inspection):

```bash
sudo apt update && sudo apt install -y gnome-tweaks dconf-editor
```

2) Run the script from the repository root:

```bash
/bin/bash ./keyboard_zorin_fix.sh
```

3) Log out and back in for hotkeys to take effect.

### What it does

- Sets system and per-user GNOME settings so that ALT+SHIFT switches layouts
- Configures input sources to `US` and `RU`
- Cleans legacy XKB toggles in `/etc/default/keyboard`

### Documentation and examples

For detailed steps, examples, troubleshooting, and revert instructions, see:

- `docs/keyboard_zorin_fix.md`

### Warning

Default ZorinOS keyboard shortcuts related to layout switching may no longer work after running this script, as the hotkeys are replaced with ALT+SHIFT.

### Русский

Простой bash-скрипт для изменения сочетания клавиш с WIN+ПРОБЕЛ на классическое ALT+SHIFT.

1) Установите инструменты (необязательно):

```bash
sudo apt update && sudo apt install -y gnome-tweaks dconf-editor
```

2) Запустите скрипт из корня репозитория:

```bash
/bin/bash ./keyboard_zorin_fix.sh
```

3) Выйдите из системы и войдите снова, чтобы горячие клавиши применились.

Подробная документация: `docs/keyboard_zorin_fix.md`
