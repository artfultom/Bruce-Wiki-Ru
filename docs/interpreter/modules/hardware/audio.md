# Audio

Модуль Audio отвечает за воспроизведение звука и генерацию сигналов.

## Функции

### `audio.playFile(filename)`

Воспроизводит аудиофайл из хранилища.

**Параметры:**

| Параметр | Тип | Описание |
| ---------- | -------- | ---------------------- |
| `filename` | `string` | Путь к аудиофайлу |

**Возвращает:** `undefined`

**Пример:**

```javascript
var audio = require("audio");

audio.playFile("/sounds/beep.wav");
```

### `audio.tone(frequency, duration, background)`

Генерирует тон заданной частоты и длительности.

**Параметры:**

| Параметр | Тип | Описание |
| ------------ | --------- | ------------------------------------------- |
| `frequency`  | `number`  | Частота в Гц (по умолчанию: 500) |
| `duration`   | `number`  | Длительность в миллисекундах (по умолчанию: 1000) |
| `background` | `boolean` | Если true — играть в фоне (по умолчанию: false) |

**Возвращает:** `undefined`

**Пример:**

```javascript
var audio = require("audio");

// Play a 1000Hz tone for 500ms
audio.tone(1000, 500);

// Play a tone in the background
audio.tone(800, 2000, true);
```
