# Swagger

> Официальный сайт: [swagger.io](https://swagger.io/) · с чего начать: [What is Swagger?](https://swagger.io/open-source/getting-started/)

**Swagger** — набор инструментов вокруг файла **OpenAPI**: редактор, интерактивная документация и генерация клиентов. Сам формат файла с 2015 года называется OpenAPI Specification. Его ведёт [OpenAPI Initiative](https://www.openapis.org/), а не сайт Swagger.

В этом разделе — тот же API, что в [Postman](../postman/README.md): сначала публичное демо, затем описание `GET/POST /api/users` для локального Laravel. Теория HTTP — в [Основах REST](../postman/rest-basics.md).

## Разделы

| Страница | Описание |
|----------|----------|
| [OpenAPI](openapi.md) | Из чего состоит файл: `paths`, схемы, ответы, Bearer |
| [Установка](installation.md) | Editor и Swagger UI в браузере, локальный UI через Docker |
| [Быстрый старт](quick-start.md) | Petstore, спецификация Users API, импорт в Postman |
| [Видео](videos.md) | YouTube и Rutube по OpenAPI и Swagger Editor |

## Полезные видео

| Название | Ссылка |
|----------|--------|
| Требования и документация REST API. OpenAPI, Swagger (рус., ~14 мин) | [YouTube](https://www.youtube.com/watch?v=opevzmQJ1-Y) |
| OpenAPI и Swagger Editor с нуля (рус., ~16 мин) | [Rutube](https://rutube.ru/video/96799721351c397f2b59cd9fa93c2244/) |
| OpenAPI 3.0: Swagger Editor (англ.) | [YouTube](https://www.youtube.com/watch?v=mViFmjcDOoA) |

Полный список: [Видео по Swagger](videos.md)

## Swagger и Postman

Оба инструмента смотрят на один и тот же API. Файл OpenAPI можно импортировать в Postman: из него собирается коллекция.

| Задача | Куда |
|--------|------|
| Описать маршруты, поля и коды ответов | Файл OpenAPI, правая панель [Swagger Editor](https://editor.swagger.io/) |
| Показать API человеку в браузере | [Swagger UI](https://swagger.io/open-source/swagger-ui/) |
| Отправить запрос, сохранить окружение, написать автотест | [Postman](../postman/README.md) |
| Вызвать локальный Laravel без возни с CORS в браузере | Postman или Swagger UI, запущенный локально |

## Когда использовать Swagger

| Задача | Swagger |
|--------|---------|
| Договориться о контракте до кода | Набросать `openapi.yaml` в Editor |
| Отдать фронтенду список полей и примеров | Ссылка на Swagger UI |
| Проверить, что спека валидна | Подсветка ошибок слева в Editor |
| Разобрать чужой публичный API | Открыть его `openapi.json` в Editor или UI |
| Прогнать тесты после деплоя | Импорт файла в Postman, вкладка **Tests** |

## Быстрая шпаргалка

Те же маршруты, что в [REST](../README.md) и в [Postman](../postman/README.md):

```
GET    /api/users          → список
GET    /api/users/1        → одна запись
POST   /api/users          → создание (тело JSON)
PUT    /api/users/1        → полное обновление
PATCH  /api/users/1        → частичное обновление
DELETE /api/users/1        → удаление
```

В OpenAPI это объект `paths`. Готовый файл — в [быстром старте](quick-start.md).

## Связанные разделы

| Раздел | Связь |
|--------|-------|
| [Postman](../postman/README.md) | Запросы, коллекции, тесты; импорт этого же YAML |
| [Основы REST](../postman/rest-basics.md) | Методы, статусы, JSON |
| [Laravel — REST API](../../Backend/laravel/api.md) | `routes/api.php`, Sanctum |
| [Laravel — маршруты](../../Backend/laravel/routing.md) | `apiResource` |

## Полезные ссылки

- [swagger.io](https://swagger.io/)
- [Документация инструментов](https://swagger.io/docs/)
- [Swagger Editor](https://editor.swagger.io/)
- [Swagger UI — Petstore](https://petstore3.swagger.io/) — живое демо
- [OpenAPI 3.0.4](https://spec.openapis.org/oas/v3.0.4.html) — текст спецификации
