---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 2
subtitle: Настройка DNS-сервера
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

Приобретение практических навыков по установке и конфигурированию DNS-сервера, усвоение принципов работы системы доменных имён.

# Процесс выполнения лабораторной работы

## Отредактирован /etc/named.conf, перезапущена служба named и выполнен запрос dig @127.0.0.1 www.yandex.ru, вернувший NOERROR и три A-записи (77.88.55.88, 77.88.44.55, 5.255.255.77)

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## В интерактивном режиме nmcli для интерфейса eth0 задан DNS 127.0.0.1 и игнорирование авто-DNS, перезапущен NetworkManager и открыт сервис dns в firewalld (временно и постоянно)

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## В редакторе nano открыт файл /etc/named/rodvish.net с описанием прямой зоны rodvish.net (master/fz/rodvish.net) и обратной зоны 1.168.192.in-addr.arpa (master/rz/192.168.1), где пока запрещены обновления (allow-update { none; };

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Добавлена строка подключения /etc/named/rodvish.net в /etc/named.conf, дважды открывался файл зон для редактирования и созданы каталоги /var/named/master/fz и /var/named/master/rz.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Показано сохранение в nano файла прямой зоны /var/named/master/fz/rodvish.net с записями SOA, NS, A (192.168.1.1) для server и ns
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Показано редактирование в nano файла обратной зоны /var/named/master/rz/192.168.1 с записями SOA, NS, A и PTR (server.rodvish.net., ns.rodvish.net.)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Выделена последовательность команд для применения настроек: смена владельца named:named на /etc/named и /var/named, восстановление контекстов SELinux (restorecon), включение параметра SELinux named_write_master_zones и перезапуск named

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Выполнены проверки работы DNS командами dig ns.rodvish.net, host -l rodvish.net, host -a rodvish.net, host -t A rodvish.net и host -t PTR 192.168.1.1 — все записи разрешаются корректно
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Скопированы конфиги и файлы зон BIND в каталог провижионинга /vagrant/provision/server/dns/ и создан исполняемый скрипт dns.sh, автоматизирующий установку пакетов, копирование конфигов, настройку прав, SELinux, firewalld, DNS на eth0 и запуск named

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Показан фрагмент Vagrantfile в редакторе с настройкой приватной сети (192.168.1.1), блока virtualbox и подключением shell-провижионеров provision/server/dns.sh и provision/server/01-dummy.sh

![10](image/10.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и конфигурированию DNS-сервера, усвоили принципы работы системы доменных имён.
