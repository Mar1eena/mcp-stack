# MCP Stack

Docker-стек MCP-серверов для интеграции AI-ассистентов (Cursor, Claude и др.) с **Yandex Tracker**, **GitLab** и **1C:EDT**.

| Сервер | Способ запуска | Порт | Транспорт |
|--------|----------------|------|-----------|
| Yandex Tracker (YT) | Docker (`yt-mcp`) | 3001 | HTTP |
| GitLab | Docker (`gitlab-mcp`) | 3002 | SSE |
| 1C:EDT (EDT) | Плагин в 1C:EDT | 8765 | HTTP |

## Требования

- [Docker](https://docs.docker.com/get-docker/) и Docker Compose
- Для **YT** — OAuth-токен и ID организации Yandex Cloud
- Для **GitLab** — Personal Access Token и URL API GitLab
- Для **EDT** — установленный плагин [EDT-MCP](https://github.com/DitriXNew/EDT-MCP) в 1C:EDT

## Быстрый старт

1. Скопируйте файл переменных окружения:

```bash
cp .env.example .env
```

2. Заполните `.env` своими значениями (см. раздел [Конфигурация](#конфигурация)).

3. Запустите контейнеры:

```bash
make upd
```

или:

```bash
docker compose up -d
```

4. Настройте подключение в MCP-клиенте (см. раздел [Подключение](#подключение)).

## Конфигурация

Переменные окружения задаются в файле `.env` (шаблон — `.env.example`).

### GitLab MCP

| Переменная | Описание |
|------------|----------|
| `GITLAB_PERSONAL_ACCESS_TOKEN` | Personal Access Token GitLab |
| `GITLAB_API_URL` | URL API, например `https://gitlab.com/api/v4` или `http://<host>/api/v4` |
| `GITLAB_PROJECT_ID` | ID или путь проекта по умолчанию (необязательно) |
| `GITLAB_ALLOWED_PROJECT_IDS` | Список разрешённых проектов через запятую (необязательно) |
| `GITLAB_READ_ONLY_MODE` | Только чтение (`true` / `false`, по умолчанию `false`) |
| `USE_GITLAB_WIKI` | Включить Wiki API |
| `USE_MILESTONE` | Включить Milestone API |
| `USE_PIPELINE` | Включить Pipeline API |
| `SSE` | Режим SSE-транспорта (по умолчанию `true`) |

### Yandex Tracker MCP

| Переменная | Описание |
|------------|----------|
| `MCP_HTTP_PORT` | HTTP-порт сервера (по умолчанию `3001`) |
| `SCHEMAS_PATH` | Путь к схемам внутри контейнера (по умолчанию `/app/schemas`) |

> Токен и ID организации для YT передаются **в заголовках** при подключении MCP-клиента, а не через `.env`.

## Подключение

В репозитории есть пример конфигурации — файл [`mcp.json`](mcp.json). Его можно использовать как основу для настройки MCP-клиента.

### Cursor

Создайте или отредактируйте файл `.cursor/mcp.json` в корне вашего проекта (или добавьте серверы в глобальные настройки Cursor → MCP):

```json
{
  "mcpServers": {
    "YT": {
      "url": "http://localhost:3001",
      "headers": {
        "Authorization": "<OAuth-токен Yandex Tracker>",
        "X-Cloud-Org-ID": "<ID организации Yandex Cloud>"
      }
    },
    "EDT": {
      "url": "http://localhost:8765/mcp"
    },
    "GITLAB": {
      "type": "sse",
      "url": "http://localhost:3002/sse"
    }
  }
}
```

После сохранения перезапустите MCP-серверы в настройках Cursor или перезагрузите окно редактора.

### Yandex Tracker (YT)

- **URL:** `http://localhost:3001`
- **Аутентификация:** заголовки запроса
  - `Authorization` — OAuth-токен Yandex Tracker ([получить в Yandex OAuth](https://oauth.yandex.ru/))
  - `X-Cloud-Org-ID` — ID организации в Yandex Cloud (для Yandex 360 может использоваться другой заголовок — см. документацию вашего MCP-сервера)

Контейнер запускается образом `marleena/yt-mcp:latest`.

### GitLab

- **URL:** `http://localhost:3002/sse`
- **Транспорт:** SSE (`"type": "sse"`)
- Токен и параметры API задаются в `.env` при запуске Docker-контейнера

Контейнер запускается образом `zereight050/gitlab-mcp:latest`. Подробнее: [zereight/gitlab-mcp](https://github.com/zereight/gitlab-mcp).

### 1C:EDT (EDT)

EDT MCP **не входит** в Docker Compose — это плагин, который работает внутри 1C:EDT.

1. Установите плагин [EDT-MCP](https://github.com/DitriXNew/EDT-MCP) в 1C:EDT.
2. В настройках плагина включите автозапуск сервера (порт по умолчанию — **8765**).
3. Для **Cursor** рекомендуется включить **Plain text mode** в настройках EDT MCP (Cursor не поддерживает embedded resources).
4. Подключите клиент по URL: `http://localhost:8765/mcp`

## Управление

```bash
# Запуск / обновление контейнеров
make upd

# Остановка
docker compose down

# Просмотр логов
docker compose logs -f

# Логи конкретного сервиса
docker compose logs -f gitlab-mcp
docker compose logs -f yt-mcp
```

## Проверка работоспособности

Убедитесь, что контейнеры запущены:

```bash
docker compose ps
```

Порты должны быть доступны локально:

| Сервис | Проверка |
|--------|----------|
| YT | `http://localhost:3001` |
| GitLab | `http://localhost:3002/sse` |
| EDT | `http://localhost:8765/mcp` (при запущенном 1C:EDT) |

В Cursor откройте **Settings → MCP** и убедитесь, что все серверы в статусе *Connected*.

## Устранение неполадок

**MCP-сервер не подключается в Cursor**
- Проверьте, что Docker-контейнеры запущены (`docker compose ps`).
- Убедитесь, что порты не заняты другими процессами.
- Для GitLab используйте `localhost`, а не `0.0.0.0`, в URL клиента.

**YT возвращает ошибку авторизации**
- Проверьте актуальность OAuth-токена.
- Убедитесь, что `X-Cloud-Org-ID` соответствует вашей организации.

**GitLab не отвечает**
- Проверьте `GITLAB_PERSONAL_ACCESS_TOKEN` и `GITLAB_API_URL` в `.env`.
- Убедитесь, что `SSE=true` в `.env` (используется по умолчанию).

**EDT недоступен**
- Убедитесь, что 1C:EDT запущен и плагин EDT MCP активен.
- Включите **Plain text mode** для совместимости с Cursor.
- Проверьте, что порт 8765 не заблокирован файрволом.

## Структура репозитория

```
mcp-stack/
├── docker-compose.yml   # Описание Docker-сервисов
├── mcp.json             # Пример конфигурации MCP-клиента
├── .env.example         # Шаблон переменных окружения
├── makefile             # Команда make upd
└── README.md
```
