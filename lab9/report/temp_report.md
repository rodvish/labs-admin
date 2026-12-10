---
## Front matter
title: "Отчёт по лабораторной работе 9"
subtitle: "Настройка POP3/IMAP сервера"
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

Приобретение практических навыков по установке и простейшему конфигурированию POP3/IMAP-сервера

# Выполнение лабораторной работы

Установка пакетов dovecot и telnet из репозитория appstream с помощью dnf

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Включение протоколов imap pop3 в /etc/dovecot/dovecot.conf, механизма аутентификации plain в /etc/dovecot/conf.d/10-auth.conf, проверка драйверов аутентификации в auth-system.conf.ext и mail_location в 10-mail.conf, а также настройка home_mailbox = Maildir/ в Postfix через postconf -e

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Добавление служб pop3, pop3s, imap и imaps в постоянную конфигурацию firewalld с последующим firewall-cmd --reload, восстановление контекстов SELinux в /etc, перезапуск postfix и включение автозапуска dovecot (на момент проверки статуса служба ещё не запущена)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Просмотр /var/log/maillog с доставкой письма test3 в maildir, чтение письма утилитой s-nail с MAIL=~/Maildir, проверка ящика через doveadm mailbox list (изначально ошибка сокета auth-userdb до перезапуска Dovecot) и перезапуск dovecot с успешным выводом INBOX.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Подключение по telnet к mail.rsvishnyakov.net на порт POP3 (110), авторизация под пользователем rsvishnyakov, просмотр списка сообщений (list), чтение письма test3 (retr 1) и выход (quit).
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Мастер настройки почтового клиента Evolution на виртуальной машине client в VirtualBox: сводка учётной записи rsvishnyakov@rsvishnyakov.net с сервером mail.rsvishnyakov.net (получение по IMAP, отправка по SMTP).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Основное окно почтового клиента Evolution на узле client со списком входящих сообщений (включая письма с темой test3 и lab9) для ящика rsvishnyakov@rsvishnyakov.net.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Копирование конфигурационных файлов Dovecot (dovecot.conf, 10-auth.conf, auth-system.conf.ext, 10-mail.conf) в каталог провижионинга /vagrant/provision/server/mail/ и дополнение скрипта /vagrant/provision/server/mail.sh установкой dovecot и telnet, правилами firewalld для POP3/IMAP, настройкой home_mailbox = Maildir/ и запуском служб
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Подключение по vagrant ssh client, переход в root (sudo -i), создание каталога /vagrant/provision/client и запись скрипта /vagrant/provision/client/mail.sh с правами +x для установки epel-release и почтового клиента evolution

![9](image/9.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и простейшему конфигурированию POP3/IMAP-сервера

# Контрольные вопросы

1. За что отвечает протокол SMTP?
За отправку, маршрутизацию и передачу писем между клиентами и почтовыми серверами.
2. За что отвечает протокол IMAP?
За работу с письмами и папками непосредственно на сервере с синхронизацией между устройствами.
3. За что отвечает протокол POP3?
За получение писем почтовым клиентом с сервера (обычно со скачиванием и опциональным удалением с сервера).
4. В чём назначение Dovecot?
Предоставлять доступ к почтовым ящикам по протоколам IMAP и POP3, управлять хранилищем писем и выполнять аутентификацию пользователей.


5. В каких файлах обычно находятся настройки работы Dovecot? За что отвечает каждый из файлов?
В каталоге /etc/dovecot/: dovecot.conf задаёт базовые настройки и протоколы; conf.d/10-mail.conf — расположение и формат ящиков; conf.d/10-auth.conf — механизмы и источники аутентификации; conf.d/auth-system.conf.ext — конкретные бэкенды проверки пользователей; conf.d/10-ssl.conf и 10-master.conf — TLS и сокеты/службы.


6. В чём назначение Postfix?
Принимать, ставить в очередь, маршрутизировать и доставлять почту по протоколу SMTP.


7. Какие методы аутентификации пользователей можно использовать в Dovecot и в чём их отличие?
По способу передачи/проверки различают открытые механизмы (PLAIN, LOGIN — требуют TLS), challenge-response/хэширование (CRAM-MD5, DIGEST-MD5, SCRAM) и токены/внешние механизмы; по источнику данных — системные учётные записи (pam, passwd, shadow) и виртуальные базы (passwd-file, sql, ldap).


8. Приведите пример заголовка письма с пояснениями его полей.
В заголовке встречаются Return-Path (адрес для отчётов о недоставленных письмах), Delivered-To (адрес фактической доставки), Received (отметки прохождения серверов и времени), From (отправитель), To (получатель), Subject (тема), Date (дата и время) и Message-Id (уникальный идентификатор письма).


9. Приведите примеры использования команд для работы с почтовыми протоколами через терминал (например через telnet).
Для POP3 (порт 110) подключаются к серверу и используют команды user, pass, list, retr и quit; для SMTP (порт 25) — EHLO, MAIL FROM, RCPT TO, DATA, точку на отдельной строке для завершения текста и QUIT; для IMAP (порт 143) — помеченные команды LOGIN, LIST, SELECT, FETCH и LOGOUT.


10. Приведите примеры с пояснениями по работе с doveadm.
Утилита doveadm позволяет просматривать список папок пользователя (mailbox list), проверять число писем и непрочитанных сообщений (mailbox status), искать письма по условию (search), обновлять индексы (index) и смотреть активные сессии (who).
