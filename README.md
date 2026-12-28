<div align="center">

<img src="apps/frontend/public/favicon.svg" width="64" height="64" alt="Логотип Poker Planning">

<h1>Poker Planning</h1>

<p><b>Оценка задач покером планирования в реальном времени для команды</b></p>

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0E7490?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
</p>

</div>

---

## О проекте

Poker Planning помогает распределённой команде оценивать задачи вместе: участники выбирают карты каждый со своего экрана, а значения открываются всем одновременно, поэтому чужой голос не влияет на оценку.

Что умеет приложение:

- Создавать комнату без регистрации и приглашать в неё по коду из четырёх букв или по ссылке
- Оценивать по колоде Фибоначчи или по чётной колоде
- Вести список задач комнаты: добавлять, редактировать, удалять и выбирать текущую
- Скрывать значения карт, пока владелец комнаты не раскроет их, и сохранять итоговую оценку задачи
- Обновлять участников, голоса и задачи у всех без перезагрузки страницы
- Регистрировать аккаунт и показывать список своих комнат
- Переключать светлую и тёмную тему

## Архитектура

```mermaid
flowchart LR
    subgraph Client["Браузер"]
        UI["Страницы и виджеты<br/>(React)"]
        Query["TanStack Query и Axios"]
        Socket["WebSocket-клиент"]
    end
    subgraph Web["Веб-слой"]
        Proxy["nginx или прокси Vite"]
    end
    subgraph Api["Backend (FastAPI)"]
        Rest["REST API<br/>(/api/v1)"]
        Hub["WebSocket комнаты"]
        Services["Сервисы и репозитории<br/>(SQLAlchemy)"]
    end
    DB[("PostgreSQL")]
    UI --> Query --> Proxy --> Rest --> Services --> DB
    Rest -->|"изменения"| Hub
    Hub -->|"события комнаты"| Socket
    Socket -->|"обновить данные"| Query
```

Действия идут через REST, а WebSocket сообщает участникам об изменениях; разбор слоёв лежит в `docs/ARCHITECTURE.md`.

## Запуск

Нужен Docker и свободные порты 80, 8000 и 5432. Команда выполняется в корне проекта.

```bash
# собрать и поднять фронтенд, бэкенд и PostgreSQL
docker compose up --build
```

Этот Compose рассчитан на локальный запуск: в нём включены демо-данные и задан ключ по умолчанию, поэтому на сервере нужно указать свой `JWT_SECRET_KEY` и отключить `SEED_DEMO_DATA`.

Для разработки нужны ещё Node.js 20, pnpm 10 и Python 3.13. Если запущен весь стек из Docker, сначала остановите его.

```bash
# поднять только базу
docker compose up -d postgres
```

Бэкенд настраивается в первом терминале.

```bash
# перейти в каталог бэкенда
cd apps/backend
```

```bash
# создать виртуальное окружение
python3 -m venv .venv
```

```bash
# активировать окружение
source .venv/bin/activate
```

```bash
# установить зависимости бэкенда
pip install -r requirements.txt
```

```bash
# применить миграции
alembic upgrade head
```

```bash
# запустить API на порту 8000, ссылки-приглашения ведут на фронтенд разработки
FRONTEND_URL=http://localhost:5173 uvicorn app.main:app --reload --port 8000
```

Фронтенд запускается во втором терминале из корня проекта.

```bash
# установить зависимости фронтенда
pnpm install
```

```bash
# запустить фронтенд на порту 5173
pnpm dev:frontend
```

Запуск успешен, когда открывается <http://localhost> (в разработке <http://localhost:5173>).
