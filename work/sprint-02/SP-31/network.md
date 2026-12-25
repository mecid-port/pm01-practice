# S2-03 — VLAN и ACL

Вариант 3.1, SP-31.
Компания ServicePro, сервисный участок №1.

## Топология

Использованы маршрутизатор Cisco 1941 (R1),
коммутатор Cisco 2960 (SW1), сервер и три ПК.

| Устройство | IP-адрес | Шлюз |
|---|---|---|
| PC-ENG1 | 10.31.50.10 | 10.31.50.1 |
| PC-ENG2 | 10.31.50.11 | 10.31.50.1 |
| SRV | 10.31.60.10 | 10.31.60.1 |
| PC-GUEST | 10.31.70.10 | 10.31.70.1 |

Маска подсети: 255.255.255.0.

## Настройка

- VLAN 50 ENGINEERS — порты Fa0/3 и Fa0/5.
- VLAN 60 SERVERS — порт Fa0/7.
- Trunk SW1 Gi0/1 — R1 Gi0/0, VLAN 50 и 60.
- Маршрутизация между VLAN через R1.
- PC-GUEST подключён к R1 Gi0/1.

Настроены расширенные ACL:

```
ip access-list extended ENG_ACL
 permit tcp 10.31.50.0 0.0.0.255 host 10.31.60.10 eq 80
 deny ip 10.31.50.0 0.0.0.255 10.31.60.0 0.0.0.255
 permit ip any any

ip access-list extended GUEST_ACL
 deny ip 10.31.70.0 0.0.0.255 10.31.50.0 0.0.0.255
 deny ip 10.31.70.0 0.0.0.255 10.31.60.0 0.0.0.255
 permit ip any any

interface GigabitEthernet0/0.50
 ip access-group ENG_ACL in

interface GigabitEthernet0/1
 ip access-group GUEST_ACL in
```

## Проверки

| Источник | Назначение | Проверка | До ACL | После ACL |
|---|---|---|---|---|
| PC-ENG1 | SRV | Ping | 4/4 | 0/4 |
| PC-ENG1 | SRV | HTTP | Работает | Работает |
| PC-ENG1 | PC-ENG2 | Ping | 4/4 | 4/4 |
| PC-ENG2 | SRV | Ping | 4/4 | 0/4 |
| PC-ENG2 | SRV | HTTP | Работает | Работает |
| PC-ENG2 | PC-ENG1 | Ping | 4/4 | 4/4 |
| PC-GUEST | SRV | Ping | 4/4 | 0/4 |
| PC-GUEST | SRV | HTTP | Работает | Request Timeout |
| PC-GUEST | PC-ENG1 | Ping | 4/4 | 0/4 |
| PC-GUEST | PC-ENG2 | Ping | 4/4 | 0/4 |
| PC-GUEST | 10.31.70.1 | Ping | 4/4 | 4/4 |

Для PC-ENG1 при первом ping сервера потерян один пакет.
При повторной проверке получено 4 ответа из 4.

## Вывод команд show

Выполнены команды:

- show vlan brief
- show interfaces trunk
- show ip interface brief
- show ip route
- show access-lists
- show ip interface gigabitEthernet 0/0.50
- show ip interface gigabitEthernet 0/1

Фактический вывод команд и результаты проверок
приложены к заданию в YouGile в документе S2-03.docx.

## Вывод

Инженерам доступен HTTP-сервер и связь между собой.
Доступ гостя к серверу и компьютерам инженеров запрещён.
Собственный шлюз гостя доступен.

Проект сохранён в network.pkt.
