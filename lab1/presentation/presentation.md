---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 1
subtitle: Подготовка лабораторного стенда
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

Целью данной работы является приобретение практических навыков установки Rocky Linux на виртуальную машину с помощью инструмента Vagrant.

# Процесс выполнения лабораторной работы

## Выведены конфигурации DNS-зон BIND (`rodvish.net` и обратная `1.168.192.in-addr.arpa`) с политикой обновления для `DHCP_UPDATER`, а также содержимое файлов прямой и обратной зон с записями `SOA`, `NS`, `A`, `PTR` и `MX`.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Проверен файл TSIG-ключа `/etc/named/keys/dhcp_updater.key`, запущена проверка конфига `named-checkconf` и показан конфигурационный файл `/etc/kea/kea-dhcp4.conf` с настройками подсети `192.168.1.0/24`, пула адресов `192.168.1.30–192.168.1.199`, интерфейса `eth1` и динамических обновлений DDNS.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Показана конфигурация службы `kea-dhcp-ddns` (`/etc/kea/kea-dhcp-ddns.conf`) с указанием локального адреса `127.0.0.1`, порта `53001`, подключением TSIG-ключей, настройками зон `forward-ddns` и `reverse-ddns` для `DHCP_UPDATER` и началом вывода файла `/etc/kea/tsig-keys.json`.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Показан ключ `DHCP_UPDATER` (`hmac-sha512`) в `/etc/kea/tsig-keys.json`, выполнена проверка синтаксиса конфигураций Kea командами `kea-dhcp4 -t` и `kea-dhcp-ddns -t`, а также начат просмотр статуса служб `named`, `kea-dhcp4` и `kea-dhcp-ddns`.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Продолжен вывод статуса служб: `named` активен, но в логах видны таймауты и ошибки при разрешении внешних имён; `kea-dhcp4` и `kea-dhcp-ddns` запущены и работают в штатном режиме.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Показан статус `kea-dhcp4` и более подробные логи `kea-dhcp-ddns` (запуск сокета управления, завершение проверки конфигурации и старт сервера DDNS).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Выведен файл аренд `/var/lib/kea/kea-leases4.csv` (пока только строка заголовков столбцов), последние 10 записей журнала `kea-dhcp-ddns` через `journalctl` и выполнены два запроса `dig` к `192.168.1.1` (прямой для `hostname.rodvish.net` и обратный для `192.168.1.30`).

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## На клиентском хосте активирован сетевой интерфейс `eth1` (`nmcli connection up eth1`) и проверены его параметры через `ip a show eth1` — интерфейс в состоянии `UP`, ему назначен IP-адрес `192.168.1.2/24`.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }


# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки установки Rocky Linux на виртуальную машину с помощью инструмента Vagrant.
