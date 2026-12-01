# Создание темы

## Изображения

Bruce принимает **.bmp**, **.jpg**, **.gif** и **.png** (последний недоступен в LITE_VERSION) для главного меню, но чем крупнее изображение, тем дольше оно рисуется на экране, **поэтому старайтесь держать файлы небольшими**.

Рекомендуемая высота изображений:

| Устройство | Размер экрана | Высота |
| --- | --- | --- |
| Cardputer и StickCPlus | 240x135 | 105px |
| Lilygo T-Embed | 320x170 | 140px |
| Core / CYD | 320x240 | 180px |
| Lilygo T-LoRa Pager | 480×222 | 192px |
| Своё разрешение | Любое | на 30px меньше высоты экрана |


## Файл темы

Настройки темы хранятся в `.json`-файле такой структуры:

```
{
  "wifi":"wifi.png",
  "ble":"ble.png",
  "rf":"rf.png",
  "rfid":"rfid.png",
  "fm":"fm.png",
  "ir":"ir.png",
  "files":"files.png",
  "gps":"gps.png",
  "nrf":"nrf.png",
  "interpreter":"interpreter.png",
  "clock":"clock.png",
  "lora":"lora.png",
  "others":"others.png",
  "connect":"connect.png",
  "config":"config.png",
  "priColor":"ffff",
  "secColor":"aaaa",
  "bgColor":"0",
  "border":0,
  "label":0,
  "boot_img":"boot.gif",
  "boot_sound":"boot.wav",
  "ledBright": 100,
  "ledColor": "960064",
  "ledEffect": 0,
  "ledEffectSpeed": 3,
  "ledEffectDirection": 1
}
```

* **Цвета (кроме LED):** коды задаются в **RGB565** — это 16-битный формат, поэтому переводите цвет с помощью [этого инструмента](https://rgbcolorpicker.com/565){target="_blank" rel="noopener"}.
* **Цвета LED:** коды задаются в HEX.
* **border:** 0 или 1; 1 — оставить рамки интерфейса
* **label:** 0 или 1; 1 — показывать подписи интерфейса (в этом случае используйте изображения на 50px меньше)


## Конструктор тем

[Bruce Theme Builder](https://bruce.computer/build_theme.html){target="_blank" rel="noopener"} поможет подготовить изображения, настройки и `.json`-файл. На выходе вы получите `.zip`, который **нужно распаковать** на устройстве — в LittleFS или на SD-карте.
