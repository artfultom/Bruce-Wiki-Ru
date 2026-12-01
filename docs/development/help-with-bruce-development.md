# Помощь в разработке Bruce

## Что понадобится

Для начала нужно склонировать репозиторий и собрать Bruce из исходников.

Документация здесь:

1. [необязательно], но рекомендуется: работа в [виртуальном окружении Python](https://github.com/pyenv/pyenv-virtualenv){target="_blank" rel="noopener"}
    * Это не нужно, если вы используете VSCode и PlatformIO
2. [Сборка прошивки](building-from-source.md)
3. [Установка прошивки](../how-to-install.md#ручная-прошивка)


## Добавление поддержки новых устройств

Подробнее [здесь](porting-to-devices.md).


## Структура Bruce

Основной код — в `src/core`, модули — в `src/modules`.

В репозитории `module` на каждую категорию отведена своя папка. Если сомневаетесь, куда положить файлы своего модуля, спросите в Bruce Discord.


### Пример

Если мы хотим создать меню и модуль LoRa, создаём новый каталог и новые файлы:

```
.
└── src/
    ├── core/
    │   └── menu_items/
    │       ├── LoRaMenu.h
    │       └── LoRaMenu.cpp
    └── modules/
        └── lora/
            ├── lora.h
            └── lora.cpp
...
```


## Зависимости

Если нужно подключить новую библиотеку, есть два варианта:

1. Использовать менеджер пакетов `pio`
2. Прописать `lib_deps` в `platformio.ini`
3. Положить свою библиотеку в `lib/`


### Менеджер пакетов PIO

Найти и установить библиотеки можно так:

```bash
pio pkg search mylib
pio pkg install -l mylib
```

!!! warning

    Не коммитьте автоматически созданный файл `platform.io`. Вместо этого добавьте библиотеку в нужный раздел файла. Или спросите в Discord, куда её прописать.


### Свои библиотеки

Положите библиотеку в `lib/mylib`. Затем её можно подключить так:

```C
#include "../lib/mylib/mylib.h"
```


## Пример разработки

Для примера посмотрим, как добавить в Bruce модуль LoRa. Это RF-модуль на 868 МГц со своим протоколом. Но как именно работает LoRa, нас не интересует — это просто пример.

Можно либо дополнить существующее меню, либо создать новый пункт в главном меню.


### Добавление нового пункта главного меню

Пункт регистрируется созданием двух файлов:

* `src/core/menu_items/LoRaMenu.h`
* `src/core/menu_items/LoRaMenu.cpp`

В `LoRaMenu.h` объявляем объект меню с обязательными методами:

* `optionsMenu()` --> объявляет пункты меню
* `drawIcon()` --> рисует значок

Выглядит это так:

```C
#ifndef __LORA_MENU_H__
#define __LORA_MENU_H__
#include <MenuItemInterface.h>

class LoRaMenu : public MenuItemInterface {
public:
    LoRaMenu() : MenuItemInterface("LoRa") {}

    void optionsMenu(void);
    void drawIcon(float scale);
    bool hasTheme() { return bruceConfig.theme.lora; }
    String themePath() { return bruceConfig.theme.paths.lora; }

private:
    void configMenu(void);
};

#endif
```

В `LoRaMenu.cpp` объявляем нужные методы. Что в них писать — разберём ниже в этом примере.

```C
#include "LoRaMenu.h"
#include "core/display.h"
#include "modules/lora/lora.h"

void LoRaMenu::optionsMenu() {
    // Пригодится позже

    delay(200);
    loopOptions(options,false,true,"LoRa");
}

void LoRaMenu::drawIcon() {
    // Пригодится позже
}
```

С регистрацией всё. Теперь нужно написать содержимое двух объявленных методов:

1. `LoRaMenu::optionsMenu()` --> описание меню, открывающегося при выборе главного пункта
2. `LoRaMenu::drawIcon()` --> значок, который рисуется на экране


#### Рисуем значок

![Главное меню](help-with-bruce-development-example-lora-menu.png)

**drawIcon()**
Эта функция позволяет нарисовать свой значок. Для рисования доступны такие функции:

| Функция | Описание |
| ------------ | --------------- |
| `tft.drawLine()` | Нарисовать простую линию |
| `tft.drawRect()` | Нарисовать прямоугольник |
| `tft.drawRoundRect()` | Нарисовать прямоугольник со скруглёнными углами |
| `tft.drawCentreString()` | Вывести текст по центру экрана |
| `tft.drawCircle()` | Нарисовать окружность |
| `tft.drawArc()` | Нарисовать дугу |
| `tft.fillRect()` | Нарисовать и залить прямоугольник |
| `tft.fillRoundRect()` | Нарисовать и залить прямоугольник со скруглёнными углами |
| `tft.fillCircle()` | Нарисовать и залить окружность |
| `tft.fillScreen()` | Залить весь экран |

Вот пример реализации в `src/core/menu_items/LoRaMenu.cpp`:

```C
void LoRaMenu::drawIcon() {
  clearIconArea();

  tft.drawArc(19+iconX,45+iconY,12,10,130,230,FGCOLOR,BGCOLOR);
  tft.drawArc(19+iconX,45+iconY,22,20,130,230,FGCOLOR,BGCOLOR);
  tft.drawArc(19+iconX,45+iconY,32,30,130,230,FGCOLOR,BGCOLOR);
  tft.drawCentreString("L o R a",40+iconX, 40+iconY, SMOOTH_FONT);
}
```


#### Меню пунктов

![Меню пунктов](help-with-bruce-development-example-lora-options-menu.png)

##### LoRaMenu::optionsMenu()

Нужно объявить пункты — так, как мы начали в `src/core/menu_items/LoRaMenu.cpp`. Для этого используется функция `loopOptions()`.

Она принимает объект `options`. Элементы `*_run` — это функции, которые вызываются при выборе пункта пользователем. Пока таких функций нет.

Вот пример:

```C
void LoRaMenu::optionsMenu() {
  options = {
    {"LoRa Gw",         [=]() { lora_gw_run(); }},
    {"Messenger",       [=]() { lora_msg_run(); }},
    {"Scan nets",       [=]() { lora_scan_run(); }},
    {"Main Menu",       [=]() { backToMenu(); }}
  };
  delay(200);
  loopOptions(options,false,true,"LoRa");
}
```

##### Возврат в главное меню

Используйте вызов `backToMenu()`. Он всего лишь переключает глобальный boolean `returnToMenu`. Так можно реализовать возврат в главное меню:

```C
if (!returnToMenu) {
  // ваш код
}

// после последнего вызова управление вернётся в главное меню
```


### Добавление и изменение подменю

![Подменю](help-with-bruce-development-example-lora-sub-menu.png)

Может понадобиться нарисовать подменю: например, при сканировании сети пользователь выбирает нужный пункт, а затем появляется подменю с найденными результатами. Делается это точно так же, как обычное меню, — система сама определит, что вы находитесь в подменю. Более того, пункты подменю можно создавать динамически, например так.

Это особенность конкретного модуля, поэтому объявление будет в `src/modules/lora/lora.h`:

```C
void lora_scan_run();
```

Вот пример простого сканирования с динамическими пунктами в `src/modules/lora.cpp`:

```C
void lora_scan_run() {
  char number[1];

  // Показываем баннер, пока сканирование идёт в фоне
  displayRedStripe("Scanning..", TFT_WHITE, FGCOLOR);
  delay(2000);

  options = { };
  for(int i=1; i<10; i++) {
    sprintf(number, "Scan %d", i);
    options.push_back({number,    [=]()  { /*do_things(i);*/ }});
  }
  options.push_back({"Main menu", [=]() { backToMenu(); }});

  delay(200);
  loopOptions(options);
  delay(200);
}
```


### Функции модуля

Теперь можно приниматься за основные функции модуля. Выше мы уже вызвали `lora_gw_run()` и `lora_msg_run()`. Объявите их в `src/modules/lora/lora.h`:

```C
void lora_scan_run();
void lora_gw_run();
void lora_msg_run();
```

Затем напишите сами функции в `src/modules/lora/lora.cpp`:

```C
#include "lora.h"

// Важные подключения для работы с кнопками, клавиатурой, экраном и т. д.
#include "core/globals.h"
#include "core/display.h"
#include "core/mykeyboard.h"

void lora_gw_run() {
  // Здесь что-то делаем
}

void lora_msg_run() {
  // Здесь что-то делаем
}
```
