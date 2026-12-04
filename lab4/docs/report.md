# Отчёт по лабораторной работе №4 (n8n)

**ФИО:** Обуховский Кирилл
**Группа:** СДП УИР-241

## Краткое описание выполненного

В ходе работы я освоил n8n как low-code платформу автоматизации: установил n8n и Redis, изучил базовые и продвинутые ноды (Manual Trigger, Set, Code, IF, HTTP Request, Schedule Trigger, NoOp, Redis), собрал восемь workflow, настроил подключение к Redis и реализовал создание, чтение, удаление и проверку отсутствия ключа. Ачивки в работе не выполнялись.

## Способ установки

n8n и Redis запущены в Docker Desktop. Для работы Linux-контейнеров на Windows предварительно установлены WSL 2 и компонент «Платформа виртуальной машины».

- Docker Desktop: 29.10.1 (движок WSL 2)
- n8n: образ `n8nio/n8n:1.123.103`, порт 5678
- Redis: образ `redis:7`, порт 6379
- Volume с данными n8n: `n8n_data` → `/home/node/.n8n`
- Volume для файлов: `n8n_files` → `/data`

Создание volume и запуск контейнеров:

```bash
docker volume create n8n_data
docker volume create n8n_files

docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -v n8n_files:/data \
  -e N8N_SECURE_COOKIE=false \
  -e N8N_DIAGNOSTICS_ENABLED=false \
  -e GENERIC_TIMEZONE=Europe/Moscow \
  n8nio/n8n:1.123.103

docker run -d --name redis --restart unless-stopped \
  -p 6379:6379 redis:7
```

Проверка контейнеров:

```bash
docker ps
docker exec redis redis-cli ping
# PONG
```

После запуска n8n открыт по адресу http://localhost:5678, создан аккаунт владельца (email `obukhovskii@example.com`).

## Состав работы

| Файл | Назначение |
| --- | --- |
| `flows/flow-01-manual-set.json` | Manual Trigger → Set → Code (2.1) |
| `flows/flow-02-code.json` | Code: JavaScript-основы (2.2) |
| `flows/flow-03-if.json` | IF: ветвление по фамилии (2.3) |
| `flows/flow-04-set.json` | Set: topic, timestamp, payload (2.4) |
| `flows/flow-05-http.json` | HTTP Request → Code (2.5) |
| `flows/flow-06-schedule.json` | Schedule Trigger раз в минуту (2.6) |
| `flows/flow-09-redis.json` | Redis Set → Get (3) |
| `flows/flow-10-redis.json` | Redis Delete → Get → проверка отсутствия (3) |

## Освоенные ноды

- **Manual Trigger** — ручной запуск workflow.
- **Set** — формирование и изменение полей (`payload`, `topic`, `timestamp`), выражения `{{ $now.toISO() }}`.
- **Code** — JavaScript: `let`/`const`, `if/else`, цикл `for`, массивы, объекты, возврат JSON.
- **IF** — ветвление по строковому условию (contains).
- **HTTP Request** — GET-запрос к публичному API `https://catfact.ninja/fact`, Response Format = JSON.
- **Schedule Trigger** — запуск по расписанию (каждую минуту для демонстрации).
- **NoOp** — конечные точки веток.
- **Redis** — операции Set, Get и Delete. Отдельной операции Exists в ноде Redis (typeVersion 1) нет, поэтому отсутствие ключа проверяется через Get: после удаления GET возвращает `null`, а Code-нода формирует признак `exists: false`.

## Использованные AI-промпты

1. «Сгенерируй workflow n8n из нод Manual Trigger → Set → Code, где Set задаёт payload с фамилией и topic lab4/<фамилия>/basic, а Code возвращает полученные данные».
2. «Напиши JavaScript для ноды Code в n8n: используй let/const, if/else, цикл for, массив и объект, верни объект с полем payload».
3. «Как настроить ноду IF в n8n, чтобы она проверяла вхождение фамилии в строку payload и отправляла поток в true/false ветки?»
4. «Как в HTTP Request ноде n8n выполнить GET-запрос к https://catfact.ninja/fact и передать JSON в следующую Code ноду?»
5. «Как подключить Redis к n8n: какой Host указывать при запуске Redis на хосте, какие операции Set/Get/Delete использовать и как проверить отсутствие ключа, если в ноде Redis нет операции Exists?»
6. «Составь структуру отчёта и docs/redis.md для лабораторной работы по n8n».

## Особенности Redis-нод

В используемой версии n8n (1.123.103) нода Redis поддерживает операции Delete, Get, Increment, Info, Keys, List Length, Pop, Publish, Push и Set, но не содержит отдельной операции **Exists**. Поэтому во втором Redis-workflow отсутствие ключа проверяется так:

1. **Redis Delete** удаляет ключ `obukhovskii`.
2. **Redis Get** пытается прочитать удалённый ключ и возвращает `value: null`.
3. **Code** анализирует результат и возвращает `exists: false` и пояснение.

Дополнительно отсутствие ключа можно проверить через `redis-cli EXISTS obukhovskii` (команда вернёт `0`).

## Результаты работы (скриншоты)

**Версия n8n:**

![Версия n8n](../screenshots/01-version.png)

**2.1. Manual Trigger → Set → Code:**

![2.1](../screenshots/02-manual-set.png)

Результат в OUTPUT ноды Code:

![2.1 OUTPUT](../screenshots/02-manual-set-data.png)

**2.2. Code node:**

![2.2](../screenshots/03-code.png)

Результат выполнения Code-ноды:

![2.2 OUTPUT](../screenshots/03-code-data.png)

**2.3. IF node:**

![2.3](../screenshots/04-if.png)

Результат проверки условия и ветки IF:

![2.3 OUTPUT](../screenshots/04-if-data.png)

**2.4. Set node (изменение полей):**

![2.4](../screenshots/05-set.png)

Сформированное сообщение:

![2.4 OUTPUT](../screenshots/05-set-data.png)

**2.5. HTTP Request node:**

![2.5](../screenshots/06-http.png)

Ответ внешнего API после обработки:

![2.5 OUTPUT](../screenshots/06-http-data.png)

**2.6. Schedule Trigger:**

![2.6](../screenshots/07-schedule.png)

Результат тестового запуска workflow с Schedule Trigger:

![2.6 OUTPUT](../screenshots/07-schedule-data.png)

**3. Redis: создание и чтение ключа:**

![Redis Set/Get](../screenshots/08-redis-set-get.png)

Значение ключа в OUTPUT ноды Redis Get:

![Redis Set/Get OUTPUT](../screenshots/08-redis-set-get-data.png)

**3. Redis: удаление и проверка отсутствия ключа:**

![Redis Delete/Get](../screenshots/09-redis-delete-exists.png)

Проверка отсутствия ключа (Get вернул null):

![Redis Delete/Get OUTPUT](../screenshots/09-redis-delete-exists-data.png)

## Выводы

В ходе работы я научился запускать n8n и Redis, собирать workflow из визуальных нод и связывать их между собой. Я разобрался, как работают триггеры (ручной и по расписанию), как Set формирует данные, как Code позволяет писать произвольную логику на JavaScript, как IF делит поток на ветки, а HTTP Request получает данные из внешнего API. Отдельно я освоил работу с Redis из n8n: создание ключа, чтение значения, удаление и проверку отсутствия ключа. Стало понятно, что n8n удобен для быстрой автоматизации без написания отдельного сервиса, а сложную логику можно выносить в Code-ноды. Ачивки по заданию не выполнялись.
