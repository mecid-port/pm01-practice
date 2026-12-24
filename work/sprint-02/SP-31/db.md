# S2-02 — Пользователи, роли и привилегии PostgreSQL

**Вариант / код:** 3.1 / SP-31
**Компания:** ServicePro
**Объект:** s2_sp.work_orders

## Матрица ролей

| Операция | s2_reader | s2_editor |
|---|---|---|
| SELECT | Разрешено | Разрешено |
| INSERT | Запрещено | Разрешено |
| UPDATE | Запрещено | Разрешено |
| DELETE | Запрещено | Запрещено |

## Настройка

Файл настройки прав: [roles.sql](roles.sql).

Созданы две роли без LOGIN, паролей и административных прав.
Обеим ролям выдано право USAGE на схему s2_sp.
Права на таблицу назначены согласно матрице.

## Проверка

Проверка роли s2_reader:

```text
SELECT — получено 2 записи.
INSERT — permission denied.
UPDATE — permission denied.
DELETE — permission denied.
```

Проверка роли s2_editor:

```text
SELECT — получено 2 записи.
INSERT — INSERT 0 1.
UPDATE — UPDATE 1.
DELETE — permission denied.
```

Проверки выполнены через SET ROLE.
Тестовые изменения отменены командой ROLLBACK.
После отката в таблице осталось 2 исходные записи.

Файл roles.sql успешно применён при создании ролей.
Повторное применение roles.sql выполнено успешно, без ошибок.
Проверка через \dp s2_sp.work_orders подтвердила сохранение прав обеих ролей.

## Выполненные SQL-запросы

Проверка s2_reader:

```sql
SET ROLE s2_reader;
SELECT * FROM s2_sp.work_orders;

BEGIN;
INSERT INTO s2_sp.work_orders VALUES (3, 'SP-31', 'EQ-03', 'Ремонт', 'open');
ROLLBACK;

BEGIN;
UPDATE s2_sp.work_orders SET status = 'closed' WHERE id = 1;
ROLLBACK;

BEGIN;
DELETE FROM s2_sp.work_orders WHERE id = 1;
ROLLBACK;
```

Проверка s2_editor:

```sql
SET ROLE s2_editor;
SELECT * FROM s2_sp.work_orders;

BEGIN;
INSERT INTO s2_sp.work_orders VALUES (3, 'SP-31', 'EQ-03', 'Ремонт', 'open');
UPDATE s2_sp.work_orders SET status = 'closed' WHERE id = 3;
SELECT * FROM s2_sp.work_orders;
ROLLBACK;

BEGIN;
DELETE FROM s2_sp.work_orders WHERE id = 1;
ROLLBACK;

SELECT * FROM s2_sp.work_orders;
```

## API health

Команда: curl -i http://127.0.0.1:8080/api/health

Результат: HTTP/1.1 200 OK.
Статус сервиса: ok.
Подключение к БД: connected.

Ссылка на коммит будет добавлена в YouGile.