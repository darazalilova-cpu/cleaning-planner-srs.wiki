# Проектирование и нормализация базы данных

Лабораторная №4. Вариант 11 — планировщик уборки. SQLite-схема является самостоятельным учебным артефактом; браузерный прототип использует localStorage согласно ТЗ.

## 1. Анализ предметной области и исходная структура

Пользователь создаёт дело для помещения, назначает местный срок, повторение и напоминание. Выполненный экземпляр сохраняется в истории, следующее повторение относится к той же серии. Одна серия имеет не более одного активного экземпляра. Categories и Labels дают классификацию M:N. Users — локальный профиль без регистрации и пароля. Rooms заменяет Projects из универсального примера, потому что проектам не соответствует ни одно требование варианта 11.

Исходная структура: Cleaning_Flat(task_id, title, due_date, user_id, username, room_id, room_name, category_ids, category_names, label_ids, label_names, label_colors, series_id, interval_days, reminder_minutes, status, completed_at).

Проблемы: списки в ячейках, дублирование названий и профиля. Аномалия обновления — переименование помещения требует изменения многих строк. Аномалия вставки — категорию нельзя добавить без дела. Аномалия удаления — вместе с последним делом теряются сведения о помещении.

## 2. Первая нормальная форма

Все значения атомарны. Для строгого пошагового примера разворачиваем списки в R(task_id, category_id, label_id, title, user_id, username, room_id, room_name, category_name, label_name, color, ...), ключ — (task_id, category_id, label_id). Повторяющиеся группы устранены, но возникает избыточное размножение классификаций. В финальной схеме дело может существовать без категорий и меток.

## 3. Вторая нормальная форма

Устраняем частичные зависимости от составного ключа: task_id определяет данные дела; category_id определяет имя категории; label_id определяет имя и цвет метки. Выделяем Tasks, Categories, Labels и таблицы связей Task_Categories и Task_Labels.

При простом ключе task_id зависимость task_id → user_id → username является транзитивной, а не частичной. Она рассматривается на следующем шаге.

## 4. Третья нормальная форма

Устраняем task_id → user_id → username и task_id → room_id → room_name. Users и Rooms хранят свои атрибуты, Tasks — внешние ключи. Название категории находится только в Categories, имя и цвет метки — только в Labels. Series хранит идентичность серии.

Настройки interval_days и reminder_minutes принадлежат экземпляру: выполненная история должна сохранять прежние значения после изменения активного дела (FR-09). Поэтому зависимости series_id → interval_days нет. Вычисляемая просрочка не хранится: status=pending и due_date раньше текущего местного времени.

Все неключевые атрибуты зависят от полного ключа своей таблицы; транзитивных зависимостей между неключевыми атрибутами нет. Все отношения приведены к 3NF.

## 5. Связи M:N и финальные отношения

| Таблица | Ключ и атрибуты |
|---|---|
| Users | user_id PK, username UNIQUE, created_at |
| Rooms | room_id PK, name UNIQUE |
| Categories | category_id PK, name UNIQUE, description |
| Labels | label_id PK, name UNIQUE, color |
| Series | series_id PK, created_at |
| Tasks | task_id PK, title, description, due_date, status, created_at, completed_at, interval_days, reminder_minutes, reminder_shown, user_id FK, room_id FK, series_id FK |
| Task_Categories | PK(task_id, category_id), два FK |
| Task_Labels | PK(task_id, label_id), два FK |

Users 1:N Tasks, Rooms 1:N Tasks, Series 1:N Tasks с необязательным участием задачи. Tasks M:N Categories и Tasks M:N Labels реализуются таблицами пар. В таблицах пар нет неключевых атрибутов. Каждое дело обязательно принадлежит профилю и помещению.

![ER-диаграмма](https://raw.githubusercontent.com/darazalilova-cpu/cleaning-planner-srs/main/docs/database/er_diagram.png)

[SVG](https://github.com/darazalilova-cpu/cleaning-planner-srs/blob/main/docs/database/er_diagram.svg) · [исходник PlantUML](https://github.com/darazalilova-cpu/cleaning-planner-srs/blob/main/docs/database/er_diagram.puml).

## 6. Ограничения и индексы

PRAGMA foreign_keys=ON включается для каждого соединения. CHECK контролируют длины, статусы, интервал 0–365, варианты напоминания и completed_at. Частичный UNIQUE-индекс запрещает два активных экземпляра серии. Удаление дела каскадно удаляет только его классификации; другие записи истории сохраняются. Удаление используемого помещения и серии запрещено RESTRICT. Индексы поддерживают фильтры владельца/срока, помещения/срока, статуса и обратный поиск классификаций.

## 7. DDL, тестовые данные и проверка

[database/schema.sql](https://github.com/darazalilova-cpu/cleaning-planner-srs/blob/main/database/schema.sql) — полная схема и индексы. [seed_data.sql](https://github.com/darazalilova-cpu/cleaning-planner-srs/blob/main/database/seed_data.sql) заполняет все 8 таблиц: один профиль, шесть помещений, две категории, две метки, серия, четыре экземпляра и M:N-пары.

```sh
sqlite3 cleaning.db < database/schema.sql
sqlite3 cleaning.db < database/seed_data.sql
python tests/test_database.py
```

Скрипты запускаются один раз в новой БД. Пять SQLite-тестов в памяти проверяют DDL, данные, FK, CHECK, составные ключи, единственный активный экземпляр, каскадное удаление, сохранность истории и индексы. CI прошёл успешно.

[PR #35](https://github.com/darazalilova-cpu/cleaning-planner-srs/pull/35) содержит два коммита проектирования, self-review и разрешённые построчные обсуждения. После merge закрыты задачи #25–#28. [Полное описание](https://github.com/darazalilova-cpu/cleaning-planner-srs/blob/main/database/normalization.md).