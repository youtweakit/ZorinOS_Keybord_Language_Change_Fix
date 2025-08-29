# ZorinOS_Keyboard_Language_Change_Fix
Simple bash script that fixes keyboard layout change from WIN+SPACE to classic ALT+SHIFT

## Usage
1. First install dependencies: `apt install gnome-tweaks dconf-editor`
2. Then simply run the script: `/bin/bash ./keyboard_zorin_fix.sh` (use `sudo` for system changes)
3. Enjoy

See detailed documentation with examples in `docs/CLI.md`. Overview index: `docs/README.md`.

## ZorinOS: Исправление переключения раскладки клавиатуры
Простой bash-скрипт для изменения сочетания клавиш с WIN+ПРОБЕЛ на классическое ALT+SHIFT
1. Установите зависимости: `apt install gnome-tweaks dconf-editor`
2. Запустите скрипт: `/bin/bash ./keyboard_zorin_fix.sh` (для системных изменений используйте `sudo`)
3. Готово! Раскладка теперь меняется по ALT+SHIFT

Подробная документация и примеры: `docs/CLI.md`. Обзор: `docs/README.md`.

## Attention / Внимание
Default ZorinOS related keyboard shortcuts may NOT work after running this script.
После выполнения этого скрипта стандартные сочетания клавиш ZorinOS могут перестать работать.
