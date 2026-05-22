---
title: HW6 — Управление состоянием. Context + useReducer + Router + GigaChat
course: Netology BHEMBD-25-OFRR-2 — Основы frontend-разработки
homework: 6
task_url: https://netology.ru/profile/program/bhembd-25-ofrr-2/lessons/569338/lesson_items/3269129
tech_stack: [Vite, React 18, JavaScript, Context+useReducer, React Router 6, react-markdown, rehype-highlight, Jest, RTL]
---

# HW6 — Глобальное состояние чатов + GigaChat API

Глобальный стор на Context + useReducer, маршрутизация, персистентность localStorage, реальная интеграция с GigaChat (с автоматическим fallback на mock, если токен не задан).

## Что реализовано

### Глобальное состояние
- `ChatContext` + `chatReducer`: actions `CREATE_CHAT`, `DELETE_CHAT`, `RENAME_CHAT`, `SELECT_CHAT`, `ADD_MESSAGE`, `UPDATE_MESSAGE`, `SET_LOADING`, `SET_ERROR`, `HYDRATE`.
- Сущности: `Chat`, `Message`, `ChatState`, `ChatAction` (типы документированы в JSDoc).

### Sidebar
- Список всех чатов.
- Кнопка «Новый чат».
- Переключение без потери истории.
- Inline-редактирование названия (двойной клик / иконка).
- Удаление с подтверждением через `window.confirm`.
- Поиск по названию **и содержимому последнего сообщения**.

### Персистентность
- Автоматическое сохранение всего состояния в `localStorage` (`netology-fe-hw6:chats`).
- Гидратация при старте через `try/catch` (битый JSON не ломает приложение).

### Маршрутизация
- `/` — список чатов / последний открытый.
- `/chat/:id` — конкретный чат, восстанавливается по URL.
- Удаление активного чата → редирект на `/`.

### Автогенерация названия
- Из первого user-сообщения, обрезается до 40 символов.
- Если короткое/пустое — «Новый чат N».

### GigaChat API (`src/api/gigachat.js`)
- Запрос к `POST /api/v1/chat/completions` с заголовками, контекстом диалога (`messages`).
- Поддержка `stream: true` через `fetch` + ReadableStream + SSE-парсер.
- **Fallback на mock**, если `VITE_GIGACHAT_TOKEN` не установлен — приложение всё равно работает на самопроверке.
- Передача `system` промпта из настроек.

### Markdown + подсветка
- `react-markdown` + `rehype-highlight` для блоков кода.
- Тема подсветки кода загружается через `highlight.js/styles/github.css`.

## Запуск

```bash
npm install
cp .env.example .env.local   # опционально, иначе mock
npm run dev
npm run build
npm test
```

### Переменные окружения

| Переменная | Описание |
|---|---|
| `VITE_GIGACHAT_TOKEN` | Access token GigaChat. Без него → mock-режим. |
| `VITE_GIGACHAT_BASE_URL` | Default: `https://gigachat.devices.sberbank.ru/api/v1` |

## Чек-лист самопроверки

- [x] Состояние чатов в глобальном сторе.
- [x] Sidebar отображает список.
- [x] Create / edit / delete работают.
- [x] Переключение без потери истории.
- [x] Восстановление из localStorage.
- [x] `/` и `/chat/:id` работают.
- [x] Автогенерация названия.
- [x] Реальный API + fallback на mock.
- [x] Контекст диалога передаётся.
- [x] Streaming/SSE с fallback на REST.
- [x] react-markdown.
- [x] Подсветка кода через rehype-highlight + highlight.js.
