# Backend API (Kanban / Jira-like)

REST API на базе **json-server** для фронтенда: доски, колонки и задачи в стиле Jira/Kanban.

---

## Запуск

```bash
cd backend
npm install
npm start
```

Сервер: **http://localhost:3001**

---

## Модели данных

### Board (доска)

| Поле   | Тип   | Описание    |
|--------|--------|-------------|
| `id`   | number | Уникальный ID |
| `title`| string | Название доски |

### Column (колонка)

| Поле    | Тип   | Описание        |
|---------|--------|-----------------|
| `id`    | number | Уникальный ID   |
| `boardId` | number | ID доски      |
| `title` | string | Название колонки (Todo, In Progress, Done) |
| `order` | number | Порядок колонки на доске |

### Task (задача)

| Поле         | Тип   | Описание |
|--------------|--------|----------|
| `id`         | number | Уникальный ID |
| `columnId`   | number | ID колонки (куда перемещать при drag-and-drop) |
| `boardId`    | number | ID доски |
| `title`      | string | Заголовок |
| `description`| string | Описание |
| `priority`   | string | `low` \| `medium` \| `high` |
| `assignee`   | string | Исполнитель |
| `reporter`   | string | Автор/постановщик |
| `type`       | string | `task` \| `bug` \| `feature` |
| `status`     | string | `todo` \| `in_progress` \| `done` (можно синхронизировать с колонкой) |
| `labels`     | string[] | Метки, например `["frontend", "ui"]` |
| `createdAt`  | string | Дата создания (YYYY-MM-DD) |
| `updatedAt`  | string | Дата обновления |
| `dueDate`    | string | Дедлайн (YYYY-MM-DD) |
| `estimate`   | string | Оценка времени, например `"3h"`, `"1d"` |

---

## Эндпоинты (json-server)

Базовый URL: **http://localhost:3001**

### Доски

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/boards` | Список всех досок |
| GET | `/boards/:id` | Одна доска |
| POST | `/boards` | Создать доску (`{ "title": "Новая доска" }`) |
| PATCH / PUT | `/boards/:id` | Обновить доску |
| DELETE | `/boards/:id` | Удалить доску |

### Колонки

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/columns` | Все колонки |
| GET | `/columns?boardId=1` | Колонки одной доски |
| GET | `/columns/:id` | Одна колонка |
| POST | `/columns` | Создать колонку |
| PATCH | `/columns/:id` | Обновить колонку (в т.ч. порядок) |
| DELETE | `/columns/:id` | Удалить колонку |

### Задачи

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/tasks` | Все задачи |
| GET | `/tasks?columnId=1` | Задачи колонки |
| GET | `/tasks?boardId=1` | Задачи доски |
| GET | `/tasks?assignee=Ramazan` | Задачи по исполнителю |
| GET | `/tasks?priority=high` | По приоритету |
| GET | `/tasks/:id` | Одна задача |
| POST | `/tasks` | Создать задачу |
| PATCH | `/tasks/:id` | Обновить задачу (**перемещение между колонками — PATCH `columnId`**) |
| DELETE | `/tasks/:id` | Удалить задачу |

---

## Примеры для фронтенда

### Загрузить доску с колонками и задачами

```javascript
const boardId = 1;

// 1. Доска
const board = await fetch(`http://localhost:3001/boards/${boardId}`).then(r => r.json());

// 2. Колонки доски (отсортированы по order)
const columns = await fetch(`http://localhost:3001/columns?boardId=${boardId}&_sort=order`).then(r => r.json());

// 3. Задачи доски (можно группировать по columnId на фронте)
const tasks = await fetch(`http://localhost:3001/tasks?boardId=${boardId}`).then(r => r.json());
```

### Переместить задачу в другую колонку (drag-and-drop)

```javascript
// PATCH — только меняем columnId (и при желании updatedAt, status)
await fetch(`http://localhost:3001/tasks/1`, {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    columnId: 2,
    updatedAt: '2026-02-13',
    status: 'in_progress'
  })
});
```

### Создать задачу

```javascript
await fetch('http://localhost:3001/tasks', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    columnId: 1,
    boardId: 1,
    title: 'Новая задача',
    description: 'Описание',
    priority: 'medium',
    assignee: 'Ramazan',
    reporter: 'Ramazan',
    type: 'task',
    status: 'todo',
    labels: ['frontend'],
    createdAt: '2026-02-13',
    updatedAt: '2026-02-13'
  })
});
```

**Важно:** `id` для новых записей генерирует json-server автоматически.

### Фильтрация и сортировка (json-server)

- Фильтр: `?columnId=1&priority=high`
- Сортировка: `?_sort=createdAt&_order=desc`
- Пагинация: `?_page=1&_limit=10`

---

## Связи для UI

- У каждой **задачи** есть `columnId` и `boardId` — по ним строй колонки и доски.
- При перетаскивании карточки обновляй у задачи только `columnId` (и при необходимости `status`, `updatedAt`).
- Колонки показывай в порядке поля `order`.

Если нужны дополнительные поля в задачах (например, комментарии или вложения) — их можно добавить в `db.json` и описать в этом README.
