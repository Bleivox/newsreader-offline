# NewsReader Offline + Event Tracker (Swift + SQL)

Demo-портфолио: офлайн-ридер на SwiftUI + SQLite (FTS5) и e2e-трекинг событий → PostgreSQL → дашборд.

## Стек
SwiftUI, GRDB (SQLite + FTS5), PostgreSQL, Metabase

## Проект 1 — NewsReader
Схема БД: authors, articles, bookmarks. Индексы, FTS-поиск.
Ключевые запросы: [sql/README.md](sql/README.md)

## Проект 2 — Events → BI
Формат CSV: `user_id,ts,event,props_json`.
Витрины: events, sessions (30m), purchases.
Отчёты: retention-коход, воронка.

## Скриншоты
см. /docs
