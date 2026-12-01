# Microphone

Модуль Microphone отвечает за запись звука со встроенного микрофона устройства.

## Функции

### `mic.recordWav()`

Начинает запись с микрофона и возвращает записанные аудиоданные.

**Параметры:** нет

**Возвращает:** `ArrayBuffer` — сырые аудиоданные либо `null`, если запись не удалась

**Пример:**

```javascript linenums="1"
var mic = require("mic");
var storage = require("storage");
var dialog = require("dialog");

// Basic audio recording
var audioData = mic.record();

if (audioData) {
    console.log("Recording successful!");
    console.log("Audio data length:", audioData.byteLength, "bytes");

    // Save to file
    storage.write("audio/recording.wav", audioData);
    dialog.info("Audio saved to audio/recording.wav");
} else {
    dialog.error("Recording failed!");
}
```
