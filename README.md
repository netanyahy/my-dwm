# my-dwm

Персональная сборка динамического оконного менеджера [dwm](https://dwm.suckless.org/).

---

## Зависимости

Для сборки требуются компилятор C, утилита `make` и заголовочные файлы библиотек X11:

* `libX11`
* `libXft`
* `libXinerama`
* `fontconfig`
* `freetype` (`/usr/include/freetype2`)
* `picom` **v12+** (проверено на **v13** — нужен для анимаций, скругления углов и размытия)

### Для LFS / BLFS (и White Cat Linux)

**Для сборки (`make`):**
* Базовый LFS: `gcc`, `make`
* Библиотеки и заголовки X11 (BLFS): `xorgproto`, `libX11`, `libXft`, `libXinerama`, `fontconfig`, `freetype`
* Если Xorg установлен в `/usr`, а не в `/usr/X11R6`, проверьте пути `X11INC` и `X11LIB` в `config.mk` (или создайте симлинк, либо задайте `/usr/include` и `/usr/lib`).

**Для запуска и хоткеев из `config.h`:**
* X-сервер и запуск: `xorg-server`, `xinit` (`startx`)
* Композитор: `picom` **v12+** (для `picom/picom.conf`)
* Демон уведомлений: `xfce4-notifyd` (нужен, чтобы Electron-приложения вроде Antigravity и Codex не зависали на 60 сек при отправке D-Bus уведомлений)
* Шрифт: `JetBrainsMono Nerd Font`
* Терминал и лаунчеры: `st`, `rofi`, `dmenu`
* Медиа-клавиши (опционально): `playerctl`
* В WCL / при наличии Nix можно доставить рантайм-утилиты одной командой:

```sh
ni picom st rofi dmenu playerctl
```

---

## Скачивание

Клонируйте репозиторий и перейдите в каталог проекта:

```sh
git clone [https://github.com/netanyahy/my-dwm.git](https://github.com/netanyahy/my-dwm.git)
cd my-dwm
```

---

## Простая установка (с нуля)

1. Скомпилируйте и установите `dwm` в систему (по умолчанию бинарный файл устанавливается в `/usr/local/bin/dwm`):

```sh
sudo make clean install
```

2. Для запуска через `startx` добавьте в конец файла `~/.xinitrc`:

```sh
[ -x /usr/lib/xfce4/notifyd/xfce4-notifyd ] && /usr/lib/xfce4/notifyd/xfce4-notifyd >/dev/null 2>&1 &
exec dwm
```

Если используется дисплейный менеджер (`ly`, `lightdm`, `sddm`), убедитесь, что файл сессии `/usr/share/xsessions/dwm.desktop` указывает на `dwm`.

---

## Установка поверх существующего dwm

Порядок действий зависит от того, как был установлен предыдущий `dwm`:

### 1. Если старый dwm собирался вручную из исходников
Ничего удалять не нужно. Просто перейдите в папку с новой сборкой и выполните установку — новый бинарный файл автоматически перезапишет старый в `/usr/local/bin/dwm`:

```sh
cd my-dwm
sudo make clean install
```

### 2. Если dwm ставился через пакетный менеджер дистрибутива
Пакетные менеджеры обычно ставят бинарник в `/usr/bin/dwm`. Чтобы система не запускала старую версию вместо новой, сначала удалите системный пакет:

* **Debian / Ubuntu:** `sudo apt remove dwm`
* **Arch Linux:** `sudo pacman -R dwm`
* **Fedora:** `sudo dnf remove dwm`
* **Gentoo:** `sudo emerge --unmerge x11-wm/dwm`

После удаления установите эту сборку:

```sh
cd my-dwm
sudo make clean install
```

### 3. Применение изменений в запущенной сессии
Если вы обновляете `dwm` прямо из-под работающей графической сессии, завершите её (по умолчанию `Alt + Shift + Q` или `Super + Shift + Q`) и войдите заново, чтобы загрузился новый бинарный файл.

---

## Настройка

Все горячие клавиши, цвета, шрифты и правила окон задаются в файле `config.h`. После любых правок необходимо пересобрать проект:

```sh
sudo make clean install
```

---

## Установка picom (анимации, тени, скругления)

В каталоге `picom/` лежит готовый конфиг `picom.conf` (GLX, `animations`, `corner-radius = 14`, `dual_kawase` blur, правила под `picom` v13):

1. Скопируйте конфиг в `~/.config/picom/picom.conf`:

```sh
mkdir -p ~/.config/picom
cp picom/picom.conf ~/.config/picom/picom.conf
```

2. Добавьте запуск `picom` в `~/.xinitrc` перед `exec dwm`:

```sh
picom --config "$HOME/.config/picom/picom.conf" &
exec dwm
```

---

## Лицензия

Модификации и конфигурация распространяются под лицензией **BSD 2-Clause** с сохранением оригинальных авторских прав и лицензии **MIT** проекта dwm. Подробный текст приведён в файле `LICENSE`.
