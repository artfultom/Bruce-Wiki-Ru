# JS Interpreter

![Главное меню JS Interpreter](js-interpreter-main-menu.png)

JS Interpreter в Bruce позволяет создавать приложения и игры на JavaScript.

![JS Interpreter](js-interpreter.png)

## Примеры скриптов

[Примеры скриптов лежат здесь](https://github.com/BruceDevices/firmware/tree/main/sd_files/interpreter){target="_blank" rel="noopener"}.

## Как загрузить свои скрипты на устройство

Скопируйте нужные скрипты в папку `/BruceJS` — после этого они появятся в меню `JS Interpreter`.

Удобнее всего это делать через [WebUI](../controlling-device/webui.md).

При загрузке скриптов в Bruce учитывайте:

* **Загружать можно только файлы JavaScript (`.js`).**
* Если у вас **файлы TypeScript (`.ts`)**, их сначала нужно [**скомпилировать в JavaScript** (`.js`)](../interpreter/typescript.md).

## Как писать скрипты

Подробнее о JS Interpreter — [здесь](../interpreter/index.md)


## ProtoPirate

В [руководстве по ProtoPirate](protopirate.md) описаны предлагаемое JS-приложение, требования к прошивке, штатные элементы управления Bruce и известные ограничения.
