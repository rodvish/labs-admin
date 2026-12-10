---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 9
subtitle: Настройка POP3/IMAP сервера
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

Приобретение практических навыков по установке и простейшему конфигурированию POP3/IMAP-сервера

# Процесс выполнения лабораторной работы

## Установка пакетов dovecot и telnet из репозитория appstream с помощью dnf

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Включение протоколов imap pop3 в /etc/dovecot/dovecot.conf, механизма аутентификации plain в /etc/dovecot/conf.d/10-auth.conf, проверка драйверов аутентификации в auth-system.conf.ext и mail_location в 10-mail.conf, а также настройка home_mailbox = Maildir/ в Postfix через postconf -e

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Добавление служб pop3, pop3s, imap и imaps в постоянную конфигурацию firewalld с последующим firewall-cmd --reload, восстановление контекстов SELinux в /etc, перезапуск postfix и включение автозапуска dovecot (на момент проверки статуса служба ещё не запущена)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Просмотр /var/log/maillog с доставкой письма test3 в maildir, чтение письма утилитой s-nail с MAIL=~/Maildir, проверка ящика через doveadm mailbox list (изначально ошибка сокета auth-userdb до перезапуска Dovecot) и перезапуск dovecot с успешным выводом INBOX.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Подключение по telnet к mail.rsvishnyakov.net на порт POP3 (110), авторизация под пользователем rsvishnyakov, просмотр списка сообщений (list), чтение письма test3 (retr 1) и выход (quit).
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Мастер настройки почтового клиента Evolution на виртуальной машине client в VirtualBox: сводка учётной записи rsvishnyakov@rsvishnyakov.net с сервером mail.rsvishnyakov.net (получение по IMAP, отправка по SMTP).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Основное окно почтового клиента Evolution на узле client со списком входящих сообщений (включая письма с темой test3 и lab9) для ящика rsvishnyakov@rsvishnyakov.net.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Копирование конфигурационных файлов Dovecot (dovecot.conf, 10-auth.conf, auth-system.conf.ext, 10-mail.conf) в каталог провижионинга /vagrant/provision/server/mail/ и дополнение скрипта /vagrant/provision/server/mail.sh установкой dovecot и telnet, правилами firewalld для POP3/IMAP, настройкой home_mailbox = Maildir/ и запуском служб
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Подключение по vagrant ssh client, переход в root (sudo -i), создание каталога /vagrant/provision/client и запись скрипта /vagrant/provision/client/mail.sh с правами +x для установки epel-release и почтового клиента evolution

![9](image/9.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и простейшему конфигурированию POP3/IMAP-сервера
