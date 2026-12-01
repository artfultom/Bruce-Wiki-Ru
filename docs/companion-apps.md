# Сопутствующие приложения

У Bruce есть два сопутствующих приложения. Это отдельные проекты со своими релизами:

* **[Bruce App](https://github.com/BruceDevices/App){target="_blank" rel="noopener"}** — для десктопа и Android. Прошивает устройство, отправляет serial-команды и показывает экран устройства в реальном времени.
* **[Bruce Remote для iOS](https://github.com/BruceDevices/App-IOS){target="_blank" rel="noopener"}** — для iPhone. Подключается по Bluetooth Low Energy, показывает экран с D-pad, который управляет реальными меню прошивки, плюс захват и воспроизведение IR / Sub-GHz / NFC, файловый менеджер, офлайн-библиотеку захватов и магазин приложений сообщества.

!!! info "Скоро в официальных магазинах"
    Оба приложения готовятся к публикации в **Apple App Store**, **Google Play** и **F-Droid**. А пока используйте загрузки из релизов на GitHub, приведённые ниже.

## Доступные релизы

| Платформа | Файл | Приложение |
| --- | --- | --- |
| Linux (x86-64) | `BruceApp-linux-x86-64-latest.zip` | [релизы Bruce App](https://github.com/BruceDevices/App/releases/latest){target="_blank" rel="noopener"} |
| Windows | `BruceApp-windows-latest.zip` | [релизы Bruce App](https://github.com/BruceDevices/App/releases/latest){target="_blank" rel="noopener"} |
| macOS | `BruceApp-macos-latest.zip` | [релизы Bruce App](https://github.com/BruceDevices/App/releases/latest){target="_blank" rel="noopener"} |
| Android | `signed-bruce-app-release.apk` | [релизы Bruce App](https://github.com/BruceDevices/App/releases/latest){target="_blank" rel="noopener"} |
| iOS / iPadOS | `Bruce-app-ios.ipa` | [релизы Bruce Remote](https://github.com/BruceDevices/App-IOS/releases/latest){target="_blank" rel="noopener"} |

Как скачать: откройте страницу релиза, прокрутите до **Assets** и выберите файл для своей платформы.

## Установка

### Linux

В архиве лежит каталог `app-image` — распакуйте его в любое место и запустите лаунчер из папки `bin/`:

```sh
unzip BruceApp-linux-x86-64-latest.zip
# then run the executable under app-image/*/bin/
```

Для прошивки также понадобятся Python 3 и esptool:

```sh
pip install esptool
```

Для доступа к serial ваш пользователь должен быть в нужной группе (`dialout` в Debian/Ubuntu, `uucp` в Arch):

```sh
sudo usermod -aG dialout $USER
```

Чтобы изменение группы применилось, выйдите из системы и войдите снова.

### Windows

Распакуйте архив и запустите установщик `.exe` из него. SmartScreen может предупредить о неизвестном издателе — выберите **Подробнее → Выполнить в любом случае**.

Если плата не определяется, установите USB-serial драйвер (CP210x или CH340 — в зависимости от устройства), а для прошивки выполните `pip install esptool`.

### macOS

Распакуйте архив, откройте `.dmg` из него и перетащите приложение в `/Applications`. Сборка пока не нотаризована, поэтому первый запуск нужно подтвердить вручную: нажмите на приложение правой кнопкой, выберите **Открыть** и подтвердите. Если macOS всё равно не даёт запустить, снимите флаг карантина:

```sh
xattr -dr com.apple.quarantine /Applications/<app name>.app
```

Для прошивки нужно `pip install esptool`.

### Android

1. Скачайте `signed-bruce-app-release.apk` на телефон.
2. Разрешите установку из браузера или файлового менеджера, когда появится запрос (**Установка неизвестных приложений**).
3. Откройте APK и установите приложение.

Для подключения по USB нужен телефон с поддержкой USB OTG и OTG-кабель либо адаптер.

### iOS

Файл `.ipa` не подписан для обычного распространения, поэтому установить его можно только со своей подписью. Выберите то, что у вас уже есть:

* **Sideloadly / AltStore** — установка `.ipa` с бесплатным Apple ID. Подписанные так приложения работают **7 дней**, после чего их нужно переустанавливать.
* **Xcode** — склонируйте репозиторий и соберите на устройство (Xcode 16+). С платным аккаунтом Apple Developer срок подписи увеличивается до года.

Требуется **iOS 17 или новее** на реальном iPhone и включённый BLE API устройства: **Config → Advanced → Toggle BLE API** (по умолчанию он выключен, и без него приложение ничего не найдёт).

!!! note
    Bruce Remote не умеет прошивать. iOS не даёт доступа к Web Serial или USB serial, а в прошивке нет OTA — экран Firmware только сравнивает версии и даёт ссылку на [Web Flasher](https://bruce.computer/flasher){target="_blank" rel="noopener"}, который работает на компьютере.

## Подключение

**Bruce App (десктоп / Android)** общается с устройством по USB serial — для прошивки и команд. Для зеркалирования экрана включите WebUI на устройстве, подключитесь к WiFi-точке доступа Bruce, затем введите `bruce.local` или IP-адрес устройства в панели Screen Mirror и нажмите **Start Mirror**.

**Bruce Remote (iOS)** работает только по BLE. Включите BLE API на устройстве и нажмите **Connect** — Bruce рекламируется под именем `Bruce`.
