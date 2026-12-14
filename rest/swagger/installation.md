# Установка Swagger

> Источники: [Swagger Editor](https://swagger.io/open-source/swagger-editor/) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)

Для описания API ничего ставить не нужно: Editor и демо Petstore открываются в браузере. Локальный Swagger UI нужен, когда кнопку **Try it out** надо нажать по адресу `http://127.0.0.1:8000`.

## Editor в браузере

1. Откройте [editor.swagger.io](https://editor.swagger.io/).
2. Слева — YAML или JSON, справа — Swagger UI, собранный из этого текста.
3. Ошибка подсвечивается у строки. Пока слева ошибка, справа схема не совпадает с текстом.

| Область | Назначение |
|---------|------------|
| Редактор слева | Файл OpenAPI |
| Превью справа | То, что увидит читатель документации |
| **Authorize** | Токен для операций с `security` |
| **Try it out** | Запрос из браузера на URL из `servers` |

Аккаунт на [swagger.io](https://swagger.io/) для Editor не нужен. Он нужен для командного продукта на том же сайте (в документации он называется Swagger Studio, в старых статьях — SwaggerHub).

> **Видео:** [Swagger UI на примере документации](https://www.youtube.com/watch?v=opevzmQJ1-Y) · [спецификация с нуля в Editor](https://rutube.ru/video/96799721351c397f2b59cd9fa93c2244/)

## Готовое демо

[petstore3.swagger.io](https://petstore3.swagger.io/) — Swagger UI официального примера Petstore. Спека, которую рисует эта страница: [openapi.json](https://petstore3.swagger.io/api/v3/openapi.json). Исходный YAML: [swagger-petstore](https://github.com/swagger-api/swagger-petstore/blob/master/src/main/resources/openapi.yaml).

Тот же файл можно открыть в Editor через параметр `url` ([так умеет Editor](https://github.com/swagger-api/swagger-editor/blob/master/docs/import.md)):

[editor.swagger.io/?url=https://petstore3.swagger.io/api/v3/openapi.json](https://editor.swagger.io/?url=https://petstore3.swagger.io/api/v3/openapi.json)

Сервер, с которого качается файл, должен отдавать его по HTTPS и разрешать запрос с `editor.swagger.io` (заголовок CORS). У Petstore это уже настроено.

## Локальный Swagger UI (Docker)

Образ `swaggerapi/swagger-ui` без настроек открывает Petstore. Контейнер слушает порт **8080**.

```bash
docker pull swaggerapi/swagger-ui
docker run --rm -p 8080:8080 swaggerapi/swagger-ui
```

Страница: **[http://localhost:8080](http://localhost:8080)**

Свой файл из текущей папки. В описании образа `swaggerapi/swagger-ui` путь к файлу внутри контейнера задаёт переменная `SWAGGER_JSON`.

Git Bash, из папки, где лежит `openapi.yaml`:

```bash
docker run --rm -p 8080:8080 -e SWAGGER_JSON=/spec/openapi.yaml -v "$(pwd):/spec" swaggerapi/swagger-ui
```

PowerShell, из той же папки:

```powershell
docker run --rm -p 8080:8080 -e SWAGGER_JSON=/spec/openapi.yaml -v "${PWD}:/spec" swaggerapi/swagger-ui
```

Если страница открылась, но снова показывает Petstore, образ не увидел файл. Превью того же YAML в [Editor](https://editor.swagger.io/) от Docker не зависит.

В [официальной установке](https://swagger.io/docs/open-source-tools/swagger-ui/usage/installation/) порт контейнера **8080** публикуют как порт **80** на машине. Здесь тот же порт контейнера открыт как `8080`, чтобы не занимать 80.

Локальный UI нужен, чтобы читать свою спецификацию. **Try it out** по адресу `http://127.0.0.1` со страницы `https://editor.swagger.io` браузер часто не выполняет: другая схема и другой origin. Вызов локального Laravel надёжнее отправить из [Postman](../postman/quick-start.md) после импорта YAML.

## Полезные ссылки

- [Swagger Editor](https://swagger.io/open-source/swagger-editor/)
- [Swagger UI](https://swagger.io/open-source/swagger-ui/)
- [Импорт файла в Editor](https://github.com/swagger-api/swagger-editor/blob/master/docs/import.md)
- [Образ Docker](https://hub.docker.com/r/swaggerapi/swagger-ui)

Следующая глава: [Быстрый старт](quick-start.md).
