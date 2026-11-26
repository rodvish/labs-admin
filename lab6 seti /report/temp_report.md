---
## Front matter
title: "Отчёт по лабораторной работе 6"
subtitle: "Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу RIP"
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

Изучение принципов маршрутизации по протоколу RIP в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.

# Выполнение лабораторной работы

Собранная топология сети в GNS3 (4 маршрутизатора FRR, 2 коммутатора, 2 узла VPCS) и запущенные окна захвата трафика Wireshark на участках sw-01 — gw-01 и gw-03 — sw-02.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Настройка IPv4-адресов и шлюзов по умолчанию на клиентских узлах PC1-rodvish (10.0.10.10/24) и PC2-rodvish (10.0.11.10/24), сохранение конфигурации и проверка командой show ip.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Назначение имён хостов и IPv4-адресов на интерфейсах всех четырёх маршрутизаторов (msk-rodvish-gw-01 — 04), сохранение (write memory) и проверка текущей конфигурации (show running-config).

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Настройка IPv6-адресов на PC1-rodvish (2001:10::a/64) и PC2-rodvish (2001:11::a/64), сохранение и проверка командой show ipv6.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

 Включение маршрутизации IPv6 (ipv6 forwarding), настройка IPv6-адресов и объявлений маршрутизатора (RA) на интерфейсах всех четырёх маршрутизаторов, проверка через show running-config.

![5](image/5.jpg){ #fig:001 width=70% height=70% }

 Настройка динамической маршрутизации RIPv2 (router rip, version 2) с указанием активных интерфейсов на всех четырёх маршрутизаторах и сохранение конфигурации.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Проверка работы RIPv2 на msk-rodvish-gw-01 командами show ip route rip, show ip rip и show ip rip status: видны изученные удалённые сети (10.0.2.0/24, 10.0.3.0/24, 10.0.11.0/24), их метрики и таймеры обновлений.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Проверка связности и трассировка маршрута от PC1 до PC2 (ping 10.0.11.10, trace 10.0.11.10 -P 6 — пакет идёт через gw-02), а также просмотр состояния RIP на gw-01 и управление интерфейсом eth0 на gw-02.

![8](image/8.jpg){ #fig:001 width=70% height=70% }

Анализ перехваченного трафика RIPv2 в Wireshark (фильтр rip): видны пакеты Request и Response, рассылаемые на мультикаст-адрес 224.0.0.9 (UDP-порт 520), а также повторная проверка ping/trace после восстановления интерфейса на gw-02.

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Включение протокола RIPng для IPv6 на всех четырёх маршрутизаторах, проверка таблицы маршрутизации show ipv6 ripng на gw-01 и успешная проверка связи по IPv6 с PC1 до PC2 (ping 2001:11::a, trace 2001:11::a через gw-04).

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Тестирование отказоустойчивости RIPng: отключение интерфейса eth0 на msk-rodvish-gw-02 (shutdown), проверка таблицы и метрик show ipv6 ripng на gw-01, а также успешная проверка связи (ping 2001:11::a) и трассировки (trace 2001:11::a) от PC1 до PC2 через gw-04.

![11](image/11.jpg){ #fig:001 width=70% height=70% }

Анализ перехваченного трафика RIPng в Wireshark (фильтр ripng): видны пакеты Command Response, отправляемые на мультикаст-адрес ff02::9 (UDP-порт 521), а также включение интерфейса eth0 обратно (no shutdown) на gw-02 и повторная проверка ping/trace по IPv6.

![12](image/12.jpg){ #fig:001 width=70% height=70% }

Самостоятельное задание (6.3.2): собранная топология в GNS3 и настройка двойного стека (IPv4 и IPv6) на узлах PC1-rodvish (10.10.1.100/27, 2001:db8:1:1::a/64) и PC2-rodvish (10.10.1.70/28, 2001:db8:1:6::a/64) с проверкой show ip и show ipv6.

![13](image/13.jpg){ #fig:001 width=70% height=70% }

Полная настройка всех четырёх маршрутизаторов (msk-rodvish-gw-01 — 04) для самостоятельного задания: назначение IPv4/IPv6-адресов на интерфейсах, включение ipv6 forwarding, запуск протоколов RIPv2 и RIPng и сохранение конфигурации (write memory).

![14](image/14.jpg){ #fig:001 width=70% height=70% }

Проверка работы самостоятельного задания: вывод таблиц маршрутизации show ip route rip и show ipv6 route ripng на gw-01, а также успешная проверка связности (ping) и трассировки (trace) от PC1 до PC2 по IPv4 (10.10.1.70) и IPv6 (2001:db8:1:6::a) через gw-03.

![15](image/15.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы изучили принципы маршрутизации по протоколу RIP в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования


