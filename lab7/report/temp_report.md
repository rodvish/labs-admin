---
## Front matter
title: "Отчёт по лабораторной работе 7"
subtitle: "Расширенные настройки межсетевого экрана"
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

Получить навыки настройки межсетевого экрана в Linux в части переадресации портов и настройки Masquerading.

# Выполнение лабораторной работы

Запуск ВМ server через vagrant up server (с предупреждением об IP, оканчивающемся на .1, настройкой nat и intnet, пробросом порта 2222 -> 22, выполнением провижионера common hostname), вход по vagrant ssh server и переход в root (sudo -i)

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Копирование шаблона /usr/lib/firewalld/services/ssh.xml в /etc/firewalld/services/ssh-custom.xml и изменение порта в XML-описании службы с 22 на 2022

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Вывод списка доступных в firewalld служб командой firewall-cmd --get-services до перезагрузки конфигурации (новая служба ssh-custom ещё не подхвачена)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Выполнение firewall-cmd --reload, повторный вывод firewall-cmd --get-services (служба ssh-custom появилась в списке) и проверка активных служб в текущей зоне через firewall-cmd --list-services

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Добавление службы ssh-custom в текущую конфигурацию и постоянно (--permanent) с последующим firewall-cmd --reload и проверкой firewall-cmd --list-services.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Запуск ВМ client через vagrant up client (с сообщением об ошибке при изменении eth1.nmconnection, но активацией соединений), вход по vagrant ssh client, а на стороне server — перезагрузка firewalld и добавление проброса порта 2022/tcp -> 22 (--add-forward-port)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Проверка подключения по SSH на нестандартный порт 2022 к vagrant@server.rsvishnyakov.net (ssh -p 2022 vagrant@server.rsvishnyakov.net) с успешным входом в систему

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Проверка параметров net.*forwarding (sysctl -a | grep forward), включение net.ipv4.ip_forward = 1 через /etc/sysctl.d/90-forward.conf, добавление маскарадинга (--add-masquerade --permanent) в зоне public и перезагрузка firewalld
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

На узле client показана попытка ssh vagrant@192.168.1.2 (ошибка проверки ключа хоста из-за несовпадения с записью [server.rsvishnyakov.net]:2022), неудачный синтаксис ping -c 4.8.8.8.8 и успешный ping -c 4 ya.ru (проверка выхода в сеть через NAT/маскарадинг на server)

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Создание каталогов в /vagrant/provision/server/firewall/, копирование ssh-custom.xml и 90-forward.conf, создание firewall.sh с правами +x и запись в него скрипта автоматической настройки конфигов, правил firewalld и контекстов SELinux (restorecon -vR /etc)

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Показан фрагмент Vagrantfile со строгим порядком выполнения shell-провижионеров (preserve_order: true) для виртуальной машины server: server dns (provision/server/dns.sh), server dummy (provision/server/01-dummy.sh), server mysql (provision/server/mysql.sh), server firewall (provision/server/firewall.sh) и server http (provision/server/http.sh)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы получили навыки настройки межсетевого экрана в Linux в части переадресации портов и настройки Masquerading.

# Контрольные вопросы

1. Где хранятся пользовательские файлы firewalld?
Пользовательские (переопределённые или созданные вручную) конфигурационные файлы firewalld хранятся в каталоге /etc/firewalld/ (например, пользовательские описания служб — в /etc/firewalld/services/*.xml, зоны — в /etc/firewalld/zones/*.xml), тогда как системные шаблоны по умолчанию находятся в /usr/lib/firewalld/. 

2. Какую строку надо включить в пользовательский файл службы, чтобы указать порт TCP 2022?
Внутри тега service нужно указать элемент port с протоколом tcp и портом 2022.

3. Какая команда позволяет вам перечислить все службы, доступные в настоящее время на вашем сервере?
Команда firewall-cmd --get-services (а для просмотра служб, разрешённых в текущей зоне, используется firewall-cmd --list-services).

4. В чем разница между трансляцией сетевых адресов (NAT) и маскарадингом (masquerading)?
NAT — это общее понятие подмены IP-адресов и портов в заголовках пакетов. Маскарадинг — это частный случай NAT для исходящих пакетов, при котором внешний IP-адрес подставляется динамически по адресу исходящего интерфейса, что удобно при динамическом получении адреса.

5. Какая команда разрешает входящий трафик на порт 4404 и перенаправляет его в службу ssh по IP-адресу 10.0.0.10?
Используется команда firewall-cmd с параметром --add-forward-port, где указывается входящий порт 4404, протокол tcp, целевой порт 22 и целевой адрес 10.0.0.10 (с флагом --permanent для сохранения и последующим перезапуском правил через firewall-cmd --reload).

6. Какая команда используется для включения маскарадинга IP-пакетов для всех пакетов, выходящих в зону public?
Используется команда firewall-cmd с указанием зоны public, опцией --add-masquerade и флагом --permanent для сохранения в постоянной конфигурации (с последующим применением через firewall-cmd --reload).
