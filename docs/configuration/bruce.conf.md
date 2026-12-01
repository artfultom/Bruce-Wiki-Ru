# bruce.conf

Этот файл хранит настройки между запусками и при смене прошивки на устройстве, если вы пользуетесь [Launcher](https://bmorcelli.github.io/Launcher/){target="_blank" rel="noopener"} и запускаете другие прошивки.

TODO: не хранить пароль в открытом виде :P

Если файла `bruce.conf` нет ни в LittleFS, ни на SD-карте (при её наличии), он будет создан.

## bruce.conf по умолчанию

```json
{
  "priColor": "a80f",
  "secColor": "880f",
  "bgColor": "0",
  "themeFile": "",
  "themeOnSd": 0,
  "dimmerSet": 10,
  "bright": 100,
  "tmz": 0,
  "soundEnabled": 1,
  "soundVolume": 100,
  "wifiAtStartup": 0,
  "instantBoot": 0,
  "ledBright": 50,
  "ledColor": "960064",
  "ledBlinkEnabled": 1,
  "ledEffect": 0,
  "ledEffectSpeed": 5,
  "ledEffectDirection": 1,
  "webUI": {
    "user": "admin",
    "pwd": "bruce"
  },
  "webUISessions": {},
  "wifiAp": {
    "ssid": "BruceNet",
    "pwd": "brucenet"
  },
  "wifiMAC": "",
  "evilWifiNames": [],
  "evilWifiEndpoints": {
    "getCredsEndpoint": "/creds",
    "setSsidEndpoint": "/ssid",
    "showEndpoints": true,
    "allowSetSsid": true,
    "allowGetCreds": true
  },
  "evilWifiPasswordMode": 0,
  "wifi": {},
  "mifareKeys": [],
  "startupApp": "",
  "wigleBasicToken": "",
  "devMode": 0,
  "colorInverted": 1,
  "badUSBBLEKeyboardLayout": 0,
  "badUSBBLEKeyDelay": 50,
  "disabledMenus": [],
  "qrCodes": [
    {
      "menuName": "Bruce AP",
      "content": "WIFI:T:WPA;S:BruceNet;P:brucenet;;"
    },
    {
      "menuName": "Bruce Wiki",
      "content": "https://github.com/pr3y/Bruce/wiki"
    },
    {
      "menuName": "Bruce Site",
      "content": "https://bruce.computer"
    },
    {
      "menuName": "Rickroll",
      "content": "https://youtu.be/dQw4w9WgXcQ"
    }
  ]
}
```
