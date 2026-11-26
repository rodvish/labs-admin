---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 15
subtitle: Настройка сетевого журналирования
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

Получение навыков по работе с журналами системных событий.

# Процесс выполнения лабораторной работы

## Настройка сервера rsyslog для приёма удалённых журналов по протоколу TCP. В каталоге /etc/rsyslog.d создан файл netlog-server.conf с загрузкой модуля imtcp и прослушиванием порта 514, перезапущена служба rsyslog и выполнен просмотр открытых TCP-портов командой lsof | grep TCP.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Настройка службы rsyslog на клиентской ВМ. Выполнен переход под root в каталог /etc/rsyslog.d, создан файл netlog-client.conf, добавлены параметры конфигурации и перезапущена служба rsyslog.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Просмотр системного журнала и подготовка к установке lnav на сервере. Выведены последние 20 строк файла /var/log/messages командой tail -n 20; после сообщения об отсутствии пакета lnav в стандартных репозиториях выполнена установка репозитория epel-release.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Анализ системного журнала с помощью утилиты lnav. Показана панель подробного разбора записи из /var/log/messages (syslog_log) с автоматическим выделением полей сообщения (log_hostname, log_syslog_tag, log_procname, log_pid и параметров события).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Использование режима фильтрации и SQL-запросов в lnav. Отображён интерфейс утилиты с открытой справкой Query Help и примерами SQL-запросов к таблице syslog_log для поиска и обработки записей журнала.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Создание скрипта автоматизации Vagrant для сервера. Файл netlog-server.conf скопирован в /vagrant/provision/server/netlog/etc/rsyslog.d, создан и сделан исполняемым (chmod +x) скрипт /vagrant/provision/server/netlog.sh, выполняющий копирование конфигурации, восстановление контекстов SELinux, открытие порта 514/tcp в firewalld и перезапуск rsyslog.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Внесение изменений в Vagrantfile на хост-машине. В секции виртуальных машин server и client добавлены блоки provision, подключающие скрипты provision/server/netlog.sh и provision/client/netlog.sh

![7](image/7.jpg){ #fig:003 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы получили навыки по работе с журналами системных событий.
