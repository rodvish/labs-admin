---
## Front matter
title: "Отчёт по лабораторной работе 6"
subtitle: "Установка и настройка системы управления базами данных MariaDB"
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

Приобретение практических навыков по установке и конфигурированию системы управления базами данных на примере программного обеспечения MariaDB.

# Выполнение лабораторной работы

Подключение по SSH к server, переход в root (sudo -i) и запуск установки пакетов mariadb и mariadb-server из репозитория appstream

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Вывод содержимого конфигурационных файлов из /etc/my.cnf.d/*.cnf (секции [mariadb], [client], [client-mariadb], [server], [mysqld], [galera])

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Просмотр главного конфига /etc/my.cnf (подключающего /etc/my.cnf.d) и списка файлов в каталоге /etc/my.cnf.d/

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Запуск службы mariadb, включение автозапуска, проверка прослушивания порта 3306 (ss -tulpen) процессом mariadbd и вывод systemctl status mariadb (active (running))

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Вход в клиент mysql -u root -p и выполнение SHOW DATABASES; (отображаются системные базы information_schema, mysql, performance_schema, sys).
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Вывод status в клиенте MariaDB — показаны версия 10.11.18-MariaDB, подключение по сокету /var/lib/mysql/mysql.sock и кодировки (latin1 для сервера/БД, utf8mb3 для клиента/соединения)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Редактирование в nano файла utf8.cnf с заданием кодировки utf8 для секций [client] (default-character-set) и [mysqld] (character-set-server)

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Повторная проверка status в MariaDB — кодировки сервера, БД, клиента и соединения отображаются как utf8mb3
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Создание БД addressbook (utf8 / utf8_general_ci), таблицы city, вставка трёх записей с кириллицей (Иванов, Петров, Сидоров) и вывод содержимого через SELECT * FROM city;

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Создание пользователя rodvish@'%', выдача ему прав SELECT, INSERT, UPDATE, DELETE на addressbook.*, применение привилегий (FLUSH PRIVILEGES;) и вывод структуры таблицы DESCRIBE city;

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Вывод списка баз через mysqlshow -u root -p (включая addressbook) и ошибка Access denied при попытке подключиться от имени rodvish без пароля (using password: NO)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

Создание каталога /var/backup, снятие дампа addressbook в .sql и сжатый .sql.gz, проверка вариантов подстановки date (с ошибками синтаксиса в первой попытке) и восстановление БД из .sql и .sql.gz

![12](image/12.jpg){ #fig:001 width=70% height=70% }

Создание каталогов в /vagrant/provision/server/mysql/, копирование utf8.cnf и файлов из /var/backup/, создание и выдача прав на выполнение (chmod +x) скрипту mysql.sh

![13](image/13.jpg){ #fig:001 width=70% height=70% }

Содержимое скрипта mysql.sh в nano: перезапуск named, установка mariadb и mariadb-server, копирование конфигов и бэкапа, запуск службы, первичная настройка безопасности (mysql_secure_installation) при первом запуске и создание/заполнение БД addressbook

![14](image/14.jpg){ #fig:001 width=70% height=70% }

Фрагмент Vagrantfile с добавлением shell-провижионера "server mysql" (provision/server/mysql.sh) перед "server http"

![15](image/15.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и конфигурированию системы управления базами данных на примере программного обеспечения MariaDB.

# Контрольные вопросы

1. Какая команда отвечает за настройки безопасности в MariaDB?
Утилита/команда mariadb-secure-installation (в более ранних версиях и скриптах также встречается алиас mysql_secure_installation). Она позволяет задать пароль root, удалить анонимных пользователей, запретить удалённый вход под root, удалить тестовую БД test и применить изменения привилегий.

2. Как настроить MariaDB для доступа через сеть?
В конфигурационном файле сервера (например, в /etc/my.cnf.d/mariadb-server.cnf или отдельном .cnf в /etc/my.cnf.d/ в секции [mysqld]) задают адрес прослушивания через bind-address (например, 0.0.0.0 для всех интерфейсов или конкретный IP сервера) и при необходимости port = 3306 (убедившись, что не стоит skip-networking). После перезапуска mariadb нужно разрешить порт 3306/tcp (или службу mysql) в firewalld и создать учётную запись пользователя с нужным хостом (например, 'rodvish'@'%' или 'rodvish'@'192.168.1.%') и выданными правами.

3. Какая команда позволяет получить обзор доступных баз данных после входа в среду оболочки MariaDB?
Команда `SHOW DATABASES;`

4. Какая команда позволяет узнать, какие таблицы доступны в базе данных?
Команда `SHOW TABLES;` (после выбора БД через `USE <имя_бд>;` или с указанием базы: `SHOW TABLES FROM <имя_бд>;`).

5. Какая команда позволяет узнать, какие поля доступны в таблице?
Команды `DESCRIBE <имя_таблицы>;` или `DESC <имя_таблицы>;`(также `SHOW COLUMNS FROM <имя_таблицы>;`).

6. Какая команда позволяет узнать, какие записи доступны в таблице?
Команда `SELECT * FROM <имя_таблицы>;` (при необходимости добавляют условия `WHERE`, сортировку `ORDER BY` или ограничение `LIMIT`).

7. Как удалить запись из таблицы?
Оператором `DELETE FROM <имя_таблицы> WHERE <условие>;` (например, `DELETE FROM city WHERE name = 'Сидоров';`). Условие `WHERE` критически важно: без него удалятся все строки в таблице.

8. Где расположены файлы конфигурации MariaDB? Что можно настроить с их помощью?
Главный файл конфигурации — `/etc/my.cnf`, а дополнительные файлы — в каталоге `/etc/my.cnf.d/*.cnf` (например, `mariadb-server.cnf`, `client.cnf`, пользовательские файлы вроде `utf8.cnf`). С их помощью настраивают параметры сервера `[mysqld]` и клиента `[client]`/`[mariadb]`: кодировки (`character-set-server`, `default-character-set`), сетевые интерфейсы и порт, каталоги данных/сокета/логов, лимиты подключений, буферы движков (например, InnoDB) и репликацию/Galera.

9. Где располагаются файлы с базами данных MariaDB?
По умолчанию в каталоге `/var/lib/mysql/` (путь задаётся параметром `datadir` в секции `[mysqld]`; там же обычно лежит сокет `mysql.sock`, если не вынесен отдельно).

10. Как сделать резервную копию базы данных и затем её восстановить?
Резервную копию снимают утилитой `mysqldump` (или `mariadb-dump`), а восстанавливают перенаправлением SQL-дампа в клиент `mysql` (или `mariadb`):

* Создание дампа: `mysqldump -u root -p <имя_бд> > /var/backup/<имя_бд>.sql` или со сжатием: `mysqldump -u root -p <имя_бд> | gzip > /var/backup/<имя_бд>.sql.gz`.


* Восстановление из `.sql`: `mysql -u root -p <имя_бд> < /var/backup/<имя_бд>.sql` или из `.sql.gz`: `zcat /var/backup/<имя_бд>.sql.gz | mysql -u root -p <имя_бд>` (предварительно убедившись, что сама база данных `<имя_бд>` создана).
