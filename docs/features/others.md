---
tags:
  - _TODO
todo: More documentation on BadUSB
      Needs updating when Matt (@emericklaw) publishes the BadUSB update
---
# Others

![Главное меню Others](others-main-menu.png)

Функции, которым не нашлось места в других меню.

![Others](others.png)


## QRCodes

Показывает QR-коды для точки доступа Bruce или для произвольной строки.

Их можно прописать в [bruce.conf](../configuration/bruce.conf.md).


## Megladon

Станьте Брюсом и съешьте всю рыбу в океане!


## Mic Spectrum

Показывает спектр звука, который улавливает микрофон устройства.

## Mic Record

Записывает звук с микрофона устройства и сохраняет его в файл `.wav`.


## BadUSB

Поддерживаются пейлоады DuckyScript.

Подробнее о том, как писать собственные DuckyScript-скрипты, [читайте здесь](https://docs.hak5.org/hak5-usb-rubber-ducky/ducky-script-basics/hello-world){target="_blank" rel="noopener"}.

### Запуск скриптов BadUSB

* Создайте пейлоад и загрузите его на устройство — можно через [WebUI](../controlling-device/webui.md).
* После загрузки выберите в меню пункт BadUSB и найдите файл на устройстве.
* При подключении к другому устройству воспроизведение скрипта начнётся автоматически


#### Другие способы

1. Через файловый менеджер SDCard/LittleFS в меню «Others» (выберите `.txt`-файл)
2. Удалённо через [WebUI](../controlling-device/webui.md#возможности): нажмите на значок :material-play:, чтобы начать воспроизведение
3. Через [serial-команду](../controlling-device/serial.md), например `badusb run_from_file HelloWorld.txt`


### BadUSB на StickC и устройствах Core/Core2

Подробнее смотрите здесь: [M5StickC — CH9329](../wiring-diagrams/m5stickc/m5stickc-ch9329.png)


## USB Keyboard

Используйте устройство Bruce как USB-клавиатуру, подключив его к другому устройству.


## Clicker

USB-кликер мышью: можно задать задержку между кликами. Обычно применяется для автоматизации в кликер-играх.


## iButton

Чтение, запись и копирование информации с iButton.


### Схема подключения

![Как подключить](others-ibutton.png)


## Timer

Простой таймер: задайте часы, минуты и секунды, после чего прозвучит сигнал и таймер закроется.
