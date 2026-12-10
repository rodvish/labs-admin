---
## Front matter
title: "Отчёт по лабораторной работе 4"
subtitle: "Базовая настройка HTTP-сервера Apache"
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

Приобретение практических навыков по установке и базовому конфигурированию HTTP-сервера Apache.

# Выполнение лабораторной работы

Завершена установка пакетов httpd и модулей (mod_ssl, mod_http2, mod_lua, mod_fcgid), открыт сервис http в firewalld (временно и постоянно), включён автозапуск httpd и запущена служба

![1](image/1.jpg){ #fig:001 width=70% height=70% }

В редакторе nano открыт файл прямой зоны /var/named/master/fz/rodvish.net с обновлённым серийным номером SOA, динамической записью hostname (192.168.1.30) и статическими A-записями dhcp, ns, server, www на 192.168.1.1

![2](image/2.jpg){ #fig:002 width=70% height=70% }

В редакторе nano открыт файл обратной зоны /var/named/master/rz/192.168.1 с записями SOA, NS, PTR (server.rodvish.net., ns.rodvish.net., dhcp.rodvish.net., hostname.rodvish.net., www.rodvish.net.) и обновлённым серийным номером

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Остановлен named, отредактированы файлы прямой и обратной зон, удалены журналы .jnl, после опечатки named. успешно запущен named, в /etc/httpd/conf.d созданы пустые конфиги server.rodvish.net.conf и www.rodvish.net.conf.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

В nano заполнена конфигурация виртуального хоста <VirtualHost *:80> в www.rodvish.net.conf с DocumentRoot /var/www/html/www.rodvish.net, ServerName www.rodvish.net и путями к логам
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Созданы каталоги и тестовые index.html для server.rodvish.net и www.rodvish.net, назначен владелец apache:apache на /var/www, восстановлены контексты SELinux (restorecon) для /etc, /var/named и /var/www, перезапущен httpd

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Выполнены запросы curl [http://server.rodvish.net](http://server.rodvish.net) и curl [http://www.rodvish.net](http://www.rodvish.net) — оба виртуальных хоста отвечают корректными приветственными страницами

![7](image/7.jpg){ #fig:003 width=70% height=70% }

В редакторе nano показан скрипт провижионинга http.sh, который устанавливает группу Basic Web Server, копирует конфиги и контент, настраивает права, SELinux и firewalld, а также запускает httpd
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Показан фрагмент Vagrantfile с подключением shell-провижионера "server http" (provision/server/http.sh) следом за провижионерами "server dns" и "server dummy"

![9](image/9.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и базовому конфигурированию HTTP-сервера Apache.

# Контрольные вопросы

1. Через какой порт по умолчанию работает Apache?
По умолчанию по протоколу HTTP — через порт 80/TCP (а при настройке HTTPS/TLS — через порт 443/TCP).

2. Под каким пользователем запускается Apache и к какой группе относится этот пользователь?**
В семействах RHEL/Rocky Linux рабочий процесс `httpd` запускается от имени пользователя `apache` и входит в основную группу `apache` (в Debian/Ubuntu — пользователь и группа `www-data`).

3. Где располагаются лог-файлы веб-сервера? Что можно по ним отслеживать?
В Rocky Linux/RHEL основные логи находятся в `/var/log/httpd/` (по умолчанию `access_log` и `error_log`, а при настройке отдельных путей в виртуальных хостах — например, в `/var/log/httpd/` или `logs/...` относительно `ServerRoot` `/etc/httpd`, как в `logs/www.rodvish.net-access_log` и `logs/www.rodvish.net-error_log`). По логам доступа (`access_log`) отслеживают IP-адреса клиентов, запрошенные URL, методы HTTP, коды ответов (200, 404, 500) и трафик, а по логам ошибок (`error_log`) — сбои запуска, ошибки конфигурации, проблемы прав доступа и ошибки выполнения скриптов.

4. Где по умолчанию содержится контент веб-серверов?
В Rocky Linux/RHEL основной каталог контента по умолчанию — `/var/www/html/` (при использовании виртуальных хостов контент часто размещают в отдельных подкаталогах внутри него, например `/var/www/html/www.rodvish.net` и `/var/www/html/server.rodvish.net`).

5. Каким образом реализуется виртуальный хостинг? Что он даёт?
Реализуется с помощью блоков `<VirtualHost>` в конфигурации Apache (например, в `/etc/httpd/conf.d/*.conf`), где разделение трафика идёт по доменному имени (`ServerName` / `ServerAlias` — name-based virtual hosting), по IP-адресу или по порту, с указанием собственного `DocumentRoot` и логов для каждого сайта. Это позволяет размещать несколько сайтов или сервисов на одном сервере и одном IP-адресе, изолируя их настройки, каталоги и журналы, а также экономя ресурсы и IP-адреса.
