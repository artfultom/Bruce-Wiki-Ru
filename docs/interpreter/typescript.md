---
tags:
  - _TODO
todo: Formatting
      Needs updating with all recent JS changes by Matt (@emericklaw)
      Possible changes with the upcomming migration away from Duktape
      Go through each function and check documentation
---
# TypeScript

## Как писать для Bruce на TypeScript

Чтобы создать новое приложение для Bruce с **поддержкой TypeScript** и **современного JavaScript (ES6+)**, воспользуйтесь интерактивным мастером настройки (нужен установленный [node.js](https://nodejs.org/en){target="_blank" rel="noopener"}):

```sh
npx create-bruce-app@latest
```

Когда настройка завершена, перейдите в папку проекта и запустите приложение:

```sh
cd my-bruce-app
npm run start
```

Вместо `npm` при желании можно использовать `pnpm` или `yarn`.

### Важно: совместимость с JavaScript

Если вы **используете мастер настройки (`npx create-bruce-app@latest`)**, проект будет поддерживать **TypeScript** и **современные возможности JavaScript**:

* ✅ **Поддержка TypeScript** — код безопаснее и проще в поддержке.
* ✅ **IntelliSense для функций** — доступные функции, ожидаемые параметры и документация видны прямо в редакторе.
* ✅ **Проверка ошибок** — при неправильном использовании функций вы получаете предупреждения и ошибки.
* ✅ **Современные возможности JavaScript**, в том числе:
    * ✅ `let` и `const`.
    * ✅ циклы `for...of`.
    * ✅ стрелочные функции (`() => {}`).
    * ✅ импорт внешних npm-модулей (`import isEven from "is-even";`).
    * ❌ **Нет** `Object.entries()`, `Promise`, `async/await`, `setInterval`, `setTimeout` (пока).

### Как загрузить свои скрипты в Bruce

При загрузке скриптов в Bruce учитывайте:

* **Загружать можно только файлы JavaScript (`.js`).**
* Если у вас **файлы TypeScript (`.ts`)**, их сначала нужно **скомпилировать в JavaScript** (`.js`).
* Мастер настройки компилирует TypeScript в JavaScript при сборке проекта. Итоговый `.js` лежит в папке `bundle/`.

Если вам нужны **TypeScript** или **современные возможности JavaScript**, всегда создавайте проект через мастер настройки.
