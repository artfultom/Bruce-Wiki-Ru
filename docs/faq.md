# FAQ

## Как передать файлы в хранилище SD/LittleFS и обратно?

Воспользуйтесь [WebUI](controlling-device/serial.md).


## Пароли по умолчанию?

В режиме точки доступа пароль WiFi-сети — `brucenet`.

Для WebUI имя пользователя — `admin`, пароль — `bruce`. Их можно изменить в [настройках WebUI](controlling-device/webui.md#настройки).


## ИК/RF передатчик или приёмник не работает?

* [ИК требует прямой видимости между передатчиком и приёмником](https://www.quora.com/Does-an-IR-remote-need-a-line-of-sight){target="_blank" rel="noopener"}, а её легко перекрыть твёрдым предметом. Свет может отражаться от некоторых поверхностей и всё же доходить до приёмника, но на это лучше не рассчитывать. [Другие источники ИК-света, например солнце, тоже создают помехи](https://www.garagedoordoctorllc.com/can-sunlight-exposure-affect-garage-door-sensors/){target="_blank" rel="noopener"}.
* RF-сигналы распространяются во все стороны и прямой видимости не требуют, но их [тоже могут перекрывать твёрдые предметы](https://jemengineering.com/blog-5-ways-physical-objects-impact-rf-signals/){target="_blank" rel="noopener"}, особенно металлические.
* Попробуйте сблизить передатчик и приёмник (меньше 10 см): у многих дешёвых модулей слабая дальность и высокий уровень шума.
* Если модуль не входит в список официально поддерживаемых, ещё раз проверьте выводы. Их можно [изменить в настройках](https://www.youtube.com/watch?v=i4wRNeGQJfw){target="_blank" rel="noopener"}.
* Проверьте, что модуль активен и работает во время передачи:
    * для ИК можно [посмотреть на ИК-светодиод через камеру смартфона](https://www.youtube.com/watch?v=i4wRNeGQJfw){target="_blank" rel="noopener"} — он должен мигать.
    * проверьте активность на выводе данных, светодиоде или антенне мультиметром или осциллографом.
    * сравните сигналы с помощью другого устройства: например, [rtl_433](https://github.com/merbanan/rtl_433){target="_blank" rel="noopener"} для RF, [Tasmota](https://tasmota.github.io/docs/Tasmota-IR/){target="_blank" rel="noopener"} или [Broadlink RM4 Pro](https://www.ibroadlink.com/productinfo/762672.html){target="_blank" rel="noopener"} — для ИК и RF.
* Большинство RF-модулей работают только на частоте 433 МГц с модуляцией ASK/OOK. Проверьте, совместим ли ваш `.sub`-файл или исходный сигнал.
* Посмотрите [лог serial](controlling-device/serial.md) на ошибки: некоторые сигналы [не удаётся декодировать](https://github.com/BruceDevices/firmware/issues/216){target="_blank" rel="noopener"}.
* Даже если сигнал декодируется корректно, устройства могут использовать [плавающие коды](https://en.m.wikipedia.org/wiki/Rolling_code){target="_blank" rel="noopener"} или другие механизмы защиты от повторов.


## В моём устройстве нет функции X

Посмотрите таблицу совместимых устройств внизу [главной страницы Bruce](https://bruce.computer){target="_blank" rel="noopener"}.

Например, BadUSB доступен только на устройствах с ESP32-S3.


## Моя плата не поддерживается

Для неподдерживаемых плат Bruce нужно портировать самостоятельно.

Подробнее — в документации [Портирование на новые устройства](development/porting-to-devices.md).


## Какие файлы можно положить на SD-карту?

Примеры файлов есть [здесь](https://github.com/BruceDevices/firmware/tree/main/sd_files){target="_blank" rel="noopener"}.

В том числе:

* [Evil Portal](https://github.com/BruceDevices/firmware/tree/main/sd_files/portals){target="_blank" rel="noopener"}
* [NFC](https://github.com/BruceDevices/firmware/tree/main/sd_files/nfc){target="_blank" rel="noopener"}
* [Инфракрасные коды](https://github.com/BruceDevices/firmware/tree/main/sd_files/infrared){target="_blank" rel="noopener"}

Ещё два очень полезных внешних источника:

* [RF `.sub`-файлы](https://github.com/Zero-Sploit/FlipperZero-Subghz-DB/tree/main/subghz){target="_blank" rel="noopener"}
* [ИК `.ir`-файлы](https://github.com/Lucaslhm/Flipper-IRDB){target="_blank" rel="noopener"}


## Как настроить Bruce под себя?

Вместо стандартной заставки можно поставить свою: положите изображение `boot.jpg` или `boot.gif` в корень файловой системы. Там же можно положить `boot.wav` — он будет звучать при запуске.
Кроме того, изображения можно отрисовывать на самом Bruce через менеджер LittleFS или SD-карты.
