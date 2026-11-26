---
## Front matter
title: "Отчёт по лабораторной работе 5"
subtitle: "Адресация IPv4 и IPv6. Настройка DHCP"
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

Получение навыков настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6.

# Выполнение лабораторной работы

Собранная топология сети в GNS3 для выполнения лабораторной работы. На схеме представлены маршрутизатор `rodvish-gw-01`, коммутаторы `rodvish-sw-01`, `rodvish-sw-02`, `rodvish-sw-03` и подключенные к ним клиентские узлы (`PC1-rodvish`, `AlpineLinux-rodvish-02`, `AlpineLinux-rodvish-03`, `AlmaLinux-rodvish-02`, `AlmaLinux-rodvish-03`).

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Базовая настройка маршрутизатора VyOS (`rodvish-gw-01`). Выполнена смена имени хоста (`set system host-name`), доменного имени (`set system domain-name`) и создание нового пользователя `rodvish` с паролем для аутентификации.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Удаление стандартного пользователя `vyos` из системы в целях безопасности и настройка IPv4-адреса `10.0.0.1/24` на интерфейсе `eth0` маршрутизатора. Изменения применены командой `commit` и сохранены

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Настройка пула DHCPv4 на маршрутизаторе. Заданы параметры сети: подсеть `10.0.0.0/24`, домен `rodvish.net`, DNS-сервер и маршрутизатор по умолчанию `10.0.0.1`, а также диапазон выдаваемых адресов от `10.0.0.2` до `10.0.0.253`. Приведен вывод команд просмотра статистики и аренд DHCP-сервера, показывающий отсутствие активных аренд до подключения клиента.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Проверка работы DHCPv4 на клиентском устройстве `PC1-rodvish` (VPCS). Показан процесс получения IP-адреса `10.0.0.2/24` от DHCP-сервера, включая обмен сообщениями REQUEST и REPLY. Успешная связь со шлюзом `10.0.0.1` подтверждена командой `ping`.

![5](image/5.jpg){ #fig:001 width=70% height=70% }

 Логи службы DHCP маршрутизатора (kea-dhcp4). Сообщения `DHCPSRV_OPEN_SOCKET_FAIL` указывают на то, что служба пытается открыть сокеты на интерфейсах, которые не настроены или отключены (от `eth1` до `eth9`), что является нормальным поведением при конфигурации DHCP только на одном активном интерфейсе.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Перехват трафика с помощью Wireshark на канале между коммутатором `rodvish-sw-03` и маршрутизатором. Зафиксированы пакеты `Router Solicitation` по протоколу ICMPv6, отправленные клиентом для обнаружения маршрутизатора в сети.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Настройка IPv6-адресации и сервера DHCPv6 в режиме Stateless на маршрутизаторе. Интерфейсу `eth2` присвоен адрес `2001::1/64`. Для интерфейса `eth1` настроен Router Advertisement с префиксом `2000::/64` и создана конфигурация Stateless DHCPv6 для передачи клиентам настроек DNS-сервера (`2000::1`) и домена поиска (`rodvish.net`).

![8](image/8.jpg){ #fig:001 width=70% height=70% }

Проверка настроек Stateless DHCPv6 на клиенте `AlpineLinux-rodvish-02`. Узел автоматически сформировал IPv6-адрес `2000::...` на основе префикса маршрутизатора (SLAAC). Команда `ping 2000::1` подтверждает успешную связь со шлюзом. При попытке запустить DHCP-клиент (`udhcpc6`) вручную возникает ошибка `no IAADDR option`, что подтверждает работу сервера в режиме Stateless (адреса не выдаются).

![9](image/9.jpg){ #fig:001 width=70% height=70% }

 Попытка проверки Stateful DHCPv6 на узле `AlpineLinux-rodvish-03`. Клиент получил SLAAC-адрес `fe80::...` и успешно пингует шлюз `2001::1`. Однако при запуске `udhcpc6` снова возникает ошибка `no IAADDR option`. Это связано с ограничениями утилиты `udhcpc6` в Alpine Linux, которая не может корректно обработать выдачу IP-адреса в режиме Stateful.

![10](image/10.jpg){ #fig:001 width=70% height=70% }

 Ошибка получения IP-адреса на `AlpineLinux-rodvish-02` в режиме Stateful DHCPv6. Утилита `udhcpc6` зацикливается с ошибкой `no IAADDR option` из-за неспособности корректно обработать предложенный сервером адрес.

![11](image/11.jpg){ #fig:001 width=70% height=70% }

Пустая таблица выданных аренд (`show dhcpv6 server leases`) на маршрутизаторе. Это прямое следствие программного ограничения клиента `AlpineLinux` (ошибка `no IAADDR option`), отклоняющего предложенные сервером адрес

![12](image/12.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы получили навыки настройки службы DHCP на сетевом оборудовании для распределения адресов IPv4 и IPv6.


