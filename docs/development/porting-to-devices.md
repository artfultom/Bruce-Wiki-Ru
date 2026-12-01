# Портирование на новые устройства

Для неподдерживаемых плат и устройств нужно вручную добавить новое [окружение конфигурации](https://docs.platformio.org/en/latest/projectconf/sections/env/index.html){target="_blank" rel="noopener"} в [platformio.ini](https://github.com/BruceDevices/firmware/blob/main/platformio.ini){target="_blank" rel="noopener"} и папку `boards`, а также описать выводы для подключаемых модулей, кнопок и экрана.

Затем [соберите прошивку для нового окружения](building-from-source.md). В зависимости от платы может потребоваться больше правок в коде.


## Headless-режим

Для плат без экрана и кнопок можно использовать [Headless Mode](../controlling-device/headless-mode.md). Такими платами можно управлять через [навигатор WebUI](../controlling-device/webui.md#навигатор) и [serial](../controlling-device/serial.md).


## Пример окружения

Пример окружения для [платы esp32-s3-devkitc-1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html){target="_blank" rel="noopener"} [описан здесь](https://github.com/BruceDevices/firmware/blob/main/boards/ESP-General/ESP-General.ini){target="_blank" rel="noopener"}; он должен подойти для любой headless-платы на ESP32-S3.


## Файлы

```
.
├── platformio.ini
└── boards
    ├── _boards_json
    │   └── [board].json
    └── [board]
        ├── interface.cpp
        ├── pins_arduino.h
        └── [board].ini
...
```

Вместо `[board]` подставьте имя платы


### platformio.ini

Добавьте запись в раздел `default_envs`.


### boards/_boards_json/\[board].json

Это конфигурация платы. Что именно нужно — смотрите на примере других плат.

Вот официальный пример и то, что мы реально используем — [здесь](https://github.com/platformio/platform-espressif32/blob/master/boards/esp32-s3-devkitc-1.json){target="_blank" rel="noopener"}


### boards/pinouts/pins_arduino.h

Здесь задаются флаги и распиновка платы. Что именно нужно — смотрите на примере других плат.

Вот официальный пример и то, что мы реально используем — [здесь](https://github.com/espressif/arduino-esp32/blob/master/variants/esp32s3/pins_arduino.h){target="_blank" rel="noopener"}


### boards/\[board]/interface.cpp

Здесь добавляется код инициализации, специфичный для платы.


### boards/\[board].ini

Это конфигурация PlatformIO для устройства. Что именно нужно — смотрите на примере других плат.


### .github/workflows/buil_parallel.yml

Это последний файл, который нужно изменить, чтобы добавить сборку нового устройства: просто добавьте строку с выбранным ранее окружением и укажите адрес загрузчика.
