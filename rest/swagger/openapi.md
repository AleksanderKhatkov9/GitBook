# OpenAPI

> Источники: [OpenAPI 3.0.4](https://spec.openapis.org/oas/v3.0.4.html) · [What is Swagger?](https://swagger.io/open-source/getting-started/)

OpenAPI — текстовое описание REST API: какие URL есть, какие методы их вызывают, что лежит в теле и какой JSON вернётся. Файл пишут в YAML или JSON. Swagger Editor и Swagger UI читают этот файл и рисуют документацию.

Методы и коды ответов те же, что в [Основах REST](../postman/rest-basics.md). Здесь — как записать их в спецификации.

## Корень файла

| Поле | Зачем |
|------|--------|
| `openapi` | Версия формата. В примерах этой книги — `3.0.4`, как у [официального Petstore](https://github.com/swagger-api/swagger-petstore/blob/master/src/main/resources/openapi.yaml) |
| `info` | Название, описание, версия вашего API |
| `servers` | Базовый URL. К нему Swagger UI прибавляет путь |
| `paths` | Маршруты и методы |
| `components` | Схемы, параметры и способы авторизации, на которые ссылаются через `$ref` |
| `security` | Какая схема авторизации включена по умолчанию |
| `tags` | Группы операций в боковом меню UI |

Минимальный каркас:

```yaml
openapi: 3.0.4
info:
  title: Users API
  version: 1.0.0
servers:
  - url: http://127.0.0.1:8000
paths: {}
```

Пустой `paths` валиден: Editor покажет заголовок и сервер, без операций.

## Путь и операция

Один маршрут из шпаргалки — `GET /api/users?page=1`:

```yaml
paths:
  /api/users:
    get:
      summary: Список пользователей
      operationId: listUsers
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            example: 1
      responses:
        '200':
          description: Список
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
```

| Поле операции | Соответствие HTTP |
|---------------|-------------------|
| Ключ `get`, `post`, `put`, `patch`, `delete` | Метод |
| `parameters` + `in: query` | `?page=1` |
| `parameters` + `in: path` | `/api/users/{id}` |
| `requestBody` | Тело POST, PUT, PATCH |
| `responses` | Код и тело ответа |
| `operationId` | Стабильное имя. Postman берёт его как имя запроса при импорте |

Коды, которые уже используются в Laravel-главах книги:

| Код в `responses` | Когда |
|-------------------|--------|
| `'200'` | Успешный GET, PUT, PATCH |
| `'201'` | Успешный POST |
| `'204'` | Успешный DELETE без тела |
| `'401'` | Нет токена |
| `'404'` | Нет записи |
| `'422'` | Ошибка валидации Laravel |

Ключ кода — строка: `'200'`, не число `200`. Иначе YAML прочитает его как число, и спецификация сломается.

## Схема и `$ref`

Повторяющийся объект выносят в `components` и ссылаются на него. Так устроен и Petstore: `Pet`, `Order`, `User`.

```yaml
components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          example: 1
        name:
          type: string
          example: Test User
        email:
          type: string
          format: email
          example: user@example.com
    UserInput:
      type: object
      required: [name, email]
      properties:
        name:
          type: string
        email:
          type: string
          format: email
```

`$ref: '#/components/schemas/User'` значит: «подставь схему `User` из этого же файла». Решётка — начало документа, дальше путь по полям.

`User` — то, что API отдаёт (с `id`). `UserInput` — то, что клиент присылает при создании: `id` ещё нет, `name` и `email` обязательны. В Laravel это близко к полям `StoreUserRequest`.

Тело создания:

```yaml
requestBody:
  required: true
  content:
    application/json:
      schema:
        $ref: '#/components/schemas/UserInput'
```

`application/json` — тот же заголовок `Content-Type`, что вы ставите в Postman на вкладке **Body → raw → JSON**.

Ответ списка в этой книге обёрнут в `data`, как в [примере ответа REST](../postman/rest-basics.md):

```json
{
  "data": [
    { "id": 1, "name": "Test User", "email": "user@example.com" }
  ]
}
```

## Авторизация

Для маршрутов с Sanctum или Passport схема — HTTP Bearer:

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

`security` на корне включает замок на всех операциях. В Swagger UI кнопка **Authorize** подставляет заголовок `Authorization: Bearer <token>`. В поле вставляют сам токен, без слова `Bearer`.

Чтобы открыть один метод без токена, на операции пишут `security: []`.

## Что дальше

Откройте Editor и соберите файл целиком: [Установка](installation.md) → [Быстрый старт](quick-start.md).
