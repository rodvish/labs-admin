---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 8
subtitle: Адресация IPv4 и IPv6. Туннелирование IPv6 поверх IPv4
author:
  - Вишняков Родион Сергеевич
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 25 ноября 2026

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

Изучение принципов маршрутизации в IPv4- и IPv6-сетях и принципов настройки сетевого оборудования.

# Процесс выполнения лабораторной работы

## Собранная топология сети в GNS3 (lab8: 3 маршрутизатора VyOS, 2 коммутатора, 2 узла VPCS), настройка IPv6-адресов на PC1-rodvish (1000::a/64) и PC2-rodvish (1002::a/64), а также первичная настройка маршрутизаторов (host-name, попытка удаления dhcp на eth0, commit, save).

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Настройка IPv4/IPv6-адресов и router-advert на интерфейсах gw-01, gw-02, gw-03, проверка появления MAC-адресов шлюзов (ROUTER LINK-LAYER) на PC1 и PC2 командой show ipv6, а также первичная трассировка с gw-01 (10.0.0.2 доступен, сети 20.0.0.0/8 недоступны).

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Настройка динамической маршрутизации IPv4 по протоколу RIP (set protocols rip network ...) на маршрутизаторах gw-01, gw-02, gw-03 и проверка маршрутов с gw-01 командами trace.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Создание туннеля 6in4 (tun0, encapsulation sit, адреса 1001::1/64 и 1001::2/64) и настройка статических маршрутов IPv6 (set protocols static route6 ...) на gw-01 и gw-02, а также проверка доступности (ping, trace) между PC1 и PC2.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Анализ трафика в Wireshark на участке msk-rodvish-gw-01 eth1 — msk-rodvish-gw-03 eth0 с фильтром icmpv6: отображаются служебные пакеты IPv6 (Multicast Listener Report Message v2, Neighbor Solicitation).

![5](image/5.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы изучили принципы маршрутизации в IPv4- и IPv6-сетях и принципы настройки сетевого оборудования.
