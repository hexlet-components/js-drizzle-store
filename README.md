<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-drizzle-store">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# Drizzle ORM: учебный магазин

[![Tests](https://github.com/hexlet-components/js-drizzle-store/actions/workflows/test.yml/badge.svg)](https://github.com/hexlet-components/js-drizzle-store/actions/workflows/test.yml)
[![Check](https://github.com/hexlet-components/js-drizzle-store/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-drizzle-store/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-drizzle-store), образовательного проекта.

## Зачем это нужно

Репозиторий используется в курсе Хекслета [«Drizzle ORM»](https://ru.hexlet.io/courses/js-drizzle?utm_source=github&utm_medium=referral&utm_campaign=hexlet-components&utm_content=js-drizzle-store). На нём запускаются примеры уроков и выполняются самостоятельные работы на JavaScript. Программы запускает Node.js напрямую. В нём лежит полная схема магазина из шести таблиц и её миграция, поэтому схему перед работой готовить не нужно.

## Требования

- Node.js 26 или новее и npm, [инструкция по установке](https://github.com/Hexlet/ru-instructions/blob/main/nodejs.md)
- Docker с Compose, [инструкция по установке](https://github.com/Hexlet/ru-instructions/blob/main/docker.md). Без Docker подойдёт свой PostgreSQL, см. раздел «Без Docker»
- Make
- [mise](https://mise.jdx.dev/) для проверок репозитория, см. раздел «Разработка». Курсу он не нужен, но через него удобно поставить Node.js, [инструкция](https://github.com/Hexlet/ru-instructions/blob/main/nodejs.md#используя-менеджер-версий-mise)

## Состав

| Файл | Назначение |
| --- | --- |
| `src/db/schema.js` | Таблицы `products`, `customers`, `orders`, `orderItems`, `categories` и `productCategories` и описания связей `relations()` для Relations API |
| `src/db/index.js` | Подключение Drizzle к PostgreSQL через пул `pg`, экспортирует `db` и `pool`. При `DRIZZLE_LOG=true` в `.env` печатает каждый SQL-запрос |
| `src/validation.js`, `src/product-patch.js` | Проверка нового товара и частичного обновления через `drizzle-zod` |
| `src/import-products.js` | Импорт пачки товаров с проверкой до транзакции |
| `drizzle/` | Миграция полной схемы, сгенерированная Drizzle Kit |
| `src/seed.js` | Учебные данные магазина для пустой базы |
| `src/demo.js` | Пример запроса с `innerJoin` |
| `compose.yaml` | PostgreSQL 18 в контейнере `drizzle-course-db` на порту `5432` |

## Запуск

Все команды выполняются из каталога проекта. Подготовка ставит пакеты, создаёт `.env` из `.env.example` и запускает PostgreSQL.

```bash
make setup
```

Compose поднимает PostgreSQL 18 в контейнере `drizzle-course-db` на порту `5432` с пользователем `postgres` и паролем `postgres`. Такой адрес базы используют уроки курса. Команда `--wait` дожидается, пока база начнёт принимать подключения. Данные хранятся в томе и переживают перезапуск контейнера. Если порт `5432` уже занят своим PostgreSQL, контейнер не нужен, см. раздел «Без Docker».

Каждый урок работает в своей пустой базе. Для неё создаётся база, её адрес записывается в `.env`, затем применяется миграция.

```bash
make db-create DB=drizzle_joins
# в .env: DATABASE_URL=postgres://postgres:postgres@localhost:5432/drizzle_joins
make migrate
make seed
make demo
```

`make db-create` создаёт базу внутри контейнера. `make migrate` и `make demo` вызывают `npm run db:migrate` и `npm run demo`, как в уроках, а `make seed` запускает _src/seed.js_.

Программа печатает заказы покупателей.

```text
[
  { customer: 'Аня', orderId: 1 },
  { customer: 'Аня', orderId: 2 },
  { customer: 'Борис', orderId: 3 }
]
```

Контейнер останавливается командой `make db-down`. Команда `docker compose down -v` удаляет его вместе со всеми базами.

## Без Docker

Проекту нужен любой PostgreSQL, до которого программа доходит по адресу из `DATABASE_URL`. Каждому уроку нужна своя пустая база, и создать её можно любым способом. В PostgreSQL для этого есть утилита `createdb` и SQL-команда `CREATE DATABASE`.

```bash
createdb drizzle_joins
psql -c "CREATE DATABASE drizzle_joins"
```

Обе команды делают одно и то же, достаточно любой из них.

### PostgreSQL на своём компьютере

PostgreSQL ставится по [инструкции для вашей системы](https://github.com/Hexlet/ru-instructions/blob/main/postgresql.md). Вместе с сервером ставятся `createdb` и `psql`. По умолчанию сервер слушает порт `5432`, а пользователь и пароль задаются при установке.

```bash
createdb -h localhost -p 5432 -U postgres drizzle_joins
# в .env: DATABASE_URL=postgres://postgres:<пароль>@localhost:5432/drizzle_joins
npm run db:migrate
```

### Облачная база

Подойдёт облачный сервис с PostgreSQL, например Neon или Supabase. Сервис выдаёт строку подключения, она записывается в `DATABASE_URL` целиком, вместе с параметрами после `?`.

Отдельная база для урока создаётся в панели сервиса или через `psql` по выданной строке.

```bash
psql "<строка подключения>" -c "CREATE DATABASE drizzle_joins"
```

Если сервис даёт только одну базу, уроки работают в ней по очереди. Перед следующим уроком таблицы и журнал миграций удаляются, затем миграция применяется заново.

```bash
psql "<строка подключения>" -c "DROP SCHEMA IF EXISTS drizzle CASCADE; DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
npm run db:migrate
```

## Разработка

Проверки репозитория собраны в [mise](https://mise.jdx.dev/). Команда `mise run setup` ставит пакеты и git-хуки, `mise run check` запускает тот же набор проверок, что и CI.

## Тесты

Тесты проверяют миграцию и ограничения схемы, связи для Relations API, модули валидации и импорта, а также запуск _src/seed.js_ и _src/demo.js_. Они пересоздают схему базы, поэтому работают только с базой, имя которой оканчивается на `_test`. Команда `make test` создаёт базу `drizzle_store_test` в контейнере и запускает тесты на ней.

```bash
make test
```

## Отличия от других репозиториев организации

Проект повторяет код курса, поэтому версии пакетов и команды совпадают с уроками.

- Пакеты ставит npm, потому что уроки пишут `npm run` и `npm install`.
- Тесты идут на vitest и используют JavaScript-файлы. Команда `npm run check:syntax` проверяет синтаксис программ, тестов и конфигурации через Node.js.
- Версии `drizzle-orm`, `drizzle-kit`, `pg` и остальных пакетов закреплены точно. Обновление меняет вывод программ, и он расходится с уроками. Поднимать их нужно вместе с курсом.

## Чего здесь нет

- Промежуточной схемы из двух таблиц, `products` и `customers`, на которой построены уроки про вставку, выборку, обновление и удаление.
