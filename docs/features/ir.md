---
tags:
  - _TODO
todo: Properly document each menu feature
---
# IR

![Главное меню IR](ir-main-menu.png)

Разные инфракрасные функции: TV-B-Gone, отправка и приём ИК-команд.

![IR](ir.png)

## Поддерживаемые модули

### Встроенные варианты

* **Инфракрасный излучатель** — в большинстве устройств он уже есть.
* **[M5Stack Mini Infrared Emitter & Receiver Unit](https://shop.M5Stack.com/products/ir-unit){target="_blank" rel="noopener"}** — этот модуль подключается проще, чем многие альтернативы.


### Неофициальные модули

* **[KY-005](https://arduinomodules.info/ky-005-infrared-transmitter-sensor-module/){target="_blank" rel="noopener"}**: ИК-передатчик
* **[KY-022](https://arduinomodules.info/ky-022-infrared-receiver-module/){target="_blank" rel="noopener"}**: ИК-приёмник

!!! warning

    Модули серии KY-* могут продаваться под другими названиями, а для нормальной дальности на платах с 3,3 В их иногда приходится дорабатывать. Подробности — в [источнике 1](https://www.reddit.com/r/AskElectronics/comments/183mhh6/increase_voltage_power_for_ir_led_powered_by_33v/){target="_blank" rel="noopener"} и [источнике 2](https://circuitdigest.com/forums/internet-things/how-interface-hx-53-ir-transmitter-infrared-sensor-module-esp32){target="_blank" rel="noopener"}.*

* **[Elecrow Arduino Infrared Remote Control IOT Smart IR Module](https://www.elecrow.com/arduino-infrared-remote-control-iot-smart-ir-module.html){target="_blank" rel="noopener"}**: стабильно работает при 3,3 В без доработок.
* **IR Hats для Raspberry Pi**: рассчитаны на 3,3 В; не проверялись, но должны работать.
* **[LOLIN D1 IR Shield](https://www.wemos.cc/en/latest/d1_mini_shield/ir.html){target="_blank" rel="noopener"}**: для подключения нужна пайка.
* **[Самодельная плата](https://tasmota.github.io/docs/IR-Remote/#related-projects){target="_blank" rel="noopener"}**: ещё один вариант для собственных проектов.


### Выводы по умолчанию

* **TX**: встроенный светодиод
* **RX**: GROVE_SCL


### Ищем информацию

* **Требуется**: сравнительный анализ дальности работы разных ИК-модулей.


## Неподдерживаемые и нерабочие модули

* **Приёмопередатчик YT-IRTM**: работает через serial и поддерживает только протокол NEC.
* **[Flirc](https://flirc.tv/){target="_blank" rel="noopener"}**: а также прочие безымянные ИК-приёмники и излучатели с USB/USB-C, например [такой](https://www.walmart.com/ip/Universal-Remote-Smartphone-IR-Controller-Adapter-USB-C-Infrared-Blaster-Control-for-Android-Phone-All-in-One-Air-Conditioner-TV-DVD-STB-Black/5426981611?selectedSellerId=101177603){target="_blank" rel="noopener"}.


## Возможности

* :white_check_mark: **TV-B-Gone**: отправляет ИК-сигналы, выключающие разные экраны.
* :white_check_mark: **Custom IR**: отправка своих ИК-кодов из файлов в LittleFS или на SD-карте.
* :white_check_mark: **IR Read**: чтение и декодирование входящих ИК-сигналов.


## Воспроизведение пейлоадов как на Flipper

Файлы `.ir` лежат здесь: [Infrared Payloads](https://github.com/BruceDevices/firmware/tree/main/sd_files/infrared){target="_blank" rel="noopener"}.

Много готовых пейлоадов есть и в [Lucaslhm/Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB){target="_blank" rel="noopener"}.


### Способы отправки `.ir`-файлов

1. **Приложение Custom IR** — выбирайте команды по одной в меню **IR**
2. **Файловый менеджер SDCard/LittleFS** — доступен в меню **Files** (отправляет все команды)
3. **[WebUI](../controlling-device/webui.md#возможности)** — нажмите значок :material-play: (отправляет все команды)
4. **Serial-команда** — например, `ir tx_from_file AC_LG_SX122CL_off.ir`; подробнее в [руководстве по serial-командам](../controlling-device/serial.md) (отправляет все команды)
