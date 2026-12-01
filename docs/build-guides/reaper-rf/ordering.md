# Заказ компонентов

![Reaper RF](images/51-final.jpg){ width="600" }

## PCB

![Reaper RF PCB](elecrow-pcb.png){ width="400" }

Почти полностью собранный Reaper RF можно заказать в Elecrow — [здесь](https://www.elecrow.com/bruce-pcb-rf-reaper.html){target="_blank" rel="noopener"}.

**Обратите внимание:** часть сборки придётся выполнить самостоятельно, а [дополнительные детали](#дополнительные-детали) нужно докупать отдельно. В комплект входят не все компоненты, необходимые для сборки.

## Дополнительные детали

Для сборки Reaper RF понадобятся следующие детали. Для удобства даны ссылки на поиск на AliExpress, но эти же детали можно найти и у других продавцов.

Проверяйте, что заказываете именно то, что нужно: у некоторых позиций есть несколько версий или похожие названия.

### GPS-модуль

**ATGM336H**

**Обратите внимание:** GPS-модуль должен быть с прямоугольной керамической антенной — крупная квадратная антенна без доработок с Reaper RF не совместима.

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-atgm336h-gps-module.html){target="_blank" rel="noopener"}

![ATGM336H](atgm336h-gps-module.png){ width="200" }

### Антенны

Для сборки Reaper RF нужны три антенны: одна для Sub-GHz (433 МГц) и две для 2,4 ГГц (Wi-Fi/BLE).

**Обратите внимание:** у антенн должен быть **разъём SMA male** (штырёк внутри).

В некоторых лотах в комплекте идёт кабель UFL-SMA. Если берёте такой, внимательно смотрите на длину: слишком короткий или слишком длинный кабель неудобен. **Рекомендуется 10 см**.

![Антенна](antenna-sma-male.png){ width="200" }

#### Антенна 433 МГц

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-433-mhz-antenna-sma.html){target="_blank" rel="noopener"}

#### Антенна 2,4 ГГц

**Обратите внимание:** для сборки Reaper RF нужно заказать **две** такие антенны.

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-2.4-ghz-antenna-sma.html){target="_blank" rel="noopener"}

### 2 × кабеля UFL-SMA

**Обратите внимание:** со стороны SMA у кабеля должен быть **разъём female** (отверстие внутри).

Рекомендуемая длина кабеля — **10 см**.

![Кабель UFL-SMA](ufl-to-sma-cable.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-sma-to-ufl-cable.html){target="_blank" rel="noopener"}

### UFL-пигтейл

Такие кабели ещё называют I-PEX1.

Можно взять кабель UFL-SMA и отрезать у него SMA-разъём.

![UFL-пигтейл](ufl-pigtail.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-ufl-pigtail-open-end.html){target="_blank" rel="noopener"}


### Аккумулятор

**LiPo-аккумулятор 102050 с двумя проводами и разъёмом JST-PH с шагом 1,25 мм.**

![Аккумулятор 102050](battery-102050-125.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-102050-battery-1.25.html){target="_blank" rel="noopener"}

> **Примечание:** если не удаётся найти аккумулятор 102050 с разъёмом на 1,25 мм, можно купить аккумулятор без разъёма и отдельный комплект проводов с подходящим разъёмом 1,25 мм.
>
> Провода разъёма припаиваются к проводам аккумулятора. **Обязательно соблюдайте полярность** при установке разъёма.
>
> ![Провода JST 1,25 мм](jst-wires-125.png){ width="200" }
>
> [Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-jst-1.25-wires.html){target="_blank" rel="noopener"}
>
> **⚠️ Важно:** при пайке проводов к LiPo-аккумулятору следите, чтобы провода аккумулятора не касались друг друга и металлических предметов. Короткое замыкание может повредить аккумулятор и привести к возгоранию.


### Крепёж

Для сборки корпуса понадобится крепёж M2 — болты или саморезы.

4 × M2 × 8 мм (socket head cap или button head) для передней части корпуса с экраном.

12 × M2 × 4-6 мм (socket head cap или button head) для передней, задней и боковых частей корпуса.

#### Button Head

**Болты**

![Болты button head](m2-button-head-bolts.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-m2-button-head-bolts.html){target="_blank" rel="noopener"}

**Саморезы**

![Саморезы button head](m2-button-head-self-tapping-screws.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-m2-button-head-self-tapping-screws.html){target="_blank" rel="noopener"}

#### Socket Head Cap

**Болты**

![Болты socket head cap](m2-socket-head-cap-bolts.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-m2-socket-head-cap-bolts.html){target="_blank" rel="noopener"}


**Саморезы**

![Саморезы socket head cap](m2-socket-head-cap-self-tapping-screws.png){ width="200" }

[Поиск на AliExpress](https://www.aliexpress.com/w/wholesale-m2-socket-head-cap-self-tapping-screws.html){target="_blank" rel="noopener"}


### Детали для 3D-печати

Корпус Reaper RF состоит из нескольких деталей, напечатанных на 3D-принтере. Все STL-файлы можно скачать одним ZIP-архивом или по отдельности ниже.

![Корпус на 3D-принтере](images/40-3d-printed-case.jpg){ width="200" }

[Скачать всё](stls/reaper-rf-case.zip)

**Отдельные STL-файлы:**

* [Задняя часть](stls/reaper-rf-case-back.stl)
* [Передняя часть](stls/reaper-rf-case-front.stl)
* [Верх](stls/reaper-rf-case-top.stl)
* [Низ](stls/reaper-rf-case-bottom.stl)
* [Боковина с ИК](stls/reaper-rf-case-side-ir.stl)
* [Боковина с LED](stls/reaper-rf-case-side-led.stl)
* [Экран](stls/reaper-rf-case-screen.stl)

[Далее: подготовка плат →](prepare-pcbs.md){ .md-button .md-button--primary }
