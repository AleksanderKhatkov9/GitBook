# Введение

Локальная документация по веб-разработке, собранная с помощью [HonKit](https://github.com/honkit/honkit).

Официальная документация GitBook: [@gitbook-ng/gitbook](https://gitbook-ng.github.io/)

Все страницы пишутся в **Markdown** (`.md`). HTML в папке `_book/` генерируется автоматически — **не редактируйте** её вручную.

## Быстрый старт

```bash
npm install
npm run serve
```

Книга откроется: **[http://localhost:4000](http://localhost:4000)**

Подробнее: [Установка GitBook](gitbook/installation.md)

---

## Разделы документации


| Раздел                               | Описание                                                                                                                                         |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| [GitBook](gitbook/README.md)         | Установка, создание страниц, меню                                                                                                                |
| [Backend](Backend/README.md)         | [PHP](Backend/php/README.md), [PHP-FPM](Backend/php/php-fpm.md), [Go](Backend/go/README.md), [Python](Backend/python/README.md), [Laravel](Backend/laravel/README.md), [Symfony](Backend/symfony/README.md), [Yii](Backend/yii/README.md) |
| [Android](Android/README.md)         | [Kotlin](Android/kotlin/README.md), [Java](Android/java/README.md), сборка Gradle, [AOSP](Android/aosp.md)                                      |
| [Frontend](Frontend/README.md)       | JavaScript (Vue, React, Next.js), [Node.js](Frontend/js/node/README.md), CSS, HTML, [PM2](Frontend/pm2/README.md)                                    |
| [MySQL](mysql/README.md)             | База данных MySQL                                                                                                                                |
| [Admin](admin/README.md)             | [Filament](admin/filament/README.md), [Nova](admin/nova/README.md), [Moonshine](admin/moonshine/README.md), [AdminLTE](admin/adminlte/README.md) |
| [DevOps](devops/README.md)           | Docker, [Laravel Compose](devops/docker/laravel-compose/README.md), Vagrant, Nginx, Deployer, [Laravel + Next.js](devops/laravel-next/README.md), [VPN Gate](devops/vpn/README.md) |
| [Git](git/README.md)                 | Git, GitHub, ветки, команды                                                                                                                      |
| [REST](rest/README.md)               | REST API, [Postman](rest/postman/README.md), [Swagger](rest/swagger/README.md) — запросы, OpenAPI, коллекции                                      |
| [Алгоритмы](algorithm/README.md)     | Подготовка к собеседованиям: синтаксис → LeetCode                                                                                                |
| [Собеседования](interview/README.md) | [PHP](interview/php.md), [MySQL](interview/mysql.md), [PHP/Laravel](interview/php-laravel.md), [Laravel](interview/laravel.md)                     |
| [Курсы](courses/README.md)           | [Бесплатные](courses/free/README.md), [Платные](courses/paid/README.md)                                                                          |
| [Карьера](career/README.md)          | [Валютная удалёнка](career/remote-currency.md) — поиск remote с оплатой в USD / EUR                                                              |
| [Менеджмент](management/README.md)   | [Рабочий день](management/workday.md), [восстановление](management/recovery.md), [не выгорать](management/burnout.md)                             |
| [SEO](seo/README.md)                 | On-Page, technical, SEO в Laravel                                                                                                                |
| [Аналитика](analytics/README.md)     | [Яндекс Метрика](analytics/yandex.md), [Google Analytics](analytics/google.md), [Matomo](analytics/matomo.md)                                    |
| [ИИ](ai/README.md)                   | Ollama, Continue, OpenRouter, Cursor, Claude, Kiro                                                                                               |
| [Английский](english/README.md)      | Грамматика: времена, части речи, модальные                                                                                                       |


---

## Развёртывание Laravel + Next.js

Fullstack-проекты (Laravel API + Next.js frontend) на одном домене:


| Компонент   | Роль                                    |
| ----------- | --------------------------------------- |
| **Next.js** | Frontend, точка входа (`/`)             |
| **Laravel** | Backend, REST API (`/api`)              |
| **Nginx**   | Прокси на Next.js + PHP-FPM для Laravel |
| **PM2**     | Запуск и перезапуск Next.js на сервере  |


Примеры проектов: `markitect.by`, `marketis.by`, `marketis.site`.

Полная документация: **[Laravel + Next.js](devops/laravel-next/README.md)** — архитектура, `.env`, Nginx, PM2, сборка, Docker.

---

## Структура проекта

```
GitBook/
├── README.md              ← эта страница
├── SUMMARY.md             ← оглавление (меню слева)
├── book.json              ← плагины
├── package.json           ← зависимости и команды
│
├── gitbook/               ← как работать с этой книгой
├── Backend/               ← PHP, Go, Python, PHP-FPM, Laravel, Symfony, Yii
│   ├── php/
│   ├── go/
│   ├── python/
│   ├── laravel/
│   ├── symfony/
│   └── yii/
├── Android/               ← Android: Kotlin, Java, сборка, AOSP
│   ├── kotlin/
│   └── java/
├── Frontend/              ← JavaScript, Node.js, CSS, HTML
│   ├── js/
│   │   ├── vue/
│   │   ├── react/
│   │   └── next/
│   ├── node/              ← Node.js: модули, HTTP, Express
│   ├── css/
│   ├── html/
│   └── pm2/               ← менеджер процессов Node.js / Next.js
├── mysql/
├── admin/
│   ├── filament/
│   ├── nova/
│   ├── moonshine/
│   └── adminlte/
├── devops/
│   ├── docker/
│   │   └── laravel-compose/  ← Laravel + Nginx + MySQL + phpMyAdmin
│   ├── vagrant/
│   ├── linux/
│   ├── nginx/
│   ├── deployer/
│   ├── laravel-next/      ← Laravel + Next.js на одном домене
│   └── vpn/               ← VPN Gate (SoftEther)
├── git/
├── rest/                  ← REST API
│   ├── postman/           ← Postman: установка, запросы, тесты
│   └── swagger/           ← Swagger: OpenAPI, Editor, UI
├── algorithm/             ← подготовка к собеседованиям
├── interview/             ← вопросы PHP Core + MySQL
├── courses/               ← курсы
│   ├── free/              ← бесплатные (RS School, Stepik)
│   └── paid/              ← платные (TeachMeSkills, Stepik)
├── career/                ← карьера, валютная удалёнка
├── management/            ← рабочий день и восстановление
├── seo/
├── analytics/             ← Яндекс Метрика, Google Analytics, Matomo
├── english/               ← грамматика английского языка
├── ai/                    ← Ollama, Continue, OpenRouter, Cursor, Claude, Kiro
│
└── _book/                 ← сгенерированный HTML (не трогать!)
```

---

## Как добавить страницу

1. Создайте `.md` файл, например `Backend/laravel/middleware.md`
2. Добавьте ссылку в `SUMMARY.md`
3. Сохраните — при `npm run serve` страница обновится автоматически

Подробнее: [Страницы и меню](gitbook/pages.md)

---

## Публикация

Сайт собирается автоматически при пуше в ветку `main`. Workflow — [`.github/workflows/pages.yml`](.github/workflows/pages.yml): шаг **build** запускает `npm run build`, шаг **deploy** выкладывает `_book/` на GitHub Pages.

Книга: **[https://aleksanderkhatkov9.github.io/GitBook/](https://aleksanderkhatkov9.github.io/GitBook/)**

Пуш в `develop` сайт не обновляет. Сначала влейте ветку в `main` и запушьте её. Подробнее: [Установка GitBook](gitbook/installation.md).

---

## Полезные команды


| Команда         | Описание                               |
| --------------- | -------------------------------------- |
| `npm run serve` | Локальный просмотр с автообновлением   |
| `npm run build` | Полная сборка в `_book/` (сброс кэша). Сначала остановите `serve` |


