# Redis в лабораторной работе №4

## Запуск Redis

Redis запущен контейнером из официального образа:

```bash
docker run -d --name redis --restart unless-stopped -p 6379:6379 redis:7
```

Проверка:

```bash
docker exec redis redis-cli ping
# PONG
```

## Credentials в n8n

В n8n созданы credentials типа **Redis**:

- Name: `Redis account`
- Host: `host.docker.internal` (n8n и Redis запущены в отдельных контейнерах; `127.0.0.1` внутри контейнера n8n указывал бы на сам контейнер)
- Port: `6379`
- Password: пустой
- Database: `0`

## Workflow 1 — создание и чтение ключа

Файл: `flows/flow-09-redis.json`

Цепочка: **Manual Trigger → Redis Set → Redis Get**.

- Redis Set: ключ `obukhovskii`, значение `Обуховский Кирилл, СДП УИР-241, lab4`.
- Redis Get: читает ключ `obukhovskii`.

После ручного запуска вторая нода возвращает значение ключа — это видно в панели OUTPUT на скриншоте `08-redis-set-get-data.png`.

## Workflow 2 — удаление и проверка отсутствия

Файл: `flows/flow-10-redis.json`

Цепочка: **Manual Trigger → Redis Delete → Redis Get → Code**.

- Redis Delete: удаляет ключ `obukhovskii`.
- Redis Get: читает ключ после удаления и получает `null` — значит, ключа больше нет.
- Code: формирует объект `{ key, exists: false, value: null }`.

Отдельной операции Exists в ноде Redis нет, поэтому проверка отсутствия выполнена через Get + Code. Дополнительно это подтверждается командой `redis-cli EXISTS obukhovskii` (возвращает `0`).

Результат виден на скриншоте `09-redis-delete-exists.png`.

## Проверка через redis-cli

```bash
docker exec redis redis-cli GET obukhovskii
# "Обуховский Кирилл, СДП УИР-241, lab4"

docker exec redis redis-cli DEL obukhovskii
# (integer) 1

docker exec redis redis-cli EXISTS obukhovskii
# (integer) 0
```

## Как это работает

Redis — хранилище «ключ → значение» в памяти. Нода Redis Set выполняет команду `SET`, Get — `GET`, Delete — `DEL`. Команда `EXISTS` в ноде отсутствует, поэтому в workflow используется `GET`: для удалённого ключа он возвращает `null`. n8n подключается к Redis по TCP (по умолчанию порт 6379) через credentials. Оба сервиса запущены в отдельных контейнерах, порт 6379 опубликован на хосте, поэтому n8n обращается к Redis по адресу `host.docker.internal:6379`.
