# Быстрый старт Swagger

> Источники: [Petstore](https://petstore3.swagger.io/) · [Swagger Editor](https://editor.swagger.io/) · маршруты те же, что в [быстром старте Postman](../postman/quick-start.md)

Здесь вы откроете живую документацию, соберёте спецификацию Users API и заберёте её в Postman.

## Запрос в Swagger UI

Убедитесь, что страница Petstore открывается: [Установка](installation.md). Дальше — демо, которое Swagger показывает как образец API.

> **Видео:** [разбор Swagger UI](https://www.youtube.com/watch?v=opevzmQJ1-Y) · [Editor с нуля](https://rutube.ru/video/96799721351c397f2b59cd9fa93c2244/) · [все видео](videos.md)

1. Откройте [petstore3.swagger.io](https://petstore3.swagger.io/).
2. В блоке **pet** найдите `GET /pet/findByStatus`.
3. Нажмите **Try it out**.
4. В поле `status` оставьте `available`.
5. Нажмите **Execute**.

Ниже появятся запрос, который UI собрал, и ответ сервера. Код `200` — список питомцев. `401` или `403` — на операции висит замок: нажмите **Authorize** и повторите. Любой HTTP-код в этом блоке значит, что UI дошёл до сервера `https://petstore3.swagger.io/api/v3`.

### Как это работает

1. Браузер скачал [openapi.json](https://petstore3.swagger.io/api/v3/openapi.json).
2. Swagger UI нарисовал пути из `paths`.
3. **Execute** отправил `GET` на сервер из поля `servers` и показал тело ответа.

Тот же файл в редакторе, слева YAML, справа UI:

[editor.swagger.io/?url=https://petstore3.swagger.io/api/v3/openapi.json](https://editor.swagger.io/?url=https://petstore3.swagger.io/api/v3/openapi.json)

## Своя спецификация

В [Postman](../postman/quick-start.md) коллекция Laravel раскладывается на Auth, Users и Posts. Ниже — OpenAPI для ветки Users: те же шесть вызовов, что в шпаргалке [REST](../README.md).

1. Откройте [editor.swagger.io](https://editor.swagger.io/).
2. Выделите текст слева и замените его файлом ниже.
3. Дождитесь, пока справа появятся операции **users** без красной ошибки слева.

Поля `paths`, `components` и `security` разобраны в главе [OpenAPI](openapi.md).

```yaml
openapi: 3.0.4
info:
  title: Users API
  description: Маршруты из шпаргалки REST. Локальный Laravel — php artisan serve.
  version: 1.0.0
servers:
  - url: http://127.0.0.1:8000
    description: Локальный Laravel
tags:
  - name: users
    description: Пользователи
paths:
  /api/users:
    get:
      tags: [users]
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
        '401':
          description: Нет или неверный токен
    post:
      tags: [users]
      summary: Создать пользователя
      operationId: createUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInput'
            example:
              name: Test User
              email: user@example.com
      responses:
        '201':
          description: Создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '422':
          description: Ошибка валидации
  /api/users/{id}:
    parameters:
      - $ref: '#/components/parameters/UserId'
    get:
      tags: [users]
      summary: Один пользователь
      operationId: showUser
      responses:
        '200':
          description: Пользователь
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    $ref: '#/components/schemas/User'
        '404':
          description: Не найден
    put:
      tags: [users]
      summary: Полностью заменить
      operationId: replaceUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInput'
      responses:
        '200':
          description: Обновлён
    patch:
      tags: [users]
      summary: Частично обновить
      operationId: updateUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInput'
      responses:
        '200':
          description: Обновлён
    delete:
      tags: [users]
      summary: Удалить
      operationId: deleteUser
      responses:
        '204':
          description: Удалён, тела нет
components:
  parameters:
    UserId:
      name: id
      in: path
      required: true
      schema:
        type: integer
        example: 1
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
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
security:
  - bearerAuth: []
```

Параметр `id` стоит на пути `/api/users/{id}` один раз: его наследуют GET, PUT, PATCH и DELETE. В Petstore тот же приём — общие параметры не копируют в каждый метод.

Справа должны быть шесть операций. **Authorize** появляется из-за корневого `security`: UI будет слать `Authorization: Bearer …`.

### Сохранить файл

**File → Save as YAML** и положите файл в репозиторий API, например `openapi.yaml` в корне Laravel-проекта. Это аналог кнопки **Save** у коллекции Postman: описание живёт в git, а не только во вкладке браузера.

## Импорт в Postman

1. В Postman нажмите **Import**.
2. Перетащите `openapi.yaml` или вставьте текст из Editor.
3. Postman создаст коллекцию. Имена запросов берутся из `operationId`: `listUsers`, `createUser`, `showUser`.

Дальше это обычная коллекция: environment `base_url`, токен, тесты. Как устроены запрос и тест — в [быстром старте Postman](../postman/quick-start.md). Официальная справка импорта: [Import data](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/).

Проверка после импорта: запрос `listUsers` смотрит на `http://127.0.0.1:8000/api/users`, query-параметр `page` равен `1`.

## Запрос к локальному Laravel

1. Запустите сервер: `php artisan serve` (по умолчанию `http://127.0.0.1:8000`).
2. Маршруты — в `routes/api.php`. Список: `php artisan route:list --path=api`. См. [Laravel — REST API](../../Backend/laravel/api.md).
3. Вызовите `listUsers` из импортированной коллекции Postman.
4. На вкладке **Headers** добавьте `Accept: application/json`. Токен — вкладка **Authorization → Bearer Token**, если маршрут закрыт `auth:sanctum`.

**Try it out** на сайте `editor.swagger.io` по адресу `127.0.0.1` браузер часто режет: страница Editor и ваш Laravel — разные origin. Для локального вызова используйте Postman. Editor в этот момент нужен, чтобы править контракт и смотреть превью справа.

Ошибка `419` или редирект на login значит то же, что в Postman: маршрут попал в `web` middleware с CSRF. Нужен префикс `/api`.

## Что изучить дальше

| Тема | Ссылка |
|------|--------|
| Видео | [Видео](videos.md) |
| Поля файла | [OpenAPI](openapi.md) |
| Тесты на эти же запросы | [Быстрый старт Postman](../postman/quick-start.md) |
| Большой пример спецификации | [Petstore YAML](https://github.com/swagger-api/swagger-petstore/blob/master/src/main/resources/openapi.yaml) |
| Текст стандарта | [OpenAPI 3.0.4](https://spec.openapis.org/oas/v3.0.4.html) |
