# STATUS — calendar-web

> Памятка для AI-агентов и разработчиков. Проверено 2026-12-30 (2 коммита, последний 0819e68 от 2025-07-07).

## ⚠️ Статус: заброшенная заготовка, заменена
Ранняя попытка календаря задач. Реального приложения нет — только стартовый шаблон Vite + файл типов.
**Актуальная версия Notte-календаря — `Finn013/Calendar_Pro_Notte`** (предыдущая — `Finn013/Calendar_Notte_pro`). Новую работу здесь не вести.

## Стек
Vite 7, React 19, TypeScript ~5.8; в зависимостях объявлены (но не используются) `zustand`, `react-router-dom`, `date-fns`, `lucide-react`.

## Карта файлов
```
src/App.tsx          стандартный счётчик из шаблона Vite (не календарь)
src/main.tsx, *.css  шаблон
types/calendar.ts    задуманная модель данных: TaskItem, DayData (задачи + timeSpent), LongTermTask,
                     ShoppingItem, CalendarData (days по ключу YYYY-MM-DD, вид year/month/week/day)
.github/workflows/deply.yml   деплой на Pages через peaceiris/actions-gh-pages (имя файла с опечаткой)
README.md            стандартный README шаблона Vite
```

## Запуск
`npm install && npm run dev`; сборка `npm run build` (tsc -b && vite build).

## Что сделано
Только модель типов (`types/calendar.ts`). UI отсутствует (~0–5%).

## Проблемы
- `vite.config.ts` без `base` — на `https://finn013.github.io/calendar-web/` ассеты не найдутся.
- Workflow пишет в ветку `gh-pages`, а Pages настроен как `workflow` из `main` — конфигурации не согласованы.
- CI-деплой падает (проверено 2026-12-30): шаг Build, `vite build` → «error during build» (Vite 7 на Node 18 из workflow; Vite 7 требует Node 20.19+).
- Весь YAML workflow сдвинут на 5 пробелов (валиден, но нестандартен).

## Связанные репозитории
- `Finn013/Calendar_Notte_pro` → `Finn013/Calendar_Pro_Notte` — реализованный календарь, где идеи из `types/calendar.ts` (задачи по дням, учёт времени) уже воплощены.

Рекомендация: архивировать репозиторий.
