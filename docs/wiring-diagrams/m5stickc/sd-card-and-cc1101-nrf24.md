---
title: SD-карта и CC1101/NRF24
---
# M5StickC — SD-карта и CC1101/NRF24

## Что понадобится

* [Модуль SD-карты](../../external-modules/sd-card-module.md#модули)
* Транзистор BC547 — [найти на AliExpress](https://www.aliexpress.com/w/wholesale-BC547.html){target="_blank" rel="noopener"}
* Резисторы [найти на AliExpress](https://www.aliexpress.com/w/wholesale-Resistors.html){target="_blank" rel="noopener"}
    * 1x 10k
    * 1x 5k
* [CC1101](../../external-modules/cc1101.md#модули)
* [NRF24](../../external-modules/nrf24.md#модули)


## Выводы

!!! info
    Полная схема соединений приведена ниже


| CC1101/NRF | M5StickC |
| -: | - |
| GND - 1 | GND |
| VCC - 2 | 3V3 |
| GDO0 - 3 | G32 |
| CSN - 4 | G33 + подключение через резистор -> транзистор (база) |
| SCK - 5 | G0 |
| MOSI - 6 | G26 |
| MISO/GDO1 - 7 | G36/G25 |
| DGO2 - 8 | Не подключён |

| Модуль SD-карты | M5StickC |
| -: | - |
| 3V3 - 1 | 3V3 |
| CS - 2 | Транзистор (коллектор) |
| MOSI - 3 | G26 |
| CLK - 4 | G0 |
| MISO - 5 | G36/G25 |
| GND - 6 | GND |


## Схема подключения

!!! info
    Не забудьте выбрать Shared SPI

    **CC1101:** `RF -> Config -> RF Module -> CC1101 (Shared SPI)`

    **NRF24:** `NRF24 -> Config Pins -> NRF24 (Shared SPI)`

На схеме показан CC1101; для NRF24 подключение такое же.

[Открыть в Cirkit Designer](https://app.cirkitdesigner.com/project/b5f4d910-647c-4dd4-b1b1-efeff06263fa){target="_blank" rel="noopener"}

![M5StickC — SD Card and CC1101](m5stickc-sd-card-and-cc1101.png){ width="400" }
