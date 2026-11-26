---
## Front matter
title: "Отчёт по лабораторной работе 7"
subtitle: "Адресация IPv4 и IPv6. Настройка маршрутизации по протоколу OSPF"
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

Изучение принципов маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.

# Выполнение лабораторной работы

Топология сети в GNS3 (lab-7) и настройка динамической маршрутизации OSPFv2 (router ospf, network ... area 0.0.0.0) на всех четырёх маршрутизаторах (msk-rodvish-gw-01 — 04) с сохранением конфигурации (write memory).

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Проверка работы и отказоустойчивости OSPFv2: просмотр соседей (show ip ospf neighbor) и маршрутов (show ip ospf route) на gw-01, имитация обрыва и восстановления канала (shutdown / no shutdown на eth1 у gw-04), а также проверка ping/trace с PC1 до PC2 (10.0.11.10) с перестройкой маршрута через gw-02 и возвратом обратно.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Настройка OSPFv3 (router ospf6, router-id, ipv6 ospf6 area 0) на всех четырёх маршрутизаторах, проверка таблиц show ipv6 ospf6 neighbor и show ipv6 ospf6 route на gw-01, а также тестирование отказоустойчивости (shutdown/no shutdown на eth0 у gw-02) и проверка ping/trace по IPv6 до 2001:11::a.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Анализ перехваченного трафика OSPF в двух окнах Wireshark (фильтр ospf на участках sw-01 — gw-01 и gw-03 — sw-02): видны пакеты Hello Packet, рассылаемые на мультикаст-адреса 224.0.0.5 (OSPFv2) и ff02::5 (OSPFv3).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Самостоятельное задание (7.3.2): отключение RIP/RIPng, настройка OSPFv2 и OSPFv3 на msk-rodvish-gw-01 и msk-rodvish-gw-02, а также проверка таблиц соседей и маршрутизации (show ip ospf neighbor/route, show ipv6 ospf6 neighbor/route) на gw-01.

![5](image/5.jpg){ #fig:001 width=70% height=70% }

Самостоятельное задание (7.3.2): настройка OSPFv2 (сети 10.10.1.8/30, 10.10.1.32/30) и OSPFv3 (router-id 4.4.4.4, area 0 на eth0 и eth1) на маршрутизаторе msk-rodvish-gw-04.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Самостоятельное задание (7.3.2): настройка OSPFv2 (сети 10.10.1.4/30, 10.10.1.16/30) и OSPFv3 (router-id 3.3.3.3, area 0 на eth0 и eth1) на маршрутизаторе msk-rodvish-gw-03.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Самостоятельное задание (7.3.2): итоговая проверка связности с PC1-rodvish до PC2 — успешная трассировка по IPv4 (trace 10.10.1.70 -P 6 через gw-03), а также ping и trace по IPv6 (2001:db8:1:6::a через gw-04).

![8](image/8.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы изучили принципы маршрутизации по протоколу OSPF в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.


