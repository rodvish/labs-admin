---
## Front matter
title: "Отчёт по лабораторной работе 3"
subtitle: "Настройка DHCP-сервера"
author: "Вишняков Родион Сергеевич"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Приобретение практических навыков по установке и конфигурированию DHCP-сервера.

# Выполнение лабораторной работы

Вход под root (sudo -i) и запуск установки пакета kea вместе с зависимостями (kea-libs, libpq, log4cplus, mariadb-connector-c и др.) через dnf

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Запись конфигурации /etc/kea/kea-dhcp4.conf (интерфейс eth1, подсеть 192.168.1.0/24, пул 192.168.1.30–192.168.1.199, шлюз и DNS 192.168.1.1, домен rodvish.net) и проверка конфига командой kea-dhcp4 -t

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Редактирование в nano файла прямой зоны /var/named/master/fz/rodvish.net с добавлением A-записи dhcp (192.168.1.1) и обновлением серийного номера SOA;

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Редактирование в nano файла обратной зоны /var/named/master/rz/192.168.1 с добавлением PTR-записи dhcp.rodvish.net. и обновлением серийного номера SOA.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Обновление конфигурации systemd, включение автозапуска kea-dhcp4.service, перезапуск named и проверка доступности dhcp.rodvish.net командой ping (4 пакета получено, 0% потерь)
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Открытие службы dhcp в firewalld (временно и постоянно), восстановление контекстов SELinux (restorecon) для /etc, /var/named и /var/lib/kea/, запуск kea-dhcp4.service и просмотр его статуса

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Просмотр скрипта провижионинга 01-routing.sh для клиента, задающего шлюз 192.168.1.1 на System eth1 и отключающего маршруты по умолчанию на eth0

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Выполнение vagrant reload client --provision в PowerShell (при выполнении 01-routing.sh появилась ошибка unknown connection 'System eth1', но eth0 переподключился) и попытка входа по SSH на server с опечаткой в введённой команде
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Подключение по SSH под vagrant, переход в root (sudo -i), создание каталога /etc/named/keys, генерация TSIG-ключа DHCP_UPDATER (HMAC-SHA512), выдача прав named:named и подключение файла ключа в /etc/named.conf

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Редактирование в nano файла /etc/kea/kea-dhcp-ddns.conf с настройкой прослушивания 127.0.0.1:53001, подключением /etc/kea/tsig-keys.json и указанием зон forward-ddns (rodvish.net.) и reverse-ddns (1.168.192.in-addr.arpa.) с ключом DHCP_UPDATER

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Назначены владелец kea:kea и права 640 на /etc/kea/tsig-keys.json, проверен конфиг kea-dhcp-ddns (ошибок нет), перезапущена служба kea-dhcp-ddns.service и проверен её статус (active (running))

![11](image/11.jpg){ #fig:001 width=70% height=70% }

В редакторе nano открыт файл /etc/kea/kea-dhcp4.conf с настройками интерфейса eth1, файла аренд /var/lib/kea/kea-leases4.csv, включённых обновлений DDNS и подсети 192.168.1.0/24

![12](image/12.jpg){ #fig:001 width=70% height=70% }

Выведен статус службы kea-dhcp4.service — сервис запущен (active (running)) и работает в штатном режиме

![13](image/13.jpg){ #fig:001 width=70% height=70% }

Остановлен kea-dhcp4, удалён файл аренд /var/lib/kea/kea-leases4.csv, снова запущен kea-dhcp4, просмотрены логи kea-dhcp-ddns (видно успешное добавление прямых и обратных DNS-записей для hostname.rodvish.net. с IP 192.168.1.30), проверен запрос dig (вернул 192.168.1.30) и показан журнал зоны rodvish.net.jnl в /var/named/master/fz/

![14](image/14.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и конфигурированию DHCP-сервера.

# Контрольные вопросы

1. В каких файлах хранятся настройки сетевых подключений?
В современных системах на базе RHEL/Rocky Linux (с NetworkManager) профили подключений хранятся в каталоге /etc/NetworkManager/system-connections/ (в формате .nmconnection), а в более ранних версиях — в /etc/sysconfig/network-scripts/ifcfg-*. Также при настройке резолвера и имён используются /etc/resolv.conf и /etc/hosts.

2. За что отвечает протокол DHCP?
Протокол DHCP отвечает за автоматическую настройку сетевых параметров узлов: выдачу IP-адресов и масок подсети, адресов шлюзов по умолчанию, DNS-серверов, доменных имён поиска и других сетевых опций на ограниченный срок аренды.

3. Поясните принцип работы протокола DHCP. Какими сообщениями обмениваются клиент и сервер, используя протокол DHCP?
Клиент без настроенного IP-адреса рассылает широковещательный запрос на поиск сервера, получает предложение аренды от сервера, запрашивает выбранный адрес и получает подтверждение с сетевыми параметрами (в процессе аренды клиент также может продлевать её или освобождать адрес). Основные сообщения: DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK (а также DHCPNAK, DHCPDECLINE, DHCPRELEASE, DHCPINFORM).

4. В каких файлах обычно находятся настройки DHCP-сервера? За что отвечает каждый из файлов?
При использовании ISC Kea в Rocky Linux: /etc/kea/kea-dhcp4.conf — настройки сервера DHCPv4 (интерфейсы, подсети, пулы адресов, опции, база аренд, параметры DDNS); /etc/kea/kea-dhcp-ddns.conf — настройки службы динамического обновления DNS; отдельный файл ключей (например, /etc/kea/tsig-keys.json) — секретные ключи TSIG для аутентификации обновлений в DNS. (В классическом dhcpd использовались /etc/dhcp/dhcpd.conf и база аренд /var/lib/dhcpd/dhcpd.leases.)

5. Что такое DDNS? Для чего применяется DDNS?
DDNS (Dynamic DNS) — механизм автоматического обновления записей в DNS-зонах при изменении сетевых настроек клиентов. Применяется для того, чтобы узлам, получающим IP-адреса динамически по DHCP, автоматически сопоставлялись актуальные доменные имена (прямые и обратные записи) без ручного редактирования зон.

6. Какую информацию можно получить, используя утилиту ifconfig? Приведите примеры с использованием различных опций.
Утилита ifconfig (из пакета net-tools, в современных дистрибутивах часто заменяется на ip) показывает сетевые интерфейсы, их состояние (UP/RUNNING), MAC-адреса, IPv4/IPv6-адреса, маски, MTU и счётчики принятых/переданных пакетов и ошибок. Примеры:

    ifconfig — вывести состояние всех активных интерфейсов;

    ifconfig -a — вывести все интерфейсы, включая отключённые;

    ifconfig eth0 — вывести информацию по конкретному интерфейсу eth0;

    ifconfig eth0 up / ifconfig eth0 down — включить или выключить интерфейс eth0.

7. Какую информацию можно получить, используя утилиту ping? Приведите примеры с использованием различных опций.
Утилита ping проверяет сетевую связность и доступность узла по ICMP, показывает время отклика (rtt), TTL пакетов, процент потерь и сводную статистику. Примеры:

    ping 192.168.1.1 — непрерывно проверять доступность узла по IP или доменному имени;

    ping -c 4 dhcp.rodvish.net — отправить ровно 4 пакета и завершить работу;

    ping -i 0.5 192.168.1.1 — задать интервал отправки пакетов 0,5 секунды;

    ping -s 1024 192.168.1.1 — изменить размер полезной нагрузки пакета до 1024 байт.
