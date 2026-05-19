# My PS7 Custom

## Структура папок

```
📄 setup_ps7_customization.ps1
📄 README.md
📁 fonts\
    CaskaydiaCoveNerdFont-Regular.ttf
    CaskaydiaCoveNerdFont-Bold.ttf
    ...
```

## Установка шрифтов

Скачайте шрифт с https://www.nerdfonts.com/font-downloads
Рекомендуется **CascadiaCode** (CaskaydiaCove Nerd Font).
Распакуйте `.ttf` файлы в папку `fonts\` рядом со скриптом.

## Запуск

Откройте PowerShell 7 **от имени Администратора**, затем выполните команды по очереди:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

```powershell
.\setup_ps7_customization.ps1
```

## После установки — выбрать шрифт вручную

Скрипт попытается применить шрифт автоматически, но если этого не произошло —
выберите шрифт вручную в настройках Windows Terminal:

1. Нажмите `Ctrl+,` в Windows Terminal
2. Слева выберите профиль **PowerShell**
3. Перейдите на вкладку **Внешний вид**
4. В поле **Шрифт** выберите `CaskaydiaCove Nerd Font`
5. Нажмите **Сохранить** и перезапустите терминал

> Без Nerd Font иконки в терминале отображаются как пустые квадраты □
