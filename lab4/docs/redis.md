# Redis в лабораторной работе №4

## Запуск Redis

Docker-вариант из задания:

```bash
docker run -d --name redis -p 6379:6379 redis:7
```

Так как Docker на машине не установлен, использован Windows-сборка Redis 5.0.14.1:

```powershell
cd C:\Users\sqe\redis
.\redis-server.exe .\redis.windows.conf
```

Проверка:

```powershell
.\redis-cli.exe ping
# PONG
```

## Credentials в n8n

В n8n созданы credentials типа **Redis**:

- Name: `Redis account`
- Host: `127.0.0.1` (при запуске n8n в Docker использовался бы `host.docker.internal`)
- Port: `6379`
- Password: пустой
- Database: `0`

## Workflow 1 — создание и чтение ключа

Файл: `flows/flow-09-redis.json`

Цепочка: **Manual Trigger → Redis Set → Redis Get**.

- Redis Set: ключ `obukhovskii`, значение `Обуховский Кирилл, СДП УИР-241, lab4`.
- Redis Get: читает ключ `obukhovskii`.

После ручного запуска вторая нода возвращает значение ключа — это видно в панели OUTPUT на скриншоте `08-redis-set-get.png`.

## Workflow 2 — удаление и проверка отсутствия

Файл: `flows/flow-10-redis.json`

Цепочка: **Manual Trigger → Redis Delete → Redis Get → Code**.

- Redis Delete: удаляет ключ `obukhovskii`.
- Redis Get: читает ключ после удаления и получает `null` — значит, ключа больше нет.
- Code: формирует объект `{ key, exists: false, value: null }`.

Отдельной операции Exists в ноде Redis нет, поэтому проверка отсутствия выполнена через Get + Code. Дополнительно это подтверждается командой `redis-cli EXISTS obukhovskii` (возвращает `0`).

Результат виден на скриншоте `09-redis-delete-exists.png`.

## Проверка через redis-cli

```powershell
.\redis-cli.exe GET obukhovskii
# "Обуховский Кирилл, СДП УИР-241, lab4"

.\redis-cli.exe DEL obukhovskii
# (integer) 1

.\redis-cli.exe EXISTS obukhovskii
# (integer) 0
```

## Как это работает

Redis — хранилище «ключ → значение» в памяти. Нода Redis Set выполняет команду `SET`, Get — `GET`, Delete — `DEL`. Команда `EXISTS` в ноде отсутствует, поэтому в workflow используется `GET`: для удалённого ключа он возвращает `null`. n8n подключается к Redis по TCP (по умолчанию порт 6379) через credentials. При запуске n8n в контейнере Redis на хосте доступен по имени `host.docker.internal`, при нативном запуске — по `127.0.0.1`.
