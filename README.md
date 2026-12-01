# Редактирование Wiki

## Предварительные требования

### Установка Python (если он ещё не установлен)

- Скачайте Python с официального сайта: [https://www.python.org/downloads/windows/](<https://www.python.org/downloads/windows/>)

Во время установки установите флажок **«Add Python to PATH»** (Добавить Python в PATH).

**ИЛИ**

- Установите Python через Microsoft Store.

### Клонирование или открытие репозитория Wiki

bash

```bash
git clone https://github.com/your/repo.git
cd repo
```

### Создание виртуального окружения (рекомендуется)

bash

```bash
python -m venv venv
venv\Scripts\activate
```

В командной строке должно появиться обозначение `(venv)`.

### Установка зависимостей

bash

```bash
pip install -r requirements.txt
```

## Локальный запуск сайта

Выполните команду:

bash

```bash
python -m mkdocs serve --livereload
```

В результате вы должны увидеть примерно следующее сообщение:

text

```text
INFO     - Serving on http://127.0.0.1:8000/
```

### Открытие сайта в браузере

Перейдите по адресу:

[http://localhost:8000](<http://localhost:8000>)

При изменении Markdown-файлов сайт будет автоматически обновляться.

## Сборка статических файлов (необязательно)

Чтобы сгенерировать статическую версию сайта в папке `site/`, выполните команду:

bash

```bash
mkdocs build
```

## Карточки для социальных сетей (Social Cards)

Для работы с карточками социальных сетей необходимо установить **Cairo Graphics**.

Инструкцию по установке можно найти [здесь](<https://squidfunk.github.io/mkdocs-material/plugins/requirements/image-processing/#cairo-graphics>).