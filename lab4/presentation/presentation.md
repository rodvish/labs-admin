---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 4
subtitle: Базовая настройка HTTP-сервера Apache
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

Приобретение практических навыков по установке и базовому конфигурированию HTTP-сервера Apache.

# Процесс выполнения лабораторной работы

## Завершена установка пакетов httpd и модулей (mod_ssl, mod_http2, mod_lua, mod_fcgid), открыт сервис http в firewalld (временно и постоянно), включён автозапуск httpd и запущена служба

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## В редакторе nano открыт файл прямой зоны /var/named/master/fz/rodvish.net с обновлённым серийным номером SOA, динамической записью hostname (192.168.1.30) и статическими A-записями dhcp, ns, server, www на 192.168.1.1

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## В редакторе nano открыт файл обратной зоны /var/named/master/rz/192.168.1 с записями SOA, NS, PTR (server.rodvish.net., ns.rodvish.net., dhcp.rodvish.net., hostname.rodvish.net., www.rodvish.net.) и обновлённым серийным номером

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Остановлен named, отредактированы файлы прямой и обратной зон, удалены журналы .jnl, после опечатки named. успешно запущен named, в /etc/httpd/conf.d созданы пустые конфиги server.rodvish.net.conf и www.rodvish.net.conf.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## В nano заполнена конфигурация виртуального хоста <VirtualHost *:80> в www.rodvish.net.conf с DocumentRoot /var/www/html/www.rodvish.net, ServerName www.rodvish.net и путями к логам
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Созданы каталоги и тестовые index.html для server.rodvish.net и www.rodvish.net, назначен владелец apache:apache на /var/www, восстановлены контексты SELinux (restorecon) для /etc, /var/named и /var/www, перезапущен httpd

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Выполнены запросы curl [http://server.rodvish.net](http://server.rodvish.net) и curl [http://www.rodvish.net](http://www.rodvish.net) — оба виртуальных хоста отвечают корректными приветственными страницами

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## В редакторе nano показан скрипт провижионинга http.sh, который устанавливает группу Basic Web Server, копирует конфиги и контент, настраивает права, SELinux и firewalld, а также запускает httpd
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Показан фрагмент Vagrantfile с подключением shell-провижионера "server http" (provision/server/http.sh) следом за провижионерами "server dns" и "server dummy"

![9](image/9.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и базовому конфигурированию HTTP-сервера Apache.
