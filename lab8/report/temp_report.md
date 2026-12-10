---
## Front matter
title: "Отчёт по лабораторной работе 8"
subtitle: "Настройка SMTP-сервера"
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

Приобретение практических навыков по установке и конфигурированию SMTP-сервера.

# Выполнение лабораторной работы

Вход в root (sudo -i) и установка пакетов postfix (вместе с libicu и postfix-lmdb) и s-nail из репозиториев Rocky Linux 10

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Открытие службы smtp в firewalld (временно и постоянно), проверка списка активных служб, восстановление контекстов SELinux в /etc (restorecon -vR /etc), включение автозапуска, запуск postfix и проверка его статуса (active (running))

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Вывод параметров конфигурации Postfix командой postconf (от 2bounce_notice_recipient до append_at_myorigin)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Просмотр и изменение параметров myorigin и mydomain через postconf -e (после пары попыток с некорректными кавычками), проверка конфигурации postfix check, перезагрузка systemctl reload postfix и вывод изменённых/нестандартных параметров postconf -n

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Задание mydomain = rsvishnyakov.net и переключение inet_protocols на ipv4 через postconf -e, проверка postfix check и перезагрузка службы postfix
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Отправка тестового письма от имени пользователя rsvishnyakov на rsvishnyakov@server.rsvishnyakov.net, просмотр /var/log/maillog (с предупреждением, что inet_protocols меняется только при полном перезапуске, но успешной локальной доставкой письма) и проверка почтового ящика в /var/spool/mail

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Вход на узел client по SSH, переход в root и установка postfix с зависимостями (openssl, libicu, postfix-lmdb) и импортом GPG-ключа Rocky Linux 10

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Установка почтового клиента s-nail на узле client через dnf -y install s-nail
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Настройка inet_protocols = ipv4 и запуск postfix на client, создание пользователя rsvishnyakov, отправка тестового письма на rsvishnyakov@server.rsvishnyakov.net и просмотр /var/log/maillog с ошибкой доставки status=bounced (не удалось разрешить server.rsvishnyakov.net из-за домена отправителя HOSTNAME.username.net / отсутствия разрешения имени)

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Проверка текущих значений inet_interfaces (localhost) и mynetworks (127.0.0.1/32), установка inet_interfaces = all и mynetworks = 127.0.0.0/8, 192.168.0.0/16 через postconf -e, проверка postfix check, перезагрузка и полный перезапуск (stop / start) службы postfix

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Принудительная обработка очереди postqueue -f, отправка тестового сообщения Test message 2 from client и анализ /var/log/maillog — письмо отклоняется с status=bounced из-за ошибки разрешения имени server.rsvishnyakov.net (Host not found)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

Отправка тестового письма test2 на адрес rsvishnyakov@rsvishnyakov.net, просмотр /var/log/maillog (снова status=bounced из-за Host not found для rsvishnyakov.net) и проверка очереди postqueue -p (Mail queue is empty)

![12](image/12.jpg){ #fig:001 width=70% height=70% }

Поиск файлов зон BIND для rsvishnyakov.net и 192.168.1, запись прямой зоны с MX- и A-записями (server, ns, dhcp, www, mail) и обратной зоны с PTR-записями (с опечаткой в последней строке mail.rsvishnyakov.net.t.) и вывод содержимого файла прямой зоны

![13](image/13.jpg){ #fig:001 width=70% height=70% }

Вывод содержимого файлов прямой и обратной зон BIND для rsvishnyakov.net и 1.168.192.in-addr.arpa с добавленными записями MX и mail

![14](image/14.jpg){ #fig:001 width=70% height=70% }

Добавление $mydomain в параметр mydestination через postconf -e, проверка конфигурации postfix check, перезагрузка postfix, восстановление контекстов SELinux для /etc и /var/named, перезапуск named и запуск postqueue -f

![15](image/15.jpg){ #fig:001 width=70% height=70% }

Проверка/добавление nameserver 192.168.1.1 в /etc/resolv.conf и записи 192.168.1.1 server.rsvishnyakov.net mail.rsvishnyakov.net rsvishnyakov.net в /etc/hosts, принудительная обработка очереди, отправка тестового письма test2, просмотр /var/log/maillog и проверка postqueue -p

![16](image/16.jpg){ #fig:001 width=70% height=70% }

Копирование файлов /var/named/* в каталог провижионинга dns/var/named, создание mail.sh с правами +x и запись в него скрипта установки postfix и s-nail, настройки firewalld, SELinux и параметров Postfix (mydomain, myorigin, inet_protocols, inet_interfaces, mydestination, mynetworks) с перезапуском службы

![17](image/17.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и конфигурированию SMTP-сервера.

# Контрольные вопросы

1.    В каком каталоге и в каком файле следует смотреть конфигурацию Postfix?
    Основная конфигурация Postfix находится в каталоге /etc/postfix/, а главный конфигурационный файл называется main.cf (дополнительно параметры процессов задаются в /etc/postfix/master.cf, а просмотреть действующие настройки можно через postconf -n или postconf).

2.    Каким образом можно проверить корректность синтаксиса в конфигурационном файле Postfix?
    Синтаксис конфигурации и права каталогов проверяются командой postfix check. После изменений конфигурацию перезагружают командой systemctl reload postfix, а при изменении параметров вроде inet_protocols или inet_interfaces делают полный перезапуск службы через systemctl stop postfix и systemctl start postfix.

3.    В каких параметрах конфигурации Postfix требуется внести изменения в значениях для настройки возможности отправки писем не на локальный хост, а на доменные адреса?
    Для отправки и обработки писем с доменными адресами вместо работы только с локальным узлом обычно меняют параметры mydomain (имя почтового домена), myorigin (домен, добавляемый к адресам без доменной части), mydestination (домены, для которых сервер считает себя конечным получателем), inet_interfaces (сетевые интерфейсы, например all вместо localhost), mynetworks (доверенные подсети для отправки и ретрансляции) и при необходимости inet_protocols (например, ipv4).

4.    Приведите примеры работы с утилитой mail по отправке письма, просмотру имеющихся писем, удалению письма.
    Для отправки письма из командной строки используют конвейер с утилитой mail (из пакета s-nail), передавая текст сообщения и указывая тему ключом -s и адрес получателя. Для просмотра имеющихся писем запускают интерактивный режим командой mail, выбирают письмо по его номеру или просматривают список сообщений. Для удаления письма в интерактивном режиме mail вводят команду d с номером письма (например, d 1), а затем выходят командой q для сохранения изменений в почтовом ящике или x для выхода без сохранения.

5.    Приведите примеры работы с утилитой postqueue. Как посмотреть очередь сообщений? Как определить число сообщений в очереди? Как отправить все сообщения, находящиеся в очереди? Как удалить письмо из очереди?
    Очередь сообщений просматривают командой postqueue -p (или mailq). Число сообщений видно в итоговой строке вывода postqueue -p либо подсчитывается по строкам с идентификаторами сообщений в выводе этой команды. Для принудительной попытки отправки всех сообщений из очереди используют команду postqueue -f. Удаление конкретного письма из очереди выполняется утилитой postsuper с ключом -d и идентификатором сообщения из очереди (postsuper -d ID), а удаление всех сообщений — командой postsuper -d ALL
