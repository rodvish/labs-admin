---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 6
subtitle: Установка и настройка системы управления базами данных MariaDB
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

Приобретение практических навыков по установке и конфигурированию системы управления базами данных на примере программного обеспечения MariaDB.

# Процесс выполнения лабораторной работы

## Подключение по SSH к server, переход в root (sudo -i) и запуск установки пакетов mariadb и mariadb-server из репозитория appstream

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Вывод содержимого конфигурационных файлов из /etc/my.cnf.d/*.cnf (секции [mariadb], [client], [client-mariadb], [server], [mysqld], [galera])

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Просмотр главного конфига /etc/my.cnf (подключающего /etc/my.cnf.d) и списка файлов в каталоге /etc/my.cnf.d/

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Запуск службы mariadb, включение автозапуска, проверка прослушивания порта 3306 (ss -tulpen) процессом mariadbd и вывод systemctl status mariadb (active (running))

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Вход в клиент mysql -u root -p и выполнение SHOW DATABASES; (отображаются системные базы information_schema, mysql, performance_schema, sys).
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Вывод status в клиенте MariaDB — показаны версия 10.11.18-MariaDB, подключение по сокету /var/lib/mysql/mysql.sock и кодировки (latin1 для сервера/БД, utf8mb3 для клиента/соединения)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Редактирование в nano файла utf8.cnf с заданием кодировки utf8 для секций [client] (default-character-set) и [mysqld] (character-set-server)

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Повторная проверка status в MariaDB — кодировки сервера, БД, клиента и соединения отображаются как utf8mb3
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Создание БД addressbook (utf8 / utf8_general_ci), таблицы city, вставка трёх записей с кириллицей (Иванов, Петров, Сидоров) и вывод содержимого через SELECT * FROM city;

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Создание пользователя rodvish@'%', выдача ему прав SELECT, INSERT, UPDATE, DELETE на addressbook.*, применение привилегий (FLUSH PRIVILEGES;) и вывод структуры таблицы DESCRIBE city;

![10](image/10.jpg){ #fig:001 width=70% height=70% }

## Вывод списка баз через mysqlshow -u root -p (включая addressbook) и ошибка Access denied при попытке подключиться от имени rodvish без пароля (using password: NO)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

## Создание каталога /var/backup, снятие дампа addressbook в .sql и сжатый .sql.gz, проверка вариантов подстановки date (с ошибками синтаксиса в первой попытке) и восстановление БД из .sql и .sql.gz

![12](image/12.jpg){ #fig:001 width=70% height=70% }

## Создание каталогов в /vagrant/provision/server/mysql/, копирование utf8.cnf и файлов из /var/backup/, создание и выдача прав на выполнение (chmod +x) скрипту mysql.sh

![13](image/13.jpg){ #fig:001 width=70% height=70% }

## Содержимое скрипта mysql.sh в nano: перезапуск named, установка mariadb и mariadb-server, копирование конфигов и бэкапа, запуск службы, первичная настройка безопасности (mysql_secure_installation) при первом запуске и создание/заполнение БД addressbook

![14](image/14.jpg){ #fig:001 width=70% height=70% }

## Фрагмент Vagrantfile с добавлением shell-провижионера "server mysql" (provision/server/mysql.sh) перед "server http"

![15](image/15.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и конфигурированию системы управления базами данных на примере программного обеспечения MariaDB.
