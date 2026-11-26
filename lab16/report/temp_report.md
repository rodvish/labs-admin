---
## Front matter
title: "Отчёт по лабораторной работе 16"
subtitle: "Базовая защита от атак типа «brute force»"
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

Получить навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

# Выполнение лабораторной работы

Установка и первичная настройка fail2ban на сервере. Завершена установка пакетов fail2ban, служба добавлена в автозагрузку и запущена (systemctl enable --now fail2ban), создан конфигурационный файл /etc/fail2ban/jail.d/customisation.local с временем блокировки 3600 секунд и защитой для sshd (порты ssh и 2022), sshd-ddos и selinux-ssh; после перезапуска службы по журналу /var/log/fail2ban.log подтверждён запуск этих правил.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Расширение защиты на веб-сервер и почтовые службы. В файл /etc/fail2ban/jail.d/customisation.local добавлены секции фильтров для Apache (apache-auth, apache-badbots, apache-noscript, apache-overflows, apache-nohome, apache-botsearch, apache-fakegooglebot, apache-modsecurity, apache-shellshock) и почтовых сервисов (postfix, postfix-rbl, dovecot, postfix-sasl), выполнен перезапуск fail2ban и проверен журнал /var/log/fail2ban.log.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Проверка активных правил и изменение лимита попыток входа на сервере. Командой fail2ban-client status подтверждена работа 16 изоляторов (jails), проверен исходный статус изолятора sshd (0 блокировок), после чего для тестирования установлен лимит в 2 неудачные попытки (fail2ban-client set sshd maxretry 2).

![3](image/3.jpg){ #fig:002 width=70% height=70% }

 Имитация атаки подбора пароля с клиентской ВМ. Выполняется подключение ssh rsvishnyakov@192.168.1.1 с преднамеренным многократным вводом неверного пароля (Permission denied).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Проверка срабатывания блокировки и ручная разблокировка клиента на сервере. Вывод fail2ban-client status sshd фиксирует 3 неудачные попытки и блокировку клиентского адреса 192.168.1.2 (Currently banned: 1), после чего командой fail2ban-client set sshd unbanip 192.168.1.2 блокировка снимается и повторной проверкой подтверждается пустой список заблокированных IP.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Настройка и проверка «белого списка» (ignoreip). На сервере (нижнее окно) в /etc/fail2ban/jail.d/customisation.local добавлена строка ignoreip = 127.0.0.1/8 192.168.1.2 и перезапущена служба fail2ban. На клиенте (верхнее окно) повторно выполнены неудачные попытки входа по SSH, однако итоговая проверка fail2ban-client status sshd на сервере показывает отсутствие зафиксированных нарушений и блокировок (Currently banned: 0).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Создание скрипта автоматизации Vagrant на сервере. Файл customisation.local скопирован в /vagrant/provision/server/protect/etc/fail2ban/jail.d/, создан и сделан исполняемым (chmod +x) скрипт /vagrant/provision/server/protect.sh для установки epel-release и fail2ban, копирования конфигурации, восстановления контекстов SELinux и запуска службы.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Редактирование Vagrantfile на хост-машине. В блок конфигурации виртуальной машины server добавлен вызов провижининга server protect с указанием пути provision/server/protect.sh.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы получили навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

# Контрольные вопросы

1. Поясните принцип работы Fail2ban.
   Fail2ban отслеживает системные журналы и ищет подозрительную активность по регулярным выражениям (фильтрам). Если с одного IP-адреса за интервал findtime превышено число неудачных попыток maxretry, служба временно блокирует этот адрес в межсетевом экране на срок bantime.
2. Настройки какого файла более приоритетны: jail.conf или jail.local?
   Приоритетнее jail.local (и файлы *.local в /etc/fail2ban/jail.d/): они переопределяют параметры из jail.conf и не перезаписываются при обновлении пакета.
3. Как настроить оповещение администратора при срабатывании Fail2ban?
   В секции [DEFAULT] файла jail.local нужно указать почту получателя (destemail), отправителя (sender), почтовый агент (mta) и выбрать действие с отправкой письма — например, action = %(action_mw)s (с whois) или %(action_mwl)s (с whois и строками лога).
4. Поясните построчно настройки по умолчанию в конфигурационном файле /etc/fail2ban/jail.conf, относящиеся к веб-службе.
   В секциях Apache (apache-auth, apache-badbots, apache-noscript, apache-overflows, apache-nohome, apache-botsearch, apache-fakegooglebot, apache-modsecurity, apache-shellshock) используются строки: port = http,https (блокируемые веб-порты), logpath (путь к журналу ошибок или доступа), maxretry (допустимое число попыток, обычно 1–2), bantime (срок блокировки, например 48h для ботов), filter (имя фильтра) и ignorecommand (скрипт проверки подлинности робота Google).
5. Поясните построчно настройки по умолчанию в конфигурационном файле /etc/fail2ban/jail.conf, относящиеся к почтовой службе.
   В секциях postfix, postfix-rbl, postfix-sasl и dovecot заданы строки: mode или filter (режим фильтрации: расширенный, по чёрным спискам RBL или по ошибкам SASL), port (защищаемые почтовые порты SMTP, 465, Submission, POP3/POP3S, IMAP/IMAPS, Sieve), logpath (путь к логу почтовой службы), backend (способ чтения журнала, например systemd) и maxretry (порог срабатывания; для postfix-rbl — 1).
6. Какие действия может выполнять Fail2ban при обнаружении атакующего IP-адреса? Где можно посмотреть описание действий для последующего использования в настройках Fail2ban?
   Fail2ban может блокировать IP через межсетевой экран (firewalld, iptables, nftables) или hosts.deny, отправлять письма администратору, передавать жалобы во внешние базы и запускать пользовательские скрипты. Описание всех действий находится в каталоге /etc/fail2ban/action.d/ и в разделе ACTIONS файла /etc/fail2ban/jail.conf.
7. Как получить список действующих правил Fail2ban?
   Командой fail2ban-client status.
8. Как получить статистику заблокированных Fail2ban адресов?
   Командой fail2ban-client status ИМЯ_ПРАВИЛА (например, fail2ban-client status sshd).
9. Как разблокировать IP-адрес?
   Командой fail2ban-client set ИМЯ_ПРАВИЛА unbanip IP_АДРЕС (например, fail2ban-client set sshd unbanip 192.168.1.2).

