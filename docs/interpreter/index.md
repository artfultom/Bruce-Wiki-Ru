# Документация

Добро пожаловать в документацию по JavaScript API Bruce. Здесь описаны все JavaScript-модули, доступные в интерпретаторе прошивки Bruce.

## Обзор

В прошивку Bruce встроен мощный интерпретатор JavaScript на основе [MicroQuickJS](https://github.com/bellard/mquickjs){target="_blank" rel="noopener"}, который даёт доступ к аппаратуре и функциям устройства через богатый набор API. С их помощью можно писать собственные скрипты для взаимодействия с устройством, автоматизации и разработки.

На JavaScript можно создавать приложения и даже игры.

## Доступные модули

JavaScript API разделён на несколько модулей, каждый отвечает за свою часть функциональности устройства:

### Core-модули

* **[Global](modules/core/globals.md)** — глобальные вспомогательные функции и таймеры
* **[Math](modules/core/math.md)** — расширенные математические функции
* **[Runtime](modules/core/runtime.md)** — управление выполнением скрипта
* **[Console](modules/core/console.md)** — вывод сообщений в консоль/serial
* **[Device](modules/core/device.md)** — информация об устройстве и состоянии системы
* **[Dialog](modules/core/dialog.md)** — диалоги и запросы к пользователю
* **[Display](modules/core/display.md)** — графика, вывод текста и управление экраном
* **[Keyboard](modules/core/keyboard.md)** — ввод с экранной клавиатуры
* **[Notification](modules/core/notification.md)** — визуальные уведомления и индикация
* **[Storage](modules/core/storage.md)** — работа с файловой системой и хранение данных

### Аппаратные модули

* **[Audio](modules/hardware/audio.md)** — воспроизведение звука и генерация сигналов
* **[BadUSB](modules/hardware/badusb.md)** — эмуляция USB HID-клавиатуры
* **[GPIO](modules/hardware/gpio.md)** — управление выводами общего назначения
* **[I2C](modules/hardware/i2c.md)** — обмен данными по шине I2C
* **[Infrared](modules/hardware/ir.md)** — передача и приём ИК-сигналов
* **[Microphone](modules/hardware/mic.md)** — запись звука с микрофона
* **[RFID](modules/hardware/rfid.md)** — работа с метками RFID/NFC
* **[Serial](modules/hardware/serial.md)** — обмен данными по serial и вывод в консоль
* **[Sub-GHz](modules/hardware/subghz.md)** — работа с радиоэфиром Sub-GHz
* **[WiFi](modules/hardware/wifi.md)** — подключение к WiFi и HTTP-запросы

## С чего начать

1. Скрипты запускаются через раннер скриптов прошивки Bruce
2. Большинство модулей не загружаются автоматически — их нужно подключать так: `var moduleName = require("moduleName");`
3. Функции вызываются прямо на объекте модуля (например, `display.drawText(...)`)
4. Большинство функций возвращают `undefined`, если в документации не указано иное

## Пример использования

```javascript
// Выводим hello world
var display = require("display");
display.setTextSize(2);
display.setTextColor(display.color(255, 255, 255));
display.drawString("Hello World!", 10, 10);

// Мигаем светодиодом
var notification = require("notification");
notification.blink(3000);

// Получаем сведения об устройстве
var device = require("device");
const deviceName = device.getName();
const batteryLevel = device.getBatteryCharge();
console.log(`Device: ${deviceName}, Battery: ${batteryLevel}%`);
```

## Обработка ошибок

Большинство функций при ошибке бросают JavaScript-исключения. Для обработки используйте блоки try-catch:

```javascript
var storage = require("storage");
try {
    const data = storage.read("/config.json");
    const config = JSON.parse(data);
} catch (error) {
    console.log("Failed to read config:", error.message);
}
```

## Производительность

* Интерпретатор JavaScript работает на встраиваемой системе с ограниченными ресурсами
* Не выделяйте память в циклах без необходимости
* Вызывайте `gc()`, чтобы запустить сборку мусора
* В критичных по скорости участках предпочитайте встроенные функции собственным реализациям на JavaScript
