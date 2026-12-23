# API Automation Framework (Python + Pytest)

**Проект создан на курсе [Автоматизация тестирования API с Python](https://stepik.org/course/233196/info), тестовый фреймворк для [qa-automation-engineer-api-course](https://github.com/Nikita-Filonov/qa-automation-engineer-api-course)**

[![API tests](https://github.com/lobanov-qa/autotests-api/actions/workflows/tests.yml/badge.svg)](https://github.com/lobanov-qa/autotests-api/actions/workflows/tests.yml) ![Python](https://img.shields.io/badge/python-3670A0?style=flat-square&logo=python&logoColor=ffdd54) ![Pytest](https://img.shields.io/badge/pytest-%23ffffff.svg?style=flat-square&logo=pytest&logoColor=2f9fe3) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat-square&logo=githubactions&logoColor=white) 

---
- **Pytest** - работа с фикстурами и параметризацией.
- **HTTPX** - HTTP-клиент, логирование запросов/ответов, event hooks.
- **Pydantic** - валидация данных, работа с моделями запросов и ответов.
- **Swagger-coverage-tool** - отслеживание покрытия API по OpenAPI-спецификации.
- **Faker** - генерация правдоподобных тестовых данных.
- **Allure** - детальные отчёты с логированием и curl-командами.

---

## Структура

```
clients/
├── api_client.py       # базовый клиент, allure-шаги
├── event_hooks.py      # лог запроса и curl в отчёт
├── api_coverage.py     # трекер swagger-coverage
├── private_http_builder.py  # приватный клиент с токеном и кэшем
├── errors_schema.py    # схема ответов с ошибками валидации
└── courses/, users/... # клиенты по доменам, рядом схемы
tests/                  # тесты по тем же доменам
fixtures/               # фикстуры pytest
tools/                  # ассерты, allure-конфиг, fakers, логгер
testdata/               # файлы для тестов загрузки
config.py               # настройки из .env через pydantic-settings
```

---

## Начало работы

> ⚠️ **Важно:** проект тестирует учебную платформу [qa-automation-engineer-api-course](https://github.com/Nikita-Filonov/qa-automation-engineer-api-course), которая должна быть запущена локально

### Клонирование репозитория
Для начала работы клонируйте репозиторий проекта с помощью Git:
```bash
git clone https://github.com/lobanov-qa/autotests-api.git
cd autotests-api
```

### Создание виртуального окружения
Рекомендуется использовать виртуальное окружение для управления зависимостями проекта. Следуйте инструкциям для вашей операционной системы:

#### Linux / MacOS
```bash
python3 -m venv venv
source venv/bin/activate
```

#### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

### Установка зависимостей
После активации виртуального окружения установите зависимости проекта, перечисленные в `requirements.txt`:
```bash
pip install -r requirements.txt
```

### Запуск тестов с генерацией Allure-отчёта
Для запуска тестов и генерации Allure-отчёта используйте следующую команду:
```bash
pytest -m "regression" --alluredir=./allure-results
```


### Просмотр Allure-отчёта
После выполнения тестов вы можете сгенерировать и просмотреть Allure-отчёт с помощью:
```bash
allure serve allure-results
```
---