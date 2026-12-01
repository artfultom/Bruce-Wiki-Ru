# Serial

Bruce принимает команды через serial.

Список поддерживаемых команд:

> ir, subghz, music_player, say, led, power, clock, screen, color, tone, gpio, i2c, storage, settings, factory_reset, badusb, js, crypto, uptime, date, free, info, webui, loader

Большинство этих команд совместимы с [Flipper Zero CLI](https://docs.flipper.net/development/cli#0Z9fs){target="_blank" rel="noopener"}.


## Как отправлять команды

* Через веб-терминал
    * [Spacehunh Serial Terminal](https://terminal.spacehuhn.com/){target="_blank" rel="noopener"}
    * [ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/){target="_blank" rel="noopener"}
* Через [монитор порта Arduino IDE](https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-serial-monitor/){target="_blank" rel="noopener"}, [Putty](https://pbxbook.com/voip/sputty.html){target="_blank" rel="noopener"} или любое другое приложение для работы с serial
* Из терминала или bash-скрипта: `echo "say My name is Bruce" | busybox microcom -s 115200 /dev/ttyACM0  -t 1000`
* Через [python-скрипт](https://github.com/wh00hw/pyFlipper){target="_blank" rel="noopener"}
* Со смартфона через [SerialManager](https://github.com/delletenebre/SerialManager2){target="_blank" rel="noopener"} или [Serial USB Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_usb_terminal){target="_blank" rel="noopener"}
* Через [WebUI](webui.md#serial-команды)
    * с помощью кнопки `Serial Cmd`
    * через curl или подобное: `curl -XPOST "http://bruce.local/cm" -d "cmnd=say My name is Bruce"`

Параметры serial-подключения:

* Скорость: 115200
* 8 бит данных, 1 стоп-бит, без чётности, без управления потоком


## Справочник команд

TODO: список неполный

| Полная команда | Аргументы | Описание | Псевдоним |
| ------------ | --------- | ----------- | ----------- |
| `ir rx` | `<timeout>` (в секундах, по умолчанию 10 с) | Принять ИК-сигнал и вывести дамп в serial. | |
| `ir rx raw` | `<timeout>` (в секундах, по умолчанию 10 с) | Принять ИК-сигнал в режиме RAW и вывести дамп в serial. | |
| `ir tx` | `<protocol> <address> <decoded_value>` | Отправить собственный декодированный ИК-сигнал. | |
| `ir tx_from_file` | `<ir file path>` | Отправить ИК-сигнал, сохранённый в хранилище. | |
| `subghz rx` | `<timeout>` (в секундах, по умолчанию 10 с) | Принять RF-сигнал и вывести дамп в serial. | `rf rx` |
| `subghz rx raw` | `<timeout>` (в секундах, по умолчанию 10 с) | Принять RF-сигнал в режиме RAW и вывести дамп в serial. | `rf rx raw` |
| `subghz tx` | `<decoded_value> <frequency> <te> <count>` | Отправить собственный декодированный RF-сигнал. | `rf tx` |
| `subghz tx_from_file` | `<sub file path>` | Отправить RF-сигнал, сохранённый в хранилище. | |
| `music_player` | `<audio file path>` | Воспроизвести аудиофайл (нужен динамик). | `play` |
| `tone` | `<frequency> <duration>` | Воспроизвести один прямоугольный тон (нужен динамик) | `beep` |
| `say` | `<text>` | Синтез речи (нужен динамик) | |
| `led` | `<r/g/b> <0-255>` | Изменить основной цвет интерфейса | |
| `power` | `<off/reboot/sleep>` | Управление питанием | |
| `clock` | | показать интерфейс часов | |
| `gpio mode` | `<pin number> <0/1>` | задать режим вывода GPIO (0=вход, 1=выход). | |
| `gpio set` | `<pin number> <0/1>` | прямое управление выводом GPIO (0=выкл., 1=вкл.). | |
| `i2c scan` | | поиск модулей на шине I2C. Результаты выводятся в serial. | |
| `storage` | `<list/remove/mkdir/rename/read/write/copy/md5/crc32>` `<file path>` | Основные команды работы с файлами. Путь всегда указывается относительно корня. По умолчанию используется SD-карта, если она есть. | `ls, dir, md, ren, cat, type, cp, md5, crc32` |
| `settings` | | показать все текущие настройки | `set` |
| `settings` | `<name>` | показать значение одной настройки | `set` |
| `settings` | `<name> <new value>` | изменить значение одной настройки | `set` |
| `factory_reset` | | сбросить bruce.conf к значениям по умолчанию | |


## Примеры

!!! warning

    Имена файлов чувствительны к регистру только в LittleFS, а пробелы и escape-символы в них использовать нельзя.

### Синтез речи (нужен динамик)

```
say My name is Bruce
```

### Воспроизведение музыки из Doom (нужен динамик)

```
music_player doom:d=4,o=5,b=112:16e4,16e4,16e,16e4,16e4,16d,16e4,16e4,16c,16e4,16e4,16a#4,16e4,16e4,16b4,16c,16e4,16e4,16e,16e4,16e4,16d,16e4,16e4,16c,16e4,16e4,a#4,16p,16e4,16e4,16e,16e4,16e4,16d,16e4,16e4,16c,16e4,16e4,16a#4,16e4,16e4,16b4,16c,16e4,16e4,16e,16e4,16e4,16d,16e4,16e4,16c,16e4,16e4,a#4,16p,16a4,16a4,16a,16a4,16a4,16g,16a4,16a4,16f,16a4,16a4,16d#,16a4,16a4,16e,16f,16a4,16a4,16a,16a4,16a4,16g,16a4,16a4,16f,16a4,16a4,d#
```

### Перевод устройства в режим сна

```
power sleep
```

### Выключение телевизора LG декодированным кодом NEC

```
ir tx NEC 04000000 08000000
```

### Выключение кондиционера LG по RAW-файлу ИК-команд (уже сохранённому в ФС)

```
ir tx_from_file AC_LG_SX122CL_off.ir
```

### Включение розетки с дистанционным управлением по декодированному .sub-файлу (уже сохранённому в ФС)

```
subghz tx_from_file plug1_on.sub
```

### Отправка своей RF-команды (формат `{3-byte hex_key} {frequency} {te} {count}`)

```
subghz tx 445533 433920000 174 10
```

### Запуск скрипта BadUSB (уже сохранённого в ФС)

```
badusb run_from_file HelloWorld.txt
```

### Перевод вывода в режим цифрового выхода (только для свободных GPIO, через Arduino `pinMode()`)

```
gpio mode 2 0
```

### Установка значения вывода (только для свободных GPIO, через Arduino `digitalWrite()`)

```
gpio set 2 0
```

### Чтение значения вывода (только для свободных GPIO, через Arduino `digitalRead()`)

```
gpio read 2
```

### Чтение файла и вывод его содержимого в консоль

```
storage read BruceRF/bruce_0.sub
```

### Список файлов в корне (SD-карта, если есть, иначе LittleFS)

```
storage list /
```

### Удаление файла

```
storage remove BruceRF/bruce_0.sub
```

### Сканирование подключённых I2C-устройств

```
i2c
```

### Просмотр настроек

```
settings
```

### Изменение настройки радиомодуля

```
settings RfModule 1
```

### Сброс настроек к значениям по умолчанию

```
factory_reset
```
