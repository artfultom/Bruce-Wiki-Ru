# Установка

## Официальный веб-прошивальщик

Самый простой способ установить Bruce — официальный [Web Flasher](https://bruce.computer/flasher){target="_blank" rel="noopener"}.


## Bruce App

[Приложение Bruce App](companion-apps.md) прошивает устройство с компьютера (Linux, Windows, macOS) или с телефона на Android. Ссылки на загрузку и шаги установки описаны в разделе [Сопутствующие приложения](companion-apps.md).


## Launcher

Воспользуйтесь [Launcher](https://bmorcelli.github.io/Launcher/){target="_blank" rel="noopener"}: после его прошивки вы сможете обновлять Bruce и многие другие прошивки по воздуху.


## M5Stack M5Burner

Прошивку можно записать напрямую через [M5Burner](https://docs.m5stack.com/en/download){target="_blank" rel="noopener"}: найдите «Bruce» в нужной категории устройств и нажмите `Burn`.

> Официальные сборки публикует пользователь «owner», у них есть скриншоты


## Ручная прошивка

### Командная строка

Скачайте свежий бинарный файл с официального [Web Flasher](https://bruce.computer/flasher){target="_blank" rel="noopener"} и прошейте его локально с помощью esptool.py

```sh
esptool.py --port /dev/ttyACM0 write_flash 0x00000 Bruce_device_version.bin
```

### Веб-прошивальщики

Пригодятся, если официальный прошивальщик не работает или нужно записать `.bin`, собранный вами вручную.

[ESPWebTool](https://esptool.spacehuhn.com/){target="_blank" rel="noopener"}

[ESPConnect](https://thelastoutpostworkshop.github.io/ESPConnect/){target="_blank" rel="noopener"}
