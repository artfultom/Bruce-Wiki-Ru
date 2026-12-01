---
title: GPS
---
# GPS

Добавляет устройству поддержку GPS. Пригодится для [вардрайвинга](../features/gps.md#wardriving) и [GPS-трекинга](../features/gps.md#gps-tracker).


## Настройка

В зависимости от GPS-модуля и устройства может понадобиться изменить [скорость порта](#baud-rate) и [выводы GPS](#gps-pins).

!!! info
    GPS-модули работают по UART/serial, поэтому при подключении обязательно меняйте местами выводы TX и RX.
    `TX -> RX` и `RX -> TX`

### Baud Rate

GPS -> Config -> Baudrate

* 9600
* 19200
* 38400
* 57600
* 115200

### GPS Pins

GPS -> Config -> GPS Pins

При необходимости выводы RX и TX можно назначить иначе, чем по умолчанию.


## Модули

### NEO-6M

**Скорость по умолчанию:** 9600

[Найти на AliExpress](https://www.aliexpress.com/w/wholesale-NEO-6M.html){target="_blank" rel="noopener"}

![NEO-6M](gps-neo6m.png){ width="200" }


### ATGM336H

[Найти на AliExpress](https://www.aliexpress.com/w/wholesale-ATGM336H.html){target="_blank" rel="noopener"}

**Скорость по умолчанию:** 9600

![ATGM336H](gps-atgm336h.png){ width="200" }


### GPS-модуль M5Stack

[Найти в магазине M5Stack](https://shop.m5stack.com/products/gps-bds-unit-v1-1-at6668){target="_blank" rel="noopener"}

**Скорость по умолчанию:** 9600

![GPS-модуль M5Stack](../external-modules/gps-m5stack-gps.png){ width="200" }


## Устройства и схемы подключения

### [M5Stack StickC — GPS](../wiring-diagrams/m5stickc/gps.md)


### [M5StickS3 — GPS](../wiring-diagrams/m5sticks3/gps.md)


### [M5Stack Cardputer — GPS](../wiring-diagrams/cardputer/gps.md)


### [M5Stack Cardputer Adv — GPS](../wiring-diagrams/cardputer-adv/gps.md)


### [Lilygo T-Embed CC1101 — GPS](../wiring-diagrams/t-embed/gps.md)


### [CYD — GPS](../wiring-diagrams/cyd/gps.md)
