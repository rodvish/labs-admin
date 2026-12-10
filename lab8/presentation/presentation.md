---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 8
subtitle: Настройка SMTP-сервера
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

Приобретение практических навыков по установке и конфигурированию SMTP-сервера.

# Процесс выполнения лабораторной работы

## Вход в root (sudo -i) и установка пакетов postfix (вместе с libicu и postfix-lmdb) и s-nail из репозиториев Rocky Linux 10

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Открытие службы smtp в firewalld (временно и постоянно), проверка списка активных служб, восстановление контекстов SELinux в /etc (restorecon -vR /etc), включение автозапуска, запуск postfix и проверка его статуса (active (running))

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Вывод параметров конфигурации Postfix командой postconf (от 2bounce_notice_recipient до append_at_myorigin)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Просмотр и изменение параметров myorigin и mydomain через postconf -e (после пары попыток с некорректными кавычками), проверка конфигурации postfix check, перезагрузка systemctl reload postfix и вывод изменённых/нестандартных параметров postconf -n

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Задание mydomain = rsvishnyakov.net и переключение inet_protocols на ipv4 через postconf -e, проверка postfix check и перезагрузка службы postfix
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Отправка тестового письма от имени пользователя rsvishnyakov на rsvishnyakov@server.rsvishnyakov.net, просмотр /var/log/maillog (с предупреждением, что inet_protocols меняется только при полном перезапуске, но успешной локальной доставкой письма) и проверка почтового ящика в /var/spool/mail

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Вход на узел client по SSH, переход в root и установка postfix с зависимостями (openssl, libicu, postfix-lmdb) и импортом GPG-ключа Rocky Linux 10

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Установка почтового клиента s-nail на узле client через dnf -y install s-nail
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Настройка inet_protocols = ipv4 и запуск postfix на client, создание пользователя rsvishnyakov, отправка тестового письма на rsvishnyakov@server.rsvishnyakov.net и просмотр /var/log/maillog с ошибкой доставки status=bounced (не удалось разрешить server.rsvishnyakov.net из-за домена отправителя HOSTNAME.username.net / отсутствия разрешения имени)

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Проверка текущих значений inet_interfaces (localhost) и mynetworks (127.0.0.1/32), установка inet_interfaces = all и mynetworks = 127.0.0.0/8, 192.168.0.0/16 через postconf -e, проверка postfix check, перезагрузка и полный перезапуск (stop / start) службы postfix

![10](image/10.jpg){ #fig:001 width=70% height=70% }

## Принудительная обработка очереди postqueue -f, отправка тестового сообщения Test message 2 from client и анализ /var/log/maillog — письмо отклоняется с status=bounced из-за ошибки разрешения имени server.rsvishnyakov.net (Host not found)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

## Отправка тестового письма test2 на адрес rsvishnyakov@rsvishnyakov.net, просмотр /var/log/maillog (снова status=bounced из-за Host not found для rsvishnyakov.net) и проверка очереди postqueue -p (Mail queue is empty)

![12](image/12.jpg){ #fig:001 width=70% height=70% }

## Поиск файлов зон BIND для rsvishnyakov.net и 192.168.1, запись прямой зоны с MX- и A-записями (server, ns, dhcp, www, mail) и обратной зоны с PTR-записями (с опечаткой в последней строке mail.rsvishnyakov.net.t.) и вывод содержимого файла прямой зоны

![13](image/13.jpg){ #fig:001 width=70% height=70% }

## Вывод содержимого файлов прямой и обратной зон BIND для rsvishnyakov.net и 1.168.192.in-addr.arpa с добавленными записями MX и mail

![14](image/14.jpg){ #fig:001 width=70% height=70% }

## Добавление $mydomain в параметр mydestination через postconf -e, проверка конфигурации postfix check, перезагрузка postfix, восстановление контекстов SELinux для /etc и /var/named, перезапуск named и запуск postqueue -f

![15](image/15.jpg){ #fig:001 width=70% height=70% }

## Проверка/добавление nameserver 192.168.1.1 в /etc/resolv.conf и записи 192.168.1.1 server.rsvishnyakov.net mail.rsvishnyakov.net rsvishnyakov.net в /etc/hosts, принудительная обработка очереди, отправка тестового письма test2, просмотр /var/log/maillog и проверка postqueue -p

![16](image/16.jpg){ #fig:001 width=70% height=70% }

## Копирование файлов /var/named/* в каталог провижионинга dns/var/named, создание mail.sh с правами +x и запись в него скрипта установки postfix и s-nail, настройки firewalld, SELinux и параметров Postfix (mydomain, myorigin, inet_protocols, inet_interfaces, mydestination, mynetworks) с перезапуском службы

![17](image/17.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели практические навыки по установке и конфигурированию SMTP-сервера.
