---
## Front matter
title: "Отчёт по лабораторной работе 15"
subtitle: "Настройка сетевого журналирования"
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

Получение навыков по работе с журналами системных событий.

# Выполнение лабораторной работы

Настройка сервера rsyslog для приёма удалённых журналов по протоколу TCP. В каталоге /etc/rsyslog.d создан файл netlog-server.conf с загрузкой модуля imtcp и прослушиванием порта 514, перезапущена служба rsyslog и выполнен просмотр открытых TCP-портов командой lsof | grep TCP.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Настройка службы rsyslog на клиентской ВМ. Выполнен переход под root в каталог /etc/rsyslog.d, создан файл netlog-client.conf, добавлены параметры конфигурации и перезапущена служба rsyslog.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Просмотр системного журнала и подготовка к установке lnav на сервере. Выведены последние 20 строк файла /var/log/messages командой tail -n 20; после сообщения об отсутствии пакета lnav в стандартных репозиториях выполнена установка репозитория epel-release.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Анализ системного журнала с помощью утилиты lnav. Показана панель подробного разбора записи из /var/log/messages (syslog_log) с автоматическим выделением полей сообщения (log_hostname, log_syslog_tag, log_procname, log_pid и параметров события).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Использование режима фильтрации и SQL-запросов в lnav. Отображён интерфейс утилиты с открытой справкой Query Help и примерами SQL-запросов к таблице syslog_log для поиска и обработки записей журнала.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Создание скрипта автоматизации Vagrant для сервера. Файл netlog-server.conf скопирован в /vagrant/provision/server/netlog/etc/rsyslog.d, создан и сделан исполняемым (chmod +x) скрипт /vagrant/provision/server/netlog.sh, выполняющий копирование конфигурации, восстановление контекстов SELinux, открытие порта 514/tcp в firewalld и перезапуск rsyslog.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Внесение изменений в Vagrantfile на хост-машине. В секции виртуальных машин server и client добавлены блоки provision, подключающие скрипты provision/server/netlog.sh и provision/client/netlog.sh

![7](image/7.jpg){ #fig:003 width=70% height=70% }

# Вывод

Мы получили навыки по работе с журналами системных событий.

# Контрольные вопросы

1. Какой модуль rsyslog вы должны использовать для приёма сообщений от journald?
Модуль imjournal (подключается директивой $ModLoad imjournal или module(load="imjournal")). Он считывает сообщения непосредственно из журнала systemd-journald.
2. Как называется устаревший модуль, который можно использовать для включения приёма сообщений журнала в rsyslog?
Модуль imuxsock — он отвечает за приём локальных системных сообщений через сокет Unix (например, /run/systemd/journal/syslog).
3. Чтобы убедиться, что устаревший метод приёма сообщений из journald в rsyslog не используется, какой дополнительный параметр следует использовать?
В файле /etc/rsyslog.conf необходимо указать параметр $OmitLocalLogging on (в новом синтаксисе конфигурации — SysSock.Use="off" в параметрах модуля imuxsock). Это отключает приём сообщений через локальный сокет, оставляя работу только через imjournal.
4. В каком конфигурационном файле содержатся настройки, которые позволяют вам настраивать работу журнала?
В файле /etc/systemd/journald.conf (дополнительные файлы переопределения также могут располагаться в каталоге /etc/systemd/journald.conf.d/).
5. Каким параметром управляется пересылка сообщений из journald в rsyslog?
Параметром ForwardToSyslog в файле /etc/systemd/journald.conf (принимает значения yes или no).
6. Какой модуль rsyslog вы можете использовать для включения сообщений из файла журнала, не созданного rsyslog?
Модуль imfile — он позволяет считывать произвольные текстовые лог-файлы сторонних приложений и передавать их содержимое в rsyslog.
7. Какой модуль rsyslog вам нужно использовать для пересылки сообщений в базу данных MariaDB?
Модуль ommysql (для его работы требуется установленный пакет rsyslog-mysql).
8. Какие две строки вам нужно включить в rsyslog.conf, чтобы позволить текущему журнальному серверу получать сообщения через TCP?
В классическом синтаксисе (используемом в лабораторной работе) необходимо добавить строки:
$ModLoad imtcp
$InputTCPServerRun 514

(В современном синтаксисе RainerScript им соответствуют строки module(load="imtcp") и input(type="imtcp" port="514").)
9. Как настроить локальный брандмауэр, чтобы разрешить приём сообщений журнала через порт TCP 514?
Необходимо добавить разрешающее правило для порта 514/tcp в постоянную конфигурацию firewalld и применить изменения:
firewall-cmd --add-port=514/tcp --permanent
firewall-cmd --reload


