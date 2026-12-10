---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 3
subtitle: Настройка DHCP-сервера
author:
  - Вишняков Родион Сергеевич
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 10 декабря 2026

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: Madrid
---

# Цели и задачи работы

## Цель лабораторной работы

Приобретение практических навыков по установке и конфигурированию DHCP-сервера.

# Процесс выполнения лабораторной работы

## Вход под root (sudo -i) и запуск установки пакета kea вместе с зависимостями (kea-libs, libpq, log4cplus, mariadb-connector-c и др.) через dnf

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Запись конфигурации /etc/kea/kea-dhcp4.conf (интерфейс eth1, подсеть 192.168.1.0/24, пул 192.168.1.30–192.168.1.199, шлюз и DNS 192.168.1.1, домен rodvish.net) и проверка конфига командой kea-dhcp4 -t

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Редактирование в nano файла прямой зоны /var/named/master/fz/rodvish.net с добавлением A-записи dhcp (192.168.1.1) и обновлением серийного номера SOA;

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Редактирование в nano файла обратной зоны /var/named/master/rz/192.168.1 с добавлением PTR-записи dhcp.rodvish.net. и обновлением серийного номера SOA.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Обновление конфигурации systemd, включение автозапуска kea-dhcp4.service, перезапуск named и проверка доступности dhcp.rodvish.net командой ping (4 пакета получено, 0% потерь)
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Открытие службы dhcp в firewalld (временно и постоянно), восстановление контекстов SELinux (restorecon) для /etc, /var/named и /var/lib/kea/, запуск kea-dhcp4.service и просмотр его статуса

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Просмотр скрипта провижионинга 01-routing.sh для клиента, задающего шлюз 192.168.1.1 на System eth1 и отключающего маршруты по умолчанию на eth0

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Выполнение vagrant reload client --provision в PowerShell (при выполнении 01-routing.sh появилась ошибка unknown connection 'System eth1', но eth0 переподключился) и попытка входа по SSH на server с опечаткой в введённой команде
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Подключение по SSH под vagrant, переход в root (sudo -i), создание каталога /etc/named/keys, генерация TSIG-ключа DHCP_UPDATER (HMAC-SHA512), выдача прав ## named:named и подключение файла ключа в /etc/named.conf

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Редактирование в nano файла /etc/kea/kea-dhcp-ddns.conf с настройкой прослушивания 127.0.0.1:53001, подключением /etc/kea/tsig-keys.json и указанием зон forward-ddns (rodvish.net.) и reverse-ddns (1.168.192.in-addr.arpa.) с ключом DHCP_UPDATER

![10](image/10.jpg){ #fig:001 width=70% height=70% }

## Назначены владелец kea:kea и права 640 на /etc/kea/tsig-keys.json, проверен конфиг kea-dhcp-ddns (ошибок нет), перезапущена служба kea-dhcp-ddns.service и проверен её статус (active (running))

![11](image/11.jpg){ #fig:001 width=70% height=70% }

## В редакторе nano открыт файл /etc/kea/kea-dhcp4.conf с настройками интерфейса eth1, файла аренд /var/lib/kea/kea-leases4.csv, включённых обновлений DDNS и подсети 192.168.1.0/24

![12](image/12.jpg){ #fig:001 width=70% height=70% }

## Выведен статус службы kea-dhcp4.service — сервис запущен (active (running)) и работает в штатном режиме

![13](image/13.jpg){ #fig:001 width=70% height=70% }

## Остановлен kea-dhcp4, удалён файл аренд /var/lib/kea/kea-leases4.csv, снова запущен kea-dhcp4, просмотрены логи kea-dhcp-ddns (видно успешное добавление прямых и обратных DNS-записей для hostname.rodvish.net. с IP 192.168.1.30), проверен запрос dig (вернул 192.168.1.30) и показан журнал зоны rodvish.net.jnl в /var/named/master/fz/

![14](image/14.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и конфигурированию DHCP-сервера.
