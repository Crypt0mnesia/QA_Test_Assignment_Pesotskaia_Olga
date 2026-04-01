# Тестовое задание на позицию QA Экосистема Альфа

**ФИО:** Песоцкая Ольга  
**Дата:** 01.04.2026  
**Затрачено времени:** 8 часов

---

## Содержание

1. [Задание 1. API тестирование](./task1-api-tests/report.md)
2. [Задание 2. Исследовательское тестирование сайта](./task2-web-tests/report.md)
3. [Задание 3. Вопрос из практики](./task3-practice-question.md)

---

## Файлы Postman

- [Коллекция](./task1-api-tests/Doct24_API_Tests.postman_collection.json)
- [Окружение](./task1-api-tests/Doct24_Environment.postman_environment.json)

**Импорт:** Postman → Import → выберите файлы.

---

## Скриншоты

Скриншоты к багам находятся в папке [task2-web-tests/screenshots/](./task2-web-tests/screenshots/).

---

## Выводы

- **API:** Все 10 протестированных эндпоинтов работают корректно.
- **Сайт:** Найдено 14 багов (6 критических, остальные средние и низкие). Основные проблемы — отсутствие валидации полей, несоответствие форматов телефона, неинформативные сообщения об ошибках.
- **Сайт не готов к эксплуатации.** Требуется исправление форм, валидации и бэкенда.

---

## Структура репозитория

```text
QA_Test_Assignment_Pesotskaia_Olga/
├── README.md
├── .gitignore
├── task1-api-tests/
│   ├── report.md
│   ├── Doct24_API_Tests.postman_collection.json
│   └── Doct24_Environment.postman_environment.json
├── task2-web-tests/
│   ├── report.md
│   └── screenshots/
└── task3-practice-question.md


