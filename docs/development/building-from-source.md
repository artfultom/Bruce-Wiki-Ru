---
tags:
  - _TODO
todo: All build instructions need checking
---
# Сборка из исходников

## VS Code

> Возможно, PlatformIO использоваться не будет — вместо него установится PIOArduino.

Склонируйте репозиторий на компьютер, откройте папку проекта в Visual Studio Code с расширением PlatformIO и нажмите «PlatformIO: Build» внизу.

После компиляции проекта нужно объединить загрузчик, разделы и саму прошивку в один файл — для этого запустите пользовательскую задачу PlatformIO под названием «build-firmware», которая выдаст единый итоговый бинарник.

Файл `.bin` появится в корневой папке проекта. Записать его на устройство можно любым способом [ручной прошивки](../how-to-install.md#ручная-прошивка).


## Сборка из командной строки

## Сборка в Docker

Когда Docker настроен и запущен, собрать можно такими командами

```sh
git clone https://github.com/BruceDevices/Firmware
cd Firmware
docker compose run --rm platformio_build bash -c 'pio run -e lilygo-t-embed-cc1101 -t build-firmware'
```

Устройство выбирается после флага -e в команде pio; в примере выше это только lilygo-t-embed-cc1101.

## Сборка в Linux

Требования

```sh
sudo apt update
sudo apt install -y --no-install-recommends python3-pip git gcc-multilib libc6-dev-i386
pip3 install platformio
export PATH=$PATH:~/.local/bin
source ~/.bashrc
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
source ~/.bashrc
git clone https://github.com/pr3y/Bruce.git
cd Bruce
```

Для Fedora:

```sh
sudo dnf update
sudo dnf install python3-pip git
```

### Сборка проекта

```sh
pio run --target clean
pio run -e m5stack-cardputer
pio run -e m5stack-cplus2
pio run -e m5stack-cplus1_1
# или pio run для всех сборок
# pio run
pio run -e m5stack-cardputer -t build-firmware
pio run -e m5stack-cplus2 -t build-firmware
pio run -e m5stack-cplus1_1 -t build-firmware
```

## Сборка в Windows

- Установите Git
- Установите Python из Microsoft Store
- Установите VSCode
- Скачайте репозиторий и распакуйте его в удобное место
- В VSCode выберите File > Open Folder... и укажите папку с прошивкой
- Если не появилось предложение установить Platformio, откройте «Extentions» (значок из 4 квадратов слева) и установите Platformio (а затем перезапустите VsCode)
- В строке состояния (внизу экрана) нажмите на надпись Default (Bruce-main)
- Вверху экрана в строке поиска появится небольшое меню — выберите нужное устройство («env»)
- Теперь нажмите на значок ✔️ в строке состояния (рядом с домиком) — начнётся сборка проекта
- Если хотите сразу загрузить прошивку, нажмите на стрелку «->», чтобы записать её на устройство
- Если нужен бинарник для ручной прошивки, используйте пользовательскую задачу «build-firmware» в меню расширения PlatformIO в боковой панели, раздел «project tasks»

## Сборка на macOS

Подходят те же инструкции, что и для Linux, но для команд `pio` понадобится `brew install platformio`.

## GitHub Actions

Собрать бинарники за вас можно через Github workflow и Actions: последние релизы доступны в Artifacts. Но можно форкнуть проект, внести свои изменения и собирать в собственных Actions.

