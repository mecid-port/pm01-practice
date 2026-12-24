# S2-01 — Linux и ACL

Вариант: 3.1
Компания: ServicePro
Подразделение: Сервисный участок №1
Код: SP-31

## Ресурс

Путь: /opt/pm01-s2/status.txt
Содержимое: unit=SP-31
Владелец: root
Группа: demo_readers

Права каталога: 750
Права файла: 640

## Матрица доступа

Этап: после настройки обычных прав,
до выдачи временного ACL.

| Пользователь | Чтение | Запись |
|---|---|---|
| root | Да | Да |
| demo_reader | Да | Нет |
| demo_guest | Нет | Нет |

## Проверка обычных прав

Команда:
sudo -u demo_reader cat /opt/pm01-s2/status.txt

Результат: unit=SP-31

Команда:
sudo -u demo_reader test -w /opt/pm01-s2/status.txt
echo $?

Результат: 1 (запись запрещена).

Команда:
sudo -u demo_guest cat /opt/pm01-s2/status.txt

Результат: Permission denied.

## Выдача ACL

sudo setfacl -m u:demo_guest:r-- /opt/pm01-s2/status.txt
sudo setfacl -m u:demo_guest:--x /opt/pm01-s2

Проверка:
sudo -u demo_guest cat /opt/pm01-s2/status.txt

Результат: unit=SP-31

Проверка getfacl:
user:demo_guest:r--
mask::r--

Гость временно получил право чтения,
но не записи.

## Отзыв ACL

sudo setfacl -x u:demo_guest /opt/pm01-s2/status.txt
sudo setfacl -x u:demo_guest /opt/pm01-s2

Повторная проверка:
sudo -u demo_guest cat /opt/pm01-s2/status.txt

Результат: Permission denied.

## Итог

Настроены обычные права доступа Linux.
Проверены разрешённые и запрещённые действия.
Временный ACL успешно выдан и отозван.

## Проверка Bash-скрипта

Скрипт: check-service.sh

Проверка синтаксиса: bash -n check-service.sh
Результат: код 0.

Запуск 1: http://127.0.0.1:8080/api/health
Результат: SP-31: сервис работает, HTTP 200
Код завершения: 0.

Запуск 2: http://127.0.0.1:8080/demo-missing-page.html
Результат: SP-31: ошибка сервиса, HTTP 404
Код завершения: 1.

## Проверка прав редактора

Группе demo_editors выданы права rw- на файл
status.txt и --x на каталог /opt/pm01-s2.

Чтение файла: unit=SP-31.
Проверка права записи: код 0 (разрешено).

## Матрица прав доступа после выдачи ACL

| Пользователь | До временного ACL | После выдачи ACL гостю | После отзыва ACL |
|---|---|---|---|
| demo_reader | Чтение | Чтение | Чтение |
| demo_editor | Чтение и запись | Чтение и запись | Чтение и запись |
| demo_guest | Нет доступа | Чтение | Нет доступа |

Временный ACL гостя успешно отозван.
Права группы demo_editors сохранены.