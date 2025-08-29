# ZorinOS Keyboard Language Change Fix

A comprehensive bash script that fixes keyboard layout switching in ZorinOS by changing the default WIN+SPACE shortcut to the classic ALT+SHIFT combination. This script provides system-wide configuration that applies to all users and persists across reboots.

## Features

- ✅ **System-wide application**: Affects all users on the system
- ✅ **Persistent configuration**: Changes survive reboots and new user creation
- ✅ **Safe execution**: Includes dependency validation and error handling
- ✅ **Automatic cleanup**: Removes conflicting keyboard configurations
- ✅ **Multi-user support**: Applies settings to existing and new users

## Quick Start

### Prerequisites
```bash
sudo apt install gnome-tweaks dconf-editor
```

### Installation & Usage
```bash
# Download the script (if not already downloaded)
# wget https://raw.githubusercontent.com/YOUR_REPO/keyboard_zorin_fix.sh

# Make executable and run
chmod +x keyboard_zorin_fix.sh
sudo ./keyboard_zorin_fix.sh

# Log out and back in for changes to take effect
```

## What It Does

1. **Validates Dependencies**: Checks for required system utilities
2. **Creates System Configuration**: Sets up dconf profiles and directories
3. **Configures Keyboard Layouts**: Sets US and Russian layouts
4. **Updates Shortcuts**: Changes switching shortcuts to ALT+SHIFT
5. **Applies to All Users**: Updates settings for current and existing users
6. **Cleans Conflicts**: Removes conflicting XKB options

## Keyboard Shortcuts After Installation

| Action | Shortcut | Alternative |
|--------|----------|-------------|
| Switch Layout Forward | `Alt + Left Shift` | `Alt + Right Shift` |
| Switch Layout Backward | `Shift + Left Alt` | `Shift + Right Alt` |

## Supported Layouts

- **Primary**: US English (us)
- **Secondary**: Russian (ru)

*Note: You can modify the script to add other layouts by editing the `sources` array in lines 20 and 46.*

---

## Русский / Russian

### ZorinOS: Исправление переключения раскладки клавиатуры

Комплексный bash-скрипт для изменения переключения раскладки клавиатуры в ZorinOS с WIN+ПРОБЕЛ на классическое ALT+SHIFT. Скрипт обеспечивает системную конфигурацию для всех пользователей.

### Быстрый старт
```bash
# Установите зависимости
sudo apt install gnome-tweaks dconf-editor

# Запустите скрипт
chmod +x keyboard_zorin_fix.sh
sudo ./keyboard_zorin_fix.sh

# Перезайдите в систему для применения изменений
```

### Сочетания клавиш после установки
- **Переключение вперед**: `Alt + Left Shift` или `Alt + Right Shift`
- **Переключение назад**: `Shift + Left Alt` или `Shift + Right Alt`

---

## ⚠️ Important Warnings / Важные предупреждения

**English**: Default ZorinOS keyboard shortcuts may NOT work after running this script! The script modifies system-wide keyboard behavior to prioritize ALT+SHIFT switching.

**Русский**: Стандартные сочетания клавиш ZorinOS могут перестать работать после выполнения этого скрипта! Скрипт изменяет системное поведение клавиатуры для приоритета переключения ALT+SHIFT.

## Documentation

- **[Complete API Documentation](./API_DOCUMENTATION.md)** - Detailed technical documentation
- **[Troubleshooting Guide](./TROUBLESHOOTING.md)** - Common issues and solutions

## System Requirements

- **OS**: ZorinOS or Ubuntu-based distribution with GNOME
- **Permissions**: sudo access required
- **Dependencies**: dconf, gsettings, dbus-run-session

## License

This project is licensed under the terms specified in the [LICENSE](./LICENSE) file.
