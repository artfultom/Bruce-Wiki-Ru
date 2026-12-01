---
tags:
  - _TODO
todo: Formatting
      Needs updating with all recent JS changes by Matt (@emericklaw)
      Possible changes with the upcomming migration away from Duktape
      Go through each function and check documentation
---
# Interpreter

## Guide for Coding with JavaScript in Bruce

The Bruce JS Interpreter allows you to create scripts or even games using JavaScript.

For legacy version of this page go here: [Interpreter Legacy](legacy.md)

Some [example scripts are here](https://github.com/BruceDevices/firmware/tree/main/sd_files/interpreter){target="_blank" rel="noopener"}.

You can copy your favourite scripts in the `/BruceJS` folder and have them listed in the ["Scripts" menu](https://github.com/BruceDevices/firmware/issues/258){target="_blank" rel="noopener"}.

For easier development, you can use [this bash script to upload code directly via serial](https://github.com/eadmaster/Bruce/blob/53090dabfdfb1ed19314b99abb441961c29469b2/bin/bruceserialrun){target="_blank" rel="noopener"}. (linux only)
Or this [TypeScript developement SDK](../typescript.md) works in linux and windows.

### Important: JavaScript Compatibility

* ❌ **No modern JavaScript features** – Use only ES5 syntax:
    * ❌ **No** `let` (use `var` instead).
    * ❌ **No** `for...of` loops (use traditional `for` loops with indexes).
    * ❌ **No** Arrow functions `() => {}` (use `function` instead).
    * ❌ **No** `import ir from 'ir'` import syntax use `const ir = require('ir');` instead.
    * ❌ **No** External npm module imports.
    * ❌ **No** `Object.entries()`, `Promise`, `async/await`, `setInterval`, `setTimeout` (for now).

If you want modern JS features as well as TypeScript support you can go [here](../typescript.md)

### Uploading Your Scripts to Bruce

When uploading scripts to Bruce, keep in mind:

* **Only JavaScript (`.js`) files can be uploaded.**
* If you have **TypeScript (`.ts`)** files, you must first [**compile it to JavaScript** (`.js`)](../typescript.md).

## Documentation

## Modules

| Module | Description |
| ------------------------------- | ----------------------------------------------------- |
| [globals](#globals) | Global variables and functions available in bruce js. |
| [audio](#audiomd) | Controls the audio. |
| [badusb](#badusbmd) | Simulates USB keyboard input. |
| [device](#devicemd) | Show device information. |
| [dialog](#dialogmd) | Displays dialog messages and user interactions. |
| [display](#displaymd) | Controls the TFT Display |
| [gpio](#gpiomd) | GPIO (General Purpose Input/Output) ports |
| [ir](#irmd) | Interacting with infrared (IR) signals. |
| [keyboard](#keyboardmd) | Access the keyboard input. |
| [notification](#notificationmd) | Controls the notification LED. |
| [serial](#serialmd) | Serial communication. |
| [storage](#storagemd) | File storage operations. |
| [subghz](#subghzmd) | Sub-GHz communication. |
| [wifi](#wifimd) | Wi-Fi connection and HTTP requests. |

## globals

Global variables and functions available in bruce js.

### Пример

```js
console.log(now()); // console.log prints to serial monitor
delay(1000); // Pause for 1000ms (1 second)
var myNumber = parse_int("2133"); // myNumber will be number 2133
var myString = to_string(24); // myString will be string "24"
var myHexStr = to_hex_string(1337); // myHexStr will be string "539" (because 1337 decimal is 0x539).
var str = "Hello World";
println(to_lower_case(str)); // prints: hello world
println(to_upper_case(str)); // prints: HELLO WORLD
println(random(1, 20)); // prints random value between 1 and 20
println(__dirname); // prints current dirname
```

<!-- index-start -->
## globals functions

* [Path](#path)
* [FileSystem](#filesystem)
* [BRUCE_VERSION](#bruce_version)
* [BRUCE_PRICOLOR](#bruce_pricolor)
* [BRUCE_SECCOLOR](#bruce_seccolor)
* [BRUCE_BGCOLOR](#bruce_bgcolor)
* [now()](#now)
* [delay()](#delay)
* [parse_int()](#parse_int)
* [to_string()](#to_string)
* [to_hex_string()](#to_hex_string)
* [to_lower_case()](#to_lower_case)
* [to_upper_case()](#to_upper_case)
* [random()](#random)
* [println()](#println)
* [require()](#require)
* [assert()](#assert)
<!-- index-end -->

## Path

Представляет путь к файлу вместе с местом его хранения.

### Пример

```js
const dialog = require("dialog");
dialog.pickFile({ fs: "user", path: "/" });
```

### Свойства

| Свойство | Тип | Описание |
| -------------------------- | --------------------------- | ------------------------------------------------ |
| <a id="fs"></a> `fs` | [`FileSystem`](#filesystem) | The storage medium where the file is located |
| <a id="path-1"></a> `path` | `string` | The file path within the selected storage medium |

---

## FileSystem

```ts
type FileSystem = "sd" | "littlefs" | null;
```

Представляет носитель, на котором находится файл.

* `'sd'` - File stored on SD card.
* `'littlefs'` - File stored on LittleFS.
* `null` - Automatically choose between SD card (if available) and LittleFS as a fallback.

---

## \_\_dirname

```ts
const __dirname: string;
```

Path to the directory containing the current script

---

## \_\_filename

```ts
const __filename: string;
```

Path to the current script file

---

## BRUCE_VERSION

```ts
const BRUCE_VERSION: string;
```

Version of the bruce firmware

---

## BRUCE_PRICOLOR

```ts
const BRUCE_PRICOLOR: number;
```

Primary color from the config

---

## BRUCE_SECCOLOR

```ts
const BRUCE_SECCOLOR: number;
```

Secondary color from the config

---

## BRUCE_BGCOLOR

```ts
const BRUCE_BGCOLOR: number;
```

Background color from the config

---

## now()

```ts
now(): number;
```

Returns the current time in milliseconds since the epoch

### Возвращаемое значение

`number`

The current timestamp in milliseconds

---

## delay()

```ts
delay(ms: number): void;
```

Pauses execution for the specified number of milliseconds

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------- |
| `ms` | `number` | The number of milliseconds to delay |

### Возвращаемое значение

`void`

---

## parse_int()

```ts
parse_int(text: string): number;
```

Преобразует строку в число

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | --------------------------------- |
| `text` | `string` | Строка, которую нужно преобразовать в число |

### Возвращаемое значение

`number`

---

## to_string()

```ts
to_string(value: any): string;
```

Converts a value to a string

### Параметры

| Параметр | Тип | Описание |
| --------- | ----- | -------------------------------- |
| `value` | `any` | The value to convert to a string |

### Возвращаемое значение

`string`

---

## to_hex_string()

```ts
to_hex_string(text: string): string;
```

Converts a hex string to a number

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------- |
| `text` | `string` | The hex string to convert to a number |

### Возвращаемое значение

`string`

---

## to_lower_case()

```ts
to_lower_case(text: string): string;
```

Преобразует строку в число

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | --------------------------------- |
| `text` | `string` | Строка, которую нужно преобразовать в число |

### Возвращаемое значение

`string`

---

## to_upper_case()

```ts
to_upper_case(text: string): string;
```

Преобразует строку в число

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | --------------------------------- |
| `text` | `string` | Строка, которую нужно преобразовать в число |

### Возвращаемое значение

`string`

---

## random()

### Сигнатура вызова

```ts
random(min: number, max: number): number;
```

Возвращает псевдослучайное число

#### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------- |
| `min` | `number` | Lower bound of the random value, inclusive (optional) |
| `max` | `number` | Верхняя граница случайного значения, не включая её |

#### Возвращаемое значение

`number`

### Сигнатура вызова

```ts
random(max: number): number;
```

Возвращает псевдослучайное число

#### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------------ |
| `max` | `number` | Верхняя граница случайного значения, не включая её |

#### Возвращаемое значение

`number`

---

## println()

```ts
println(...args: any[]): void;
```

Prints text to serial monitor and display. Alias to [display.println](#displayprintln)().

### Параметры

| Параметр | Тип | Описание |
| --------- | ------- | ------------- |
| ...`args` | `any`[] | Текст. |

### Возвращаемое значение

`void`

---

## require()

```ts
require(module: string): any;
```

Loads a module. List of modules: [modules](#modules).

### Пример

```js
const dialog = require("dialog");
dialog.message("Test.");
```

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------ |
| `module` | `string` | The name of the module to load |

### Возвращаемое значение

`any`

---

## assert()

```ts
assert(assertion: boolean, message?: string): boolean;
```

Throws an error if the assertion is false.

### Пример

```js
assert(2 + 2 === 5); // Throws an error
```

### Параметры

| Параметр | Тип | Описание |
| ----------- | --------- | --------------------------------------- |
| `assertion` | `boolean` | Any boolean expression |
| `message`? | `string` | The Error message if assertion is false |

### Возвращаемое значение

`boolean`


<a name="audiomd"></a>

# audio

Controls the audio.

### Пример

```js
const audio = require("audio");

audio.tone(988, 2000); // Beeps buzzer for 2 seconds
```

<!-- index-start -->
## audio functions

* [audio.playFile()](#audioplayfile)
* [audio.tone()](#audiotone)
<!-- index-end -->

## audio.playFile()

```ts
audio.playFile(filename: string): void;
```

Plays an audio file from storage.

### Параметры

| Параметр | Тип | Описание |
| ---------- | -------- | ------------------------------------------------ |
| `filename` | `string` | The path to the audio file (e.g., "/sound.wav"). |

### Возвращаемое значение

`void`

---

## audio.tone()

```ts
audio.tone(
  frequency: number,
  durationMs: number,
  nonBlocking?: boolean,
): void;
```

Plays a tone at the specified frequency for a given duration.

### Параметры

| Параметр | Тип | Описание |
| -------------- | --------- | ------------------------------------------------------------------------- |
| `frequency` | `number` | Frequency in Hz. |
| `durationMs` | `number` | Duration in milliseconds. |
| `nonBlocking`? | `boolean` | If true, the function will not play the tone if it would block execution. |

### Возвращаемое значение

`void`


<a name="badusbmd"></a>

# badusb

Simulates USB keyboard input.

### Пример

```js
const badusb = require("badusb");

badusb.setup();
badusb.press(0x04); // Presses the 'A' key
badusb.release(0x04); // Releases the 'A' key
badusb.println("Hello, world!"); // Types and presses Enter
```

<!-- index-start -->
## badusb functions

* [badusb.setup()](#badusbsetup)
* [badusb.press()](#badusbpress)
* [badusb.pressRaw()](#badusbpressraw)
* [badusb.hold()](#badusbhold)
* [badusb.release()](#badusbrelease)
* [badusb.releaseAll()](#badusbreleaseall)
* [badusb.print()](#badusbprint)
* [badusb.println()](#badusbprintln)
* [badusb.runFile()](#badusbrunfile)
<!-- index-end -->

## badusb.setup()

```ts
badusb.setup(): void;
```

Initializes the BadUSB module.

### Возвращаемое значение

`void`

---

## badusb.press()

```ts
badusb.press(keycode: number): void;
```

Simulates pressing a key using a keycode.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | -------------------------------- |
| `keycode` | `number` | HID keycode of the key to press. |

### Возвращаемое значение

`void`

---

## badusb.pressRaw()

```ts
badusb.pressRaw(hid_key: number): void;
```

Simulates pressing a key using a raw HID key value.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------ |
| `hid_key` | `number` | Raw HID key value. |

### Возвращаемое значение

`void`

---

## badusb.hold()

```ts
badusb.hold(keycode: number): void;
```

Simulates holding down a key.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------- |
| `keycode` | `number` | HID keycode of the key to hold. |

### Возвращаемое значение

`void`

---

## badusb.release()

```ts
badusb.release(keycode: number): void;
```

Releases a previously pressed key.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ---------------------------------- |
| `keycode` | `number` | HID keycode of the key to release. |

### Возвращаемое значение

`void`

---

## badusb.releaseAll()

```ts
badusb.releaseAll(): void;
```

Releases all currently held keys.

### Возвращаемое значение

`void`

---

## badusb.print()

```ts
badusb.print(message: string): void;
```

Types a string as keyboard input.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------- |
| `message` | `string` | Текст для ввода. |

### Возвращаемое значение

`void`

---

## badusb.println()

```ts
badusb.println(message: string): void;
```

Types a string followed by an "Enter" key press.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------- |
| `message` | `string` | Текст для ввода. |

### Возвращаемое значение

`void`

---

## badusb.runFile()

```ts
badusb.runFile(filename: string): void;
```

Executes a script file from storage.

### Параметры

| Параметр | Тип | Описание |
| ---------- | -------- | ---------------------------- |
| `filename` | `string` | The path to the script file. |

### Возвращаемое значение

`void`


<a name="devicemd"></a>

# device

Show device information.

### Пример

```js
const device = require("device");

console.log("Device Name:", device.getName());
console.log("Board:", device.getBoard());
console.log("Model:", device.getModel());
console.log("Battery Charge:", device.getBatteryCharge(), "%");

const memoryStats = device.getFreeHeapSize();
console.log("RAM Free:", memoryStats.ram_free);
console.log("PSRAM Free:", memoryStats.psram_free);
```

<!-- index-start -->
## device functions

* [device.getName()](#devicegetname)
* [device.getBoard()](#devicegetboard)
* [device.getModel()](#devicegetmodel)
* [device.getBatteryCharge()](#devicegetbatterycharge)
* [device.getFreeHeapSize()](#devicegetfreeheapsize)
<!-- index-end -->

## device.getName()

```ts
device.getName(): string;
```

Retrieves the device's name.

### Возвращаемое значение

`string`

The name of the device.

---

## device.getBoard()

```ts
device.getBoard(): string;
```

Retrieves the board type.

### Возвращаемое значение

`string`

The board identifier.

---

## device.getModel()

```ts
device.getModel(): string;
```

Retrieves the model name.

### Возвращаемое значение

`string`

The model of the device.

---

## device.getBatteryCharge()

```ts
device.getBatteryCharge(): number;
```

Retrieves the current battery charge level.

### Возвращаемое значение

`number`

The battery charge percentage (0-100).

---

## device.getFreeHeapSize()

```ts
device.getFreeHeapSize(): {
  ram_free: number;
  ram_min_free: number;
  ram_largest_free_block: number;
  ram_size: number;
  psram_free: number;
  psram_size: number;
};
```

Retrieves information about the device's memory usage.

### Возвращаемое значение

```ts
{
  ram_free: number;
  ram_min_free: number;
  ram_largest_free_block: number;
  ram_size: number;
  psram_free: number;
  psram_size: number;
}
```

An object containing RAM and PSRAM statistics:

* `ram_free`: Free RAM available (in bytes).
* `ram_min_free`: Minimum free RAM recorded (in bytes).
* `ram_largest_free_block`: Largest contiguous free RAM block (in bytes).
* `ram_size`: Total RAM size (in bytes).
* `psram_free`: Free PSRAM available (in bytes).
* `psram_size`: Total PSRAM size (in bytes).

| Имя | Тип |
| ------------------------ | -------- |
| `ram_free` | `number` |
| `ram_min_free` | `number` |
| `ram_largest_free_block` | `number` |
| `ram_size` | `number` |
| `psram_free` | `number` |
| `psram_size` | `number` |


<a name="dialogmd"></a>

# dialog

Displays dialog messages and user interactions.

### Пример

```js
const dialog = require("dialog");

dialog.success("Operation completed successfully.");
dialog.error("An error occurred!", true);

const options = ["Yes", "No", "Cancel"];
const selected = dialog.choice(options);

const filePath = dialog.pickFile("/documents", "txt");
dialog.viewFile(filePath);
```

<!-- index-start -->
## dialog functions

* [dialog.drawStatusBar()](#dialogdrawstatusbar)
* [dialog.message()](#dialogmessage)
* [dialog.info()](#dialoginfo)
* [dialog.success()](#dialogsuccess)
* [dialog.warning()](#dialogwarning)
* [dialog.error()](#dialogerror)
* [dialog.choice()](#dialogchoice)
* [dialog.pickFile()](#dialogpickfile)
* [dialog.prompt()](#dialogprompt)
* [dialog.viewFile()](#dialogviewfile)
* [dialog.viewText()](#dialogviewtext)
* [dialog.createTextViewer()](#dialogcreatetextviewer)
<!-- index-end -->

## dialog.drawStatusBar()

```ts
dialog.drawStatusBar(): void;
```

Draws Bruce's status bar

### Возвращаемое значение

`void`

---

## dialog.message()

```ts
dialog.message(
  message: string,
  buttons?: {
    left: string;
    center: string;
    right: string;
  },
): void | "left" | "center" | "right";
```

Displays a message dialog with up to three choices.

### Пример

```js
const dialog = require("dialog");
dialog.message("Hello!"); // Just displays the message
dialog.message("Press any key...", true); // Blocks until a key is pressed
const choice = dialog.message("Choose:", {
  left: "No",
  center: "Maybe",
  right: "Yes",
});
if (choice === "right") console.log("User chose Yes!");
```

### Параметры

| Параметр | Тип | Описание |
| ----------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `message` | `string` | The message to display. |
| `buttons`? | \{ `left`: `string`; `center`: `string`; `right`: `string`; \} | If `true`, waits for a key press before closing (default: `false`). If an object, displays up to three buttons with custom labels. |
| `buttons.left`? | `string` | - |
| `buttons.center`? | `string` | - |
| `buttons.right`? | `string` | - |

### Возвращаемое значение

`void` \| `"left"` \| `"center"` \| `"right"`

The button pressed (`"left"`, `"center"`, or `"right"`), or `void` if no buttons are used.

---

## dialog.info()

```ts
dialog.info(message: string, waitForKeyPress?: boolean): void;
```

Displays an info notification (Blue background).

### Пример

```js
const dialog = require("dialog");
dialog.info("Operation completed successfully.");
```

### Параметры

| Параметр | Тип | Описание |
| ------------------ | --------- | ------------------------------------------------------------------- |
| `message` | `string` | The info message to display. |
| `waitForKeyPress`? | `boolean` | Если `true`, перед закрытием ждёт нажатия клавиши (по умолчанию `false`). |

### Возвращаемое значение

`void`

---

## dialog.success()

```ts
dialog.success(message: string, waitForKeyPress?: boolean): void;
```

Displays an success notification (Green background).

### Пример

```js
const dialog = require("dialog");
dialog.success("Operation completed successfully.");
```

### Параметры

| Параметр | Тип | Описание |
| ------------------ | --------- | ------------------------------------------------------------------- |
| `message` | `string` | The success message to display. |
| `waitForKeyPress`? | `boolean` | Если `true`, перед закрытием ждёт нажатия клавиши (по умолчанию `false`). |

### Возвращаемое значение

`void`

---

## dialog.warning()

```ts
dialog.warning(message: string, waitForKeyPress?: boolean): void;
```

Displays an warning notification (Yellow background).

### Пример

```js
const dialog = require("dialog");
dialog.warning("Warning!");
```

### Параметры

| Параметр | Тип | Описание |
| ------------------ | --------- | ------------------------------------------------------------------- |
| `message` | `string` | The warning message to display. |
| `waitForKeyPress`? | `boolean` | Если `true`, перед закрытием ждёт нажатия клавиши (по умолчанию `false`). |

### Возвращаемое значение

`void`

---

## dialog.error()

```ts
dialog.error(message: string, waitForKeyPress?: boolean): void;
```

Displays an error notification (Red background).

### Пример

```js
const dialog = require("dialog");
dialog.error("An error occurred!", true);
```

### Параметры

| Параметр | Тип | Описание |
| ------------------ | --------- | ------------------------------------------------------------------- |
| `message` | `string` | The error message to display. |
| `waitForKeyPress`? | `boolean` | Если `true`, перед закрытием ждёт нажатия клавиши (по умолчанию `false`). |

### Возвращаемое значение

`void`

---

## dialog.choice()

```ts
dialog.choice(
  values: string[] | [string, string][] | {} | string[][],
): string;
```

Displays a choice dialog and returns the selected option.

### Пример

```js
const dialog = require("dialog");
const options = ["Yes", "No", "Cancel"];
const selected = dialog.choice(options);
console.log("Selected:", selected); // it should print "Yes", "No" or "Cancel"

const optionsNestedArray = [
  ["Go Back", "go_back"],
  ["Cancel", "cancel"],
  ["Quit", "quit"],
];
const selectedNestedArray = dialog.choice(optionsNestedArray);
console.log("selectedNestedArray:", selectedNestedArray); // it should print "go_back", "cancel" or "quit"

const optionsObject = { "Go Back": "go_back", Cancel: "cancel", Quit: "quit" };
const selectedObject = dialog.choice(optionsObject);
console.log("selectedObject:", selectedObject); // it should print "go_back", "cancel" or "quit"
```

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `values` | `string`[] \| \[`string`, `string`\][] \| \{\} \| `string`[][] | An array of options to choose from. Can also be nested array or object. |

### Возвращаемое значение

`string`

The selected option as a string.

---

## dialog.pickFile()

```ts
dialog.pickFile(path?: string, extension?: string): string;
```

Opens a file picker dialog and returns the selected file path.

### Пример

```js
const dialog = require("dialog");
const filePath = dialog.pickFile("/documents", "txt");
dialog.viewFile(filePath);
```

### Параметры

| Параметр | Тип | Описание |
| ------------ | -------- | -------------------------------------- |
| `path`? | `string` | The initial directory path (optional). |
| `extension`? | `string` | The file extension filter (optional). |

### Возвращаемое значение

`string`

The selected file path or `null` if no file is chosen.

---

## dialog.prompt()

```ts
dialog.prompt(title?: string, valueLength?: number, value?: string): string;
```

Открывает экранную клавиатуру для ввода.

### Параметры

| Параметр | Тип | Описание |
| -------------- | -------- | ---------------------------------- |
| `title`? | `string` | Title of the keyboard prompt. |
| `valueLength`? | `number` | Maximum length of the input value. |
| `value`? | `string` | Initial value to display. |

### Возвращаемое значение

`string`

Ввод пользователя.

---

## dialog.viewFile()

```ts
dialog.viewFile(path: string): void;
```

Opens and displays a file in a viewer.
Показывает окно, в котором пользователь может прокручивать содержимое и выходить.
Блокирует выполнение, пока пользователь не выйдет.

### Пример

```js
const dialog = require("dialog");
const filePath = dialog.pickFile("/documents", "txt");
dialog.viewFile(filePath);
```

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ---------------------- |
| `path` | `string` | The file path to view. |

### Возвращаемое значение

`void`

---

## dialog.viewText()

```ts
dialog.viewText(text: string, title?: string): void;
```

Opens and displays text in a viewer.
Показывает окно, в котором пользователь может прокручивать содержимое и выходить.
Блокирует выполнение, пока пользователь не выйдет.

### Пример

```js
const dialog = require("dialog");
dialog.viewText("text to display");
```

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ---------------------------------------- |
| `text` | `string` | Текст для просмотра. |
| `title`? | `string` | The optional title of the viewer window. |

### Возвращаемое значение

`void`

---

## dialog.createTextViewer()

```ts
dialog.createTextViewer(
  text: string,
  options?: {
    fontSize: number;
    startX: number;
    startY: number;
    width: number;
    height: number;
    indentWrappedLines: boolean;
  },
): TextViewer;
```

Creates a `TextViewer` instance, allowing manual control.
Unlike `viewText`, this does **not** block execution.
You must handle scrolling and closing yourself.
Thanks to this you can implement: scrolling to section,
follow links in text, and much more.
You can find example of the implementation here:
https://github.com/Tawank/bruce-js-tooling/tree/master/examples/browser-bruce

### Пример

```js
const dialog = require("dialog");
const textViewer = dialog.createTextViewer("long text");
while (true) {
  if (keyboard.getPrevPress()) {
    textViewer.scrollUp();
  }
  if (keyboard.getNextPress()) {
    textViewer.scrollDown();
  }
  textViewer.draw();
  delay(100);
}
```

### Параметры

| Параметр | Тип | Описание |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `text` | `string` | Текст для просмотра. |
| `options`? | \{ `fontSize`: `number`; `startX`: `number`; `startY`: `number`; `width`: `number`; `height`: `number`; `indentWrappedLines`: `boolean`; \} | The text viewer options. |
| `options.fontSize`? | `number` | - |
| `options.startX`? | `number` | - |
| `options.startY`? | `number` | - |
| `options.width`? | `number` | - |
| `options.height`? | `number` | - |
| `options.indentWrappedLines`? | `boolean` | - |

### Возвращаемое значение

`TextViewer`

A `TextViewer` instance with manual controls.


<a name="displaymd"></a>

# display

Controls the TFT Display

### Пример

```js
const display = require("display");

const black = display.color(0, 0, 0);
const white = display.color(255, 255, 255);

display.fill(black);
display.drawFillRect(20, 20, 50, 50, white);

delay(2000);
```


<!-- index-start -->
## display functions

* [display.color()](#displaycolor)
* [display.fill()](#displayfill)
* [display.setCursor()](#displaysetcursor)
* [display.print()](#displayprint)
* [display.println()](#displayprintln)
* [display.setTextColor()](#displaysettextcolor)
* [display.setTextAlign()](#displaysettextalign)
* [display.setTextSize()](#displaysettextsize)
* [display.drawText()](#displaydrawtext)
* [display.drawString()](#displaydrawstring)
* [display.drawPixel()](#displaydrawpixel)
* [display.drawLine()](#displaydrawline)
* [display.drawRect()](#displaydrawrect)
* [display.drawFillRect()](#displaydrawfillrect)
* [display.drawFillRectGradient()](#displaydrawfillrectgradient)
* [display.drawRoundRect()](#displaydrawroundrect)
* [display.drawFillRoundRect()](#displaydrawfillroundrect)
* [display.drawCircle()](#displaydrawcircle)
* [display.drawFillCircle()](#displaydrawfillcircle)
* [display.drawXBitmap()](#displaydrawxbitmap)
* [display.drawBitmap()](#displaydrawbitmap)
* [display.drawJpg()](#displaydrawjpg)
* [display.drawGif()](#displaydrawgif)
* [display.gifOpen()](#displaygifopen)
* [display.width()](#displaywidth)
* [display.height()](#displayheight)
<!-- index-end -->

## display.color()

```ts
display.color(r: number, g: number, b: number): number;
```

Converts RGB values to a display-compatible color format.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------- |
| `r` | `number` | Red (0-255) |
| `g` | `number` | Green (0-255) |
| `b` | `number` | Blue (0-255) |

### Возвращаемое значение

`number`

A numeric representation of the color.

---

## display.fill()

```ts
display.fill(color: number): void;
```

Заливает весь экран указанным цветом.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------------- |
| `color` | `number` | Color value (use `display.color(r, g, b)` to generate one). |

### Возвращаемое значение

`void`

---

## display.setCursor()

```ts
display.setCursor(x: number, y: number): void;
```

Sets the cursor position for text rendering.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |

### Возвращаемое значение

`void`

---

## display.print()

```ts
display.print(...args: any[]): void;
```

Prints text at the current cursor position.
Текст также выводится в монитор порта на устройствах без экрана.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------- | ------------- |
| ...`args` | `any`[] | Текст. |

### Возвращаемое значение

`void`

---

## display.println()

```ts
display.println(...args: any[]): void;
```

Prints text followed by a newline at the current cursor position.
Текст также выводится в монитор порта на устройствах без экрана.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------- | ------------- |
| ...`args` | `any`[] | Текст. |

### Возвращаемое значение

`void`

---

## display.setTextColor()

```ts
display.setTextColor(color: number): void;
```

Sets the text color.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ---------------------------------------------------------- |
| `color` | `number` | Text color (use `display.color(r, g, b)` to generate one). |

### Возвращаемое значение

`void`

---

## display.setTextAlign()

```ts
display.setTextAlign(
  align: number | "left" | "center" | "right",
  baseline?: number | "top" | "middle" | "bottom" | "alphabetic",
): void;
```

Sets the text alignment and baseline for rendering text.

### Пример

```js
display.setTextAlign(1, 2); // Center align, bottom baseline
display.drawText(50, 50, "Hello!");
```

### Параметры

| Параметр | Тип | Описание |
| ----------- | ----------------------------------------------------------------- | --------------------------------- |
| `align` | `number` \| `"left"` \| `"center"` \| `"right"` | Horizontal alignment of the text. |
| `baseline`? | `number` \| `"top"` \| `"middle"` \| `"bottom"` \| `"alphabetic"` | Vertical alignment of the text. |

### Возвращаемое значение

`void`

---

## display.setTextSize()

```ts
display.setTextSize(size: number): void;
```

Sets the text size.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------- |
| `size` | `number` | Text size. |

### Возвращаемое значение

`void`

---

## display.drawText()

```ts
display.drawText(text: string | number | boolean, x: number, y: number): void;
```

Draws text at the specified position.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------------------------------- | -------------------- |
| `text` | `string` \| `number` \| `boolean` | The text to display. |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |

### Возвращаемое значение

`void`

---

## display.drawString()

```ts
display.drawString(
  text: string | number | boolean,
  x: number,
  y: number,
): void;
```

Draws a string at the specified position (alias for `drawText`).

### Параметры

| Параметр | Тип |
| --------- | --------------------------------- |
| `text` | `string` \| `number` \| `boolean` |
| `x` | `number` |
| `y` | `number` |

### Возвращаемое значение

`void`

---

## display.drawPixel()

```ts
display.drawPixel(x: number, y: number, color: number): void;
```

Draws a single pixel on the display.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `color` | `number` | Pixel color (use `display.color(r, g, b)` to generate one). |

### Возвращаемое значение

`void`

---

## display.drawLine()

```ts
display.drawLine(
  x: number,
  y: number,
  x2: number,
  y2: number,
  color: number,
): void;
```

Рисует линию между двумя точками.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ---------------------------------------------------------- |
| `x` | `number` | Start X-coordinate. |
| `y` | `number` | Start Y-coordinate. |
| `x2` | `number` | End X-coordinate. |
| `y2` | `number` | End Y-coordinate. |
| `color` | `number` | Line color (use `display.color(r, g, b)` to generate one). |

### Возвращаемое значение

`void`

---

## display.drawRect()

```ts
display.drawRect(
  x: number,
  y: number,
  width: number,
  height: number,
  color: number,
): void;
```

Рисует контур прямоугольника.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `width` | `number` | Ширина прямоугольника. |
| `height` | `number` | Высота прямоугольника. |
| `color` | `number` | Цвет контура (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawFillRect()

```ts
display.drawFillRect(
  x: number,
  y: number,
  width: number,
  height: number,
  color: number,
): void;
```

Рисует залитый прямоугольник.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `width` | `number` | Ширина прямоугольника. |
| `height` | `number` | Высота прямоугольника. |
| `color` | `number` | Цвет (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawFillRectGradient()

```ts
display.drawFillRectGradient(
  x: number,
  y: number,
  width: number,
  height: number,
  color1: number,
  color2: number,
  direction: "horizontal" | "vertical",
): void;
```

Draws a filled gradient rectangle.

### Параметры

| Параметр | Тип | Описание |
| ----------- | ------------------------------ | ------------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `width` | `number` | Ширина прямоугольника. |
| `height` | `number` | Высота прямоугольника. |
| `color1` | `number` | Color 1 (use `display.color(r, g, b)` to generate one). |
| `color2` | `number` | Color 2 (use `display.color(r, g, b)` to generate one). |
| `direction` | `"horizontal"` \| `"vertical"` | `'horizontal'` or `'vertical'`. |

### Возвращаемое значение

`void`

---

## display.drawRoundRect()

```ts
display.drawRoundRect(
  x: number,
  y: number,
  width: number,
  height: number,
  radius: number,
  color: number,
): void;
```

Draws a round rectangle.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `width` | `number` | Ширина прямоугольника. |
| `height` | `number` | Высота прямоугольника. |
| `radius` | `number` | Радиус скругления прямоугольника. |
| `color` | `number` | Цвет контура (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawFillRoundRect()

```ts
display.drawFillRoundRect(
  x: number,
  y: number,
  width: number,
  height: number,
  radius: number,
  color: number,
): void;
```

Draws a filled round rectangle.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `width` | `number` | Ширина прямоугольника. |
| `height` | `number` | Высота прямоугольника. |
| `radius` | `number` | Радиус скругления прямоугольника. |
| `color` | `number` | Цвет (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawCircle()

```ts
display.drawCircle(x: number, y: number, r: number, color: number): void;
```

Draws a circle.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `r` | `number` | Радиус окружности. |
| `color` | `number` | Цвет контура (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawFillCircle()

```ts
display.drawFillCircle(x: number, y: number, r: number, color: number): void;
```

Рисует залитую окружность.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------------------- |
| `x` | `number` | Координата X. |
| `y` | `number` | Координата Y. |
| `r` | `number` | Радиус окружности. |
| `color` | `number` | Цвет (можно получить через `display.color(r, g, b)`). |

### Возвращаемое значение

`void`

---

## display.drawXBitmap()

```ts
display.drawXBitmap(
  x: number,
  y: number,
  bitmap: ArrayBuffer,
  width: number,
  height: number,
  fgColor: number,
  bgColor?: number,
): void;
```

Draws a monochrome bitmap (XBM Bitmap) at the specified position on the screen.
You can convert images to this format using this online converter:
https://www.online-utility.org/image/convert/to/XBM

### Параметры

| Параметр | Тип | Описание |
| ---------- | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `x` | `number` | Координата X для битмапа. |
| `y` | `number` | Координата Y для битмапа. |
| `bitmap` | `ArrayBuffer` | The bitmap data stored in an ArrayBuffer (1-bit per pixel). |
| `width` | `number` | Ширина битмапа в пикселях. |
| `height` | `number` | Высота битмапа в пикселях. |
| `fgColor` | `number` | The foreground color (used for `1` bits in the bitmap). |
| `bgColor`? | `number` | (Optional) The background color (used for `0` bits in the bitmap). If not provided then the background is transparent. |

### Возвращаемое значение

`void`

---

## display.drawBitmap()

```ts
display.drawBitmap(
  x: number,
  y: number,
  bitmap: ArrayBuffer,
  width: number,
  height: number,
  bpp: 1 | 4 | 8 | 16,
  palette?: ArrayBuffer,
): void;
```

Draws a bitmap at the specified position on the screen.

### Параметры

| Параметр | Тип | Описание |
| ---------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x` | `number` | Координата X для битмапа. |
| `y` | `number` | Координата Y для битмапа. |
| `bitmap` | `ArrayBuffer` | The bitmap data stored in an `ArrayBuffer`. The format depends on `bpp`: - `16 bpp`: Each pixel is a 16-bit color value (RGB565). - `8 bpp`: Each pixel is an 8-bit color value (RGB332). - `4 bpp`: Each pixel is a 4-bit index into `palette` (2 pixels per byte). - `1 bpp`: Each pixel is a 1-bit index into `palette` (8 pixels per byte). |
| `width` | `number` | Ширина битмапа в пикселях. |
| `height` | `number` | Высота битмапа в пикселях. |
| `bpp` | `1` \| `4` \| `8` \| `16` | Bits per pixel (16, 8, 4, or 1). |
| `palette`? | `ArrayBuffer` | A color palette used **only** when `bpp` is 4 or 1. Each entry is a 16-bit color (RGB565). |

### Возвращаемое значение

`void`

---

## display.drawJpg()

```ts
display.drawJpg(
  path: string | Path,
  x?: number,
  y?: number,
  center?: boolean,
): void;
```

Draws a JPG image on the display.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the JPG file. Supports: - A string path (e.g., "/images/photo.jpg"). - A `Path` object specifying storage \{ fs: "sd", path: "/images/photo.jpg" \}. |
| `x`? | `number` | Координата X. |
| `y`? | `number` | Координата Y. |
| `center`? | `boolean` | - |

### Возвращаемое значение

`void`

---

## display.drawGif()

```ts
display.drawGif(
  path: string | Path,
  x?: number,
  y?: number,
  center?: boolean,
  playDurationMs?: number,
): void;
```

Draws a GIF image on the display.

### Параметры

| Параметр | Тип | Описание |
| ----------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the GIF file. Supports: - A string path (e.g., "/images/anim.gif"). - A `Path` object specifying storage \{ fs: "sd", path: "/images/anim.gif" \}. |
| `x`? | `number` | Координата X. |
| `y`? | `number` | Координата Y. |
| `center`? | `boolean` | Whether to center the image. |
| `playDurationMs`? | `number` | Duration to play the GIF. |

### Возвращаемое значение

`void`

---

## display.gifOpen()

```ts
display.gifOpen(path: string | Path): Gif;
```

Opens a GIF for manual frame playback.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the GIF file. Supports: - A string path (e.g., "/images/anim.gif"). - A `Path` object specifying storage \{ fs: "sd", path: "/images/anim.gif" \}. |

### Возвращаемое значение

`Gif`

A `Gif` object for controlling playback.

---

## display.width()

```ts
display.width(): number;
```

Gets the display width.

### Возвращаемое значение

`number`

Display width in pixels.

---

## display.height()

```ts
display.height(): number;
```

Gets the display height.

### Возвращаемое значение

`number`

Display height in pixels.


<a name="gpiomd"></a>

# gpio

GPIO (General Purpose Input/Output) ports

### Пример

```js
const gpio = require("gpio");

const led = 26;
gpio.init(led, OUTPUT);

gpio.write(led, HIGH);
delay(1000);
gpio.write(led, LOW);
delay(1000);
```

<!-- index-start -->
## gpio functions

* [gpio.pinMode()](#gpiopinmode)
* [gpio.digitalWrite()](#gpiodigitalwrite)
* [gpio.digitalRead()](#gpiodigitalread)
* [gpio.analogWrite()](#gpioanalogwrite)
* [gpio.analogRead()](#gpioanalogread)
* [gpio.touchRead()](#gpiotouchread)
* [gpio.dacWrite()](#gpiodacwrite)
* [gpio.ledcSetup()](#gpioledcsetup)
* [gpio.ledcAttachPin()](#gpioledcattachpin)
* [gpio.ledcWrite()](#gpioledcwrite)
<!-- index-end -->

## gpio.pinMode()

```ts
gpio.pinMode(pin: string | number, mode: Mode): void;
```

Configures the specified pin mode.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ---------------------------------------------- |
| `pin` | `string` \| `number` | GPIO pin number or name (e.g., `26` or "G26"). |
| `mode` | `Mode` | Pin mode (`INPUT`, `OUTPUT`, `PULLUP`, etc.). |

### Возвращаемое значение

`void`

---

## gpio.digitalWrite()

```ts
gpio.digitalWrite(pin: string | number, value: boolean | PinValue): void;
```

Записывает цифровое значение на вывод.

### Параметры

| Параметр | Тип | Описание |
| --------- | ----------------------- | ------------------------------- |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |
| `value` | `boolean` \| `PinValue` | `HIGH`/`LOW` or `true`/`false`. |

### Возвращаемое значение

`void`

---

## gpio.digitalRead()

```ts
gpio.digitalRead(pin: string | number): number;
```

Reads the digital state of a pin.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ------------------------ |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |

### Возвращаемое значение

`number`

`1` for HIGH, `0` for LOW.

---

## gpio.analogWrite()

```ts
gpio.analogWrite(pin: string | number, value: number): void;
```

Записывает аналоговое значение (ШИМ) на вывод.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ------------------------ |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |
| `value` | `number` | PWM duty cycle (0-255). |

### Возвращаемое значение

`void`

---

## gpio.analogRead()

```ts
gpio.analogRead(pin: string | number): number;
```

Reads the analog value from a pin.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ------------------------ |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |

### Возвращаемое значение

`number`

Analog value (0-4095 for ADC1, varies for ADC2).

---

## gpio.touchRead()

```ts
gpio.touchRead(pin: string | number): number;
```

Reads the capacitive touch sensor value from a pin.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ------------------------ |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |

### Возвращаемое значение

`number`

Touch sensor value.

---

## gpio.dacWrite()

```ts
gpio.dacWrite(pin: string | number, value: number): void;
```

Writes a DAC (Digital-to-Analog) value to a pin.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------------------- | ------------------------ |
| `pin` | `string` \| `number` | Номер или имя вывода GPIO. |
| `value` | `number` | DAC value (0-255). |

### Возвращаемое значение

`void`

---

## gpio.ledcSetup()

```ts
gpio.ledcSetup(
  channel: number,
  freq: number,
  resolution_bits: number,
): number;
```

Configures an LEDC (PWM) channel with a specific frequency and resolution.

### Параметры

| Параметр | Тип | Описание |
| ----------------- | -------- | -------------------------------------------------- |
| `channel` | `number` | Номер канала LEDC (0–15). |
| `freq` | `number` | PWM frequency in Hz. |
| `resolution_bits` | `number` | Resolution (1–16 bits, defining duty cycle range). |

### Возвращаемое значение

`number`

The actual frequency set.

---

## gpio.ledcAttachPin()

```ts
gpio.ledcAttachPin(pin: number, channel: number): number;
```

Attaches a GPIO pin to an LEDC (PWM) channel.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | --------------------------- |
| `pin` | `number` | GPIO pin number. |
| `channel` | `number` | Номер канала LEDC (0–15). |

### Возвращаемое значение

`number`

`0` при успехе, ненулевое значение при ошибке.

---

## gpio.ledcWrite()

```ts
gpio.ledcWrite(channel: number, duty: number): number;
```

Sets the PWM duty cycle for a specific LEDC (PWM) channel.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ------------------------------------------ |
| `channel` | `number` | Номер канала LEDC (0–15). |
| `duty` | `number` | Duty cycle (0 to `2^resolution_bits - 1`). |

### Возвращаемое значение

`number`

`0` при успехе, ненулевое значение при ошибке.


<a name="irmd"></a>

# ir

Interacting with infrared (IR) signals.

### Пример

```js
const ir = require("ir");

const signal = ir.read(5); // Waits up to 5 seconds for an IR signal
console.log("Received IR signal:", signal);

const rawSignal = ir.readRaw(5);
console.log("Received raw IR signal:", rawSignal);

const success = ir.transmitFile("/signals/power_on.ir");
console.log("Transmission successful:", success);
```

<!-- index-start -->
## ir functions

* [ir.read()](#irread)
* [ir.readRaw()](#irreadraw)
* [ir.transmitFile()](#irtransmitfile)
<!-- index-end -->

## ir.read()

```ts
ir.read(timeoutSeconds: number): string;
```

Reads an infrared signal within a given timeout.

### Параметры

| Параметр | Тип | Описание |
| ---------------- | -------- | ---------------------------- |
| `timeoutSeconds` | `number` | Таймаут в секундах. |

### Возвращаемое значение

`string`

The received IR signal as a string.

---

## ir.readRaw()

```ts
ir.readRaw(timeoutSeconds: number): string;
```

Reads an infrared signal in raw format within a given timeout.

### Параметры

| Параметр | Тип | Описание |
| ---------------- | -------- | ---------------------------- |
| `timeoutSeconds` | `number` | Таймаут в секундах. |

### Возвращаемое значение

`string`

The raw received IR signal as a string.

---

## ir.transmitFile()

```ts
ir.transmitFile(path: string): boolean;
```

Transmits an infrared signal stored in a file.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | --------------------------- |
| `path` | `string` | Path to the IR signal file. |

### Возвращаемое значение

`boolean`

`true`, если передача прошла успешно, иначе `false`.


<a name="keyboardmd"></a>

# keyboard

Access the keyboard input.

### Пример

```js
const keyboard = require("keyboard");

while (true) {
  if (keyboard.getAnyPress()) {
    break; // Exits the loop when a button is pressed.
  }
}
```

<!-- index-start -->
## keyboard functions

* [keyboard.getKeysPressed()](#keyboardgetkeyspressed)
* [keyboard.getPrevPress()](#keyboardgetprevpress)
* [keyboard.getSelPress()](#keyboardgetselpress)
* [keyboard.getNextPress()](#keyboardgetnextpress)
* [keyboard.getEscPress()](#keyboardgetescpress)
* [keyboard.getAnyPress()](#keyboardgetanypress)
* [keyboard.keyboard()](#keyboardkeyboard)
<!-- index-end -->

## keyboard.getKeysPressed()

```ts
keyboard.getKeysPressed(): string[];
```

Gets a list of currently pressed keys.

### Возвращаемое значение

`string`[]

An array of key names.

---

## keyboard.getPrevPress()

```ts
keyboard.getPrevPress(hold?: boolean): boolean;
```

Checks if the "previous" button was pressed.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hold`? | `boolean` | If `true`, returns `true` as long as any button is held down. If `false` or omitted, returns `true` only on press and repeats every X ms. Default: `false`. |

### Возвращаемое значение

`boolean`

`true`, если кнопка была нажата, иначе `false`.

---

## keyboard.getSelPress()

```ts
keyboard.getSelPress(hold?: boolean): boolean;
```

Checks if the "select" button was pressed.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hold`? | `boolean` | If `true`, returns `true` as long as any button is held down. If `false` or omitted, returns `true` only on press and repeats every X ms. Default: `false`. |

### Возвращаемое значение

`boolean`

`true`, если кнопка была нажата, иначе `false`.

---

## keyboard.getNextPress()

```ts
keyboard.getNextPress(hold?: boolean): boolean;
```

Checks if the "next" button was pressed.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hold`? | `boolean` | If `true`, returns `true` as long as any button is held down. If `false` or omitted, returns `true` only on press and repeats every X ms. Default: `false`. |

### Возвращаемое значение

`boolean`

`true`, если кнопка была нажата, иначе `false`.

---

## keyboard.getEscPress()

```ts
keyboard.getEscPress(hold?: boolean): boolean;
```

Checks if the "esc" button was pressed.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hold`? | `boolean` | If `true`, returns `true` as long as any button is held down. If `false` or omitted, returns `true` only on press and repeats every X ms. Default: `false`. |

### Возвращаемое значение

`boolean`

`true`, если кнопка была нажата, иначе `false`.

---

## keyboard.getAnyPress()

```ts
keyboard.getAnyPress(hold?: boolean): boolean;
```

Проверяет, была ли нажата какая-либо кнопка.

### Параметры

| Параметр | Тип | Описание |
| --------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hold`? | `boolean` | If `true`, returns `true` as long as any button is held down. If `false` or omitted, returns `true` only on press and repeats every X ms. Default: `false`. |

### Возвращаемое значение

`boolean`

`true` if any button was pressed, otherwise `false`.

---

## keyboard.keyboard()

```ts
keyboard.keyboard(title: string, valueLength: number, value: string): string;
```

Открывает экранную клавиатуру для ввода.

### Параметры

| Параметр | Тип | Описание |
| ------------- | -------- | ---------------------------------- |
| `title` | `string` | Title of the keyboard prompt. |
| `valueLength` | `number` | Maximum length of the input value. |
| `value` | `string` | Initial value to display. |

### Возвращаемое значение

`string`

Ввод пользователя.


<a name="notificationmd"></a>

# notification

Controls the notification LED.

### Пример

```js
const notification = require("notification");

notification.blink(200); // Blinks the LED for 200ms
delay(1000);
notification.blink("short"); // Blinks using a predefined short duration
```

<!-- index-start -->
## notification functions

* [notification.blink()](#notificationblink)
<!-- index-end -->

## notification.blink()

```ts
notification.blink(durationMs: number | "short" | "long"): void;
```

Blinks the notification LED for a specified duration.

This function turns the LED on, waits for the given duration, and then turns it off.
Equivalent to:

```js
digitalWrite(19, HIGH);
delay(ms);
digitalWrite(19, LOW);
```

### Параметры

| Параметр | Тип | Описание |
| ------------ | --------------------------------- | ----------------------------------------------------------- |
| `durationMs` | `number` \| `"short"` \| `"long"` | Duration in milliseconds for how long the LED should blink. |

### Возвращаемое значение

`void`


<a name="serialmd"></a>

# serial

Serial communication.

### Пример

```js
const serial = require("serial");

serial.println("Hello, Serial Port!");
const input = serial.readln();
console.log("Received:", input);
```

<!-- index-start -->
## serial functions

* [serial.print()](#serialprint)
* [serial.println()](#serialprintln)
* [serial.readln()](#serialreadln)
* [serial.cmd()](#serialcmd)
<!-- index-end -->

## serial.print()

```ts
serial.print(...args: any[]): void;
```

Sends a message over the serial connection without a newline.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------- | -------------------- |
| ...`args` | `any`[] | Значения для вывода. |

### Возвращаемое значение

`void`

---

## serial.println()

```ts
serial.println(...args: any[]): void;
```

Sends a message over the serial connection with a newline at the end.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------- | -------------------- |
| ...`args` | `any`[] | Значения для вывода. |

### Возвращаемое значение

`void`

---

## serial.readln()

```ts
serial.readln(timeoutInMiliseconds?: number): string;
```

Reads a line of input from the serial connection.

### Параметры

| Параметр | Тип | Описание |
| ----------------------- | -------- | ------------------------------------------------------------------ |
| `timeoutInMiliseconds`? | `number` | The time (in miliseconds) to wait for a connection before failing. |

### Возвращаемое значение

`string`

The received string.

---

## serial.cmd()

```ts
serial.cmd(command: string): boolean;
```

Executes a serial command list: controlling-device/serial.md.

### Параметры

| Параметр | Тип |
| --------- | -------- |
| `command` | `string` |

### Возвращаемое значение

`boolean`

`true` if the command was successful, otherwise `false`.


<a name="storagemd"></a>

# storage

File storage operations.

This module provides functions for reading, writing, listing, renaming, and deleting files on different storage types.

### Пример

```js
const storage = require("storage");

// Write data to a file
const success = storage.write("/data/log.txt", "Hello, world!");
if (success) {
  console.log("File written successfully!");
}

// Read data from a file
const content = storage.read("/data/log.txt");
console.log("File content:", content);

// Rename a file
const renamed = storage.rename("/data/log.txt", "/data/log_old.txt");
console.log("Rename successful:", renamed);

// Delete a file
const deleted = storage.delete("/data/log_old.txt");
console.log("Delete successful:", deleted);

// List directory contents
const files = storage.readdir("/data", { withFileTypes: true });
console.log("Files:\n", JSON.stringify(files, null, 2));

// Create a new directory
storage.mkdir("/data/newdir");

// Remove a directory
storage.rmdir("/data/newdir");
```

<!-- index-start -->
## storage functions

* [storage.Dirent](#storagedirent)
* [storage.read()](#storageread)
* [storage.write()](#storagewrite)
* [storage.readdir()](#storagereaddir)
* [storage.rename()](#storagerename)
* [storage.remove()](#storageremove)
* [storage.mkdir()](#storagemkdir)
* [storage.rmdir()](#storagermdir)
<!-- index-end -->

## storage.Dirent

Directory entry representing a file or directory.

### Свойства

| Property | Type |
| -------------------------------------- | --------- |
| <a id="name"></a> `name` | `string` |
| <a id="size"></a> `size` | `number` |
| <a id="isdirectory"></a> `isDirectory` | `boolean` |

---

## storage.read()

### Сигнатура вызова

```ts
storage.read(path: string | Path, binary?: false): string;
```

Читает содержимое файла.

#### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the file. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |
| `binary`? | `false` | If `true`, returns the file content as a `Uint8Array` (default: `false`). |

#### Возвращаемое значение

`string`

Содержимое файла в виде:

* A `string` if `binary` is `false` or omitted.
* A `Uint8Array` if `binary` is `true`.

### Сигнатура вызова

```ts
storage.read(path: string | Path, binary: true): Uint8Array;
```

Читает содержимое файла.

#### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the file. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |
| `binary` | `true` | If `true`, returns the file content as a `Uint8Array` (default: `false`). |

#### Возвращаемое значение

`Uint8Array`

Содержимое файла в виде:

* A `string` if `binary` is `false` or omitted.
* A `Uint8Array` if `binary` is `true`.

---

## storage.write()

```ts
storage.write(
  path: string | Path,
  data: string | Uint8Array,
  mode?: "write" | "append",
  position?: string | number,
): boolean;
```

Writes data to a file, optionally inserting at a specific position.

### Параметры

| Параметр | Тип | Описание |
| ----------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `path` | `string` \| [`Path`](#path) | The file path. Supports: - A string like `"/file.txt"`. - A `Path` object like `{ fs: "sd", path: "/file.txt" }`. |
| `data` | `string` \| `Uint8Array` | The content to write. Can be a `string` or `Uint8Array`. |
| `mode`? | `"write"` \| `"append"` | How to write: - `"write"` (default): Replace the file content. - `"append"`: Add to the end of the file. |
| `position`? | `string` \| `number` | Where to insert the data: - A `number`: Insert at this byte position. - A `string`: Insert **before** the first time this text appears. - `"end"`: Add to the end (default for `"append"` mode). |

### Возвращаемое значение

`boolean`

`true` if writing was successful, otherwise `false`.

---

## storage.readdir()

### Сигнатура вызова

```ts
storage.readdir(
  path: string | Path,
  options?: {
    withFileTypes: false;
  },
): string[];
```

Выводит список содержимого каталога.

#### Параметры

| Параметр | Тип | Описание |
| ------------------------ | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The directory path. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |
| `options`? | \{ `withFileTypes`: `false`; \} | - |
| `options.withFileTypes`? | `false` | - |

#### Возвращаемое значение

`string`[]

An array of files and directories names in the directory.

### Сигнатура вызова

```ts
storage.readdir(
  path: string | Path,
  options: {
    withFileTypes: true;
  },
): Dirent[];
```

Выводит список содержимого каталога.

#### Параметры

| Параметр | Тип | Описание |
| ----------------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The directory path. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |
| `options` | \{ `withFileTypes`: `true`; \} | If `{ withFileTypes: true }`, returns an array of `Dirent` objects with file type info. |
| `options.withFileTypes` | `true` | - |

#### Возвращаемое значение

[`Dirent`](#storagedirent)[]

An array of filenames or `Dirent` objects if `withFileTypes` is `true`.

---

## storage.rename()

```ts
storage.rename(oldPath: string | Path, newPath: string): boolean;
```

Renames a file or directory.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `oldPath` | `string` \| [`Path`](#path) | The current path of the file or directory. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |
| `newPath` | `string` | The new path. |

### Возвращаемое значение

`boolean`

`true` if the rename operation was successful, otherwise `false`.

---

## storage.remove()

```ts
storage.remove(path: string | Path): boolean;
```

Deletes a file or directory.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path` | `string` \| [`Path`](#path) | The path of the file or directory to delete. Supports: - A string path (e.g., `"/file.txt"`). - A `Path` object specifying storage `{ fs: "sd", path: "/file.txt" }`. |

### Возвращаемое значение

`boolean`

`true` if the delete operation was successful, otherwise `false`.

---

## storage.mkdir()

```ts
storage.mkdir(path: string | Path): boolean;
```

Creates a directory, including parent directories if necessary.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | -------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the directory. |

### Возвращаемое значение

`boolean`

`true` if the directory was successfully created, otherwise `false`.

---

## storage.rmdir()

```ts
storage.rmdir(path: string | Path): boolean;
```

Удаляет пустой каталог.

### Параметры

| Параметр | Тип | Описание |
| --------- | ------------------------------------- | -------------------------- |
| `path` | `string` \| [`Path`](#path) | The path to the directory. |

### Возвращаемое значение

`boolean`

`true` if the directory was successfully removed, otherwise `false`.


<a name="subghzmd"></a>

# subghz

Sub-GHz communication.

This module allows interaction with Sub-GHz frequencies for reading and transmitting data.

### Пример

```js
const subghz = require("subghz");

// Set frequency to 433 MHz
subghz.setFrequency(433);

// Read incoming signal for 5 seconds
const receivedData = subghz.read(5);
console.log("Received Data:", receivedData);

// Transmit a stored signal file
const success = subghz.transmitFile("/plug1_on.sub");
if (success) {
  console.log("Transmission successful!");
}
```

<!-- index-start -->
## subghz functions

* [subghz.setFrequency()](#subghzsetfrequency)
* [subghz.read()](#subghzread)
* [subghz.readRaw()](#subghzreadraw)
* [subghz.transmitFile()](#subghztransmitfile)
<!-- index-end -->

## subghz.setFrequency()

```ts
subghz.setFrequency(freq: number): void;
```

Sets the frequency for Sub-GHz communication.

### Параметры

| Параметр | Тип | Описание |
| --------- | -------- | ----------------------------------------- |
| `freq` | `number` | Frequency in MHz (e.g., 433 for 433 MHz). |

### Возвращаемое значение

`void`

---

## subghz.read()

```ts
subghz.read(timeoutSeconds: number): string;
```

Reads an incoming signal.

### Параметры

| Параметр | Тип | Описание |
| ---------------- | -------- | --------------------------------------------- |
| `timeoutSeconds` | `number` | Максимальное время ожидания сигнала в секундах. |

### Возвращаемое значение

`string`

The received signal as a string.

---

## subghz.readRaw()

```ts
subghz.readRaw(timeoutSeconds: number): string;
```

Reads raw incoming signal data.

### Параметры

| Параметр | Тип | Описание |
| ---------------- | -------- | --------------------------------------------- |
| `timeoutSeconds` | `number` | Максимальное время ожидания сигнала в секундах. |

### Возвращаемое значение

`string`

The raw received signal as a string.

---

## subghz.transmitFile()

```ts
subghz.transmitFile(filename: string): boolean;
```

Transmits a saved signal from a file.

### Параметры

| Параметр | Тип | Описание |
| ---------- | -------- | ------------------------------------------------------- |
| `filename` | `string` | The path to the file containing the signal to transmit. |

### Возвращаемое значение

`boolean`

`true`, если передача прошла успешно, иначе `false`.


<a name="wifimd"></a>

# wifi

Wi-Fi connection and HTTP requests.

### Пример

```js
const wifi = require("wifi");

if (!wifi.connected()) {
  wifi.connect("MySSID", 10, "password123");
}

const networks = wifi.scan();
console.log("Available Networks:", networks);

const response = wifi.httpFetch("https://example.com/api", {
  method: "GET",
  headers: { "Content-Type": "application/json" },
});
console.log(response.body);
```

<!-- index-start -->
## WiFi functions

* [wifi.connected()](#wificonnected)
* [wifi.connect()](#wificonnect)
* [wifi.connectDialog()](#wificonnectdialog)
* [wifi.disconnect()](#wifidisconnect)
* [wifi.scan()](#wifiscan)
* [wifi.httpFetch()](#wifihttpfetch)
<!-- index-end -->

## wifi.connected()

```ts
wifi.connected(): boolean;
```

Checks if the device is connected to a Wi-Fi network.

### Возвращаемое значение

`boolean`

`true` if connected, otherwise `false`.

---

## wifi.connect()

```ts
wifi.connect(
  ssid: string,
  timeoutInSeconds: number,
  password: string,
): boolean;
```

Connects to a Wi-Fi network.

### Параметры

| Параметр | Тип | Описание |
| ------------------ | -------- | -------------------------------------------------------------- |
| `ssid` | `string` | The name of the Wi-Fi network (SSID). |
| `timeoutInSeconds` | `number` | The time (in seconds) to wait for a connection before failing. |
| `password` | `string` | The Wi-Fi password. |

### Возвращаемое значение

`boolean`

`true` if successfully connected, otherwise `false`.

---

## wifi.connectDialog()

```ts
wifi.connectDialog(): void;
```

Opens a dialog to select and connect to a Wi-Fi network.

### Возвращаемое значение

`void`

---

## wifi.disconnect()

```ts
wifi.disconnect(): void;
```

Disconnects from the current Wi-Fi network.

### Возвращаемое значение

`void`

---

## wifi.scan()

```ts
wifi.scan(): {
  encryptionType:
 | "OPEN"
 | "WEP"
 | "WPA_PSK"
 | "WPA2_PSK"
 | "WPA_WPA2_PSK"
 | "ENTERPRISE"
 | "WPA2_ENTERPRISE"
 | "WPA3_PSK"
 | "WPA2_WPA3_PSK"
 | "WAPI_PSK"
 | "WPA3_ENT_192"
 | "MAX";
  SSID: string;
  MAC: string;
}[];
```

Scans for available Wi-Fi networks.

### Возвращаемое значение

\{
`encryptionType`: \| `"OPEN"`
\| `"WEP"`
\| `"WPA_PSK"`
\| `"WPA2_PSK"`
\| `"WPA_WPA2_PSK"`
\| `"ENTERPRISE"`
\| `"WPA2_ENTERPRISE"`
\| `"WPA3_PSK"`
\| `"WPA2_WPA3_PSK"`
\| `"WAPI_PSK"`
\| `"WPA3_ENT_192"`
\| `"MAX"`;
`SSID`: `string`;
`MAC`: `string`;
\}[]

An array of available networks, each containing:

* `encryptionType`: The type of encryption used (e.g., WPA2, WEP).
* `SSID`: The name of the network.
* `MAC`: The MAC address of the access point.

---

## wifi.httpFetch()

### Сигнатура вызова

```ts
wifi.httpFetch(
  url: string,
  options?: {
    method:
 | "GET"
 | "POST"
 | "DELETE"
 | "PATCH"
 | "PUT"
 | "HEAD"
 | "OPTIONS"
 | "TRACE"
 | "CONNECT";
    body: string;
    binaryResponse: false;
    headers: string[] | [string, string][] | Record<string, string>;
  },
): {
  status: number;
  ok: boolean;
  body: string;
};
```

Выполняет HTTP-запрос.

#### Параметры

| Параметр | Тип | Описание |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `url` | `string` | URL для запроса. |
| `options`? | \{ `method`: \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"`; `body`: `string`; `binaryResponse`: `false`; `headers`: `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt;; \} | Request options including method, body, and headers. |
| `options.method`? | \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"` | - |
| `options.body`? | `string` | - |
| `options.binaryResponse`? | `false` | - |
| `options.headers`? | `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt; | - |

#### Возвращаемое значение

```ts
{
  status: number;
  ok: boolean;
  body: string;
}
```

Объект, содержащий:

* `status`: код состояния HTTP-ответа (например, `200`, `404`).
* `ok`: `true`, если код ответа 200–299, иначе `false`.
* `body`: тело ответа в виде строки.

| Имя | Тип |
| -------- | --------- |
| `status` | `number` |
| `ok` | `boolean` |
| `body` | `string` |

### Сигнатура вызова

```ts
wifi.httpFetch(
  url: string,
  options?: {
    method:
 | "GET"
 | "POST"
 | "DELETE"
 | "PATCH"
 | "PUT"
 | "HEAD"
 | "OPTIONS"
 | "TRACE"
 | "CONNECT";
    body: string;
    responseType: "string";
    headers: string[] | [string, string][] | Record<string, string>;
  },
): {
  status: number;
  ok: boolean;
  body: string;
};
```

Выполняет HTTP-запрос.

#### Параметры

| Параметр | Тип | Описание |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `url` | `string` | URL для запроса. |
| `options`? | \{ `method`: \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"`; `body`: `string`; `responseType`: `"string"`; `headers`: `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt;; \} | Request options including method, body, and headers. |
| `options.method`? | \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"` | - |
| `options.body`? | `string` | - |
| `options.responseType`? | `"string"` | - |
| `options.headers`? | `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt; | - |

#### Возвращаемое значение

```ts
{
  status: number;
  ok: boolean;
  body: string;
}
```

Объект, содержащий:

* `status`: код состояния HTTP-ответа (например, `200`, `404`).
* `ok`: `true`, если код ответа 200–299, иначе `false`.
* `body`: тело ответа в виде строки.

| Имя | Тип |
| -------- | --------- |
| `status` | `number` |
| `ok` | `boolean` |
| `body` | `string` |

### Сигнатура вызова

```ts
wifi.httpFetch(
  url: string,
  options?: {
    method:
 | "GET"
 | "POST"
 | "DELETE"
 | "PATCH"
 | "PUT"
 | "HEAD"
 | "OPTIONS"
 | "TRACE"
 | "CONNECT";
    body: string;
    responseType: "binary";
    headers: string[] | [string, string][] | Record<string, string>;
  },
): {
  status: number;
  ok: boolean;
  body: Uint8Array;
};
```

Выполняет HTTP-запрос.

#### Параметры

| Параметр | Тип | Описание |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `url` | `string` | URL для запроса. |
| `options`? | \{ `method`: \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"`; `body`: `string`; `responseType`: `"binary"`; `headers`: `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt;; \} | Request options including method, body, and headers. |
| `options.method`? | \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"` | - |
| `options.body`? | `string` | - |
| `options.responseType`? | `"binary"` | - |
| `options.headers`? | `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt; | - |

#### Возвращаемое значение

```ts
{
  status: number;
  ok: boolean;
  body: Uint8Array;
}
```

Объект, содержащий:

* `status`: код состояния HTTP-ответа (например, `200`, `404`).
* `ok`: `true`, если код ответа 200–299, иначе `false`.
* `body`: тело ответа в виде строки.

| Имя | Тип |
| -------- | ------------ |
| `status` | `number` |
| `ok` | `boolean` |
| `body` | `Uint8Array` |

### Сигнатура вызова

```ts
wifi.httpFetch(
  url: string,
  options?: {
    method:
 | "GET"
 | "POST"
 | "DELETE"
 | "PATCH"
 | "PUT"
 | "HEAD"
 | "OPTIONS"
 | "TRACE"
 | "CONNECT";
    body: string;
    responseType: "string" | "binary";
    headers: string[] | [string, string][] | Record<string, string>;
  },
): {
  status: number;
  ok: boolean;
  body: string | Uint8Array;
};
```

Выполняет HTTP-запрос.

#### Параметры

| Параметр | Тип | Описание |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `url` | `string` | URL для запроса. |
| `options`? | \{ `method`: \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"`; `body`: `string`; `responseType`: `"string"` \| `"binary"`; `headers`: `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt;; \} | Request options including method, body, and headers. |
| `options.method`? | \| `"GET"` \| `"POST"` \| `"DELETE"` \| `"PATCH"` \| `"PUT"` \| `"HEAD"` \| `"OPTIONS"` \| `"TRACE"` \| `"CONNECT"` | - |
| `options.body`? | `string` | - |
| `options.responseType`? | `"string"` \| `"binary"` | - |
| `options.headers`? | `string`[] \| \[`string`, `string`\][] \| `Record`&lt;`string`, `string`&gt; | - |

#### Возвращаемое значение

```ts
{
  status: number;
  ok: boolean;
  body: string | Uint8Array;
}
```

Объект, содержащий:

* `status`: код состояния HTTP-ответа (например, `200`, `404`).
* `ok`: `true`, если код ответа 200–299, иначе `false`.
* `body`: тело ответа в виде строки.

| Имя | Тип |
| -------- | ------------------------ |
| `status` | `number` |
| `ok` | `boolean` |
| `body` | `string` \| `Uint8Array` |
