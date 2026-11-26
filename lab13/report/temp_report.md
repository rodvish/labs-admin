---
## Front matter
title: "Отчёт по лабораторной работе 13"
subtitle: "Настройка NFS"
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

Приобретение навыков настройки сервера NFS для удалённого доступа к ресурсам.

# Выполнение лабораторной работы

Базовая настройка NFS-сервера. Показано завершение установки пакета nfs-utils, создание экспортируемой директории /srv/nfs и её добавление в /etc/exports, настройка контекста безопасности SELinux (nfs_t), запуск и добавление в автозагрузку службы nfs-server, а также открытие сервиса nfs в межсетевом экране.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Проверка экспортируемых ресурсов и сетевых портов. На клиенте (верхнее окно) завершена установка nfs-utils и выполнена команда showmount -e (после первоначальной ошибки RPC успешно выведен каталог /srv/nfs); на сервере (нижнее окно) завершена установка lsof и запущен просмотр открытых TCP-портов.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Установка необходимых утилит (по хронологии идёт перед IMG_6184). На клиенте (верхнее окно) запущена установка пакета nfs-utils и его зависимостей; на сервере (нижнее окно) запущен firewalld и после ошибки command not found начата установка утилиты lsof.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Просмотр сетевых портов NFS и RPC на сервере. С помощью команд lsof | grep TCP и lsof | grep UDP отображены открытые порты и процессы служб rpcbind, rpc.statd и rpc.mountd.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Настройка межсетевого экрана для вспомогательных служб NFS. На сервере (нижнее окно) просмотрен список доступных сервисов firewalld и добавлены правила для mountd и rpc-bind; на клиенте (верхнее окно) командой showmount -e подтверждена доступность экспортированного каталога /srv/nfs.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Монтирование сетевого каталога на клиенте. Создана точка монтирования /mnt/nfs, выполнено ручное монтирование ресурса server.rsvishnyakov.net:/srv/nfs с проверкой через mount | grep nfs, добавлена запись в /etc/fstab для автомонтирования и проверен статус remote-fs.target.

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Подключение и экспорт каталога веб-сервера (/var/www). На сервере (нижнее окно) выполнено bind-монтирование /var/www в /srv/nfs/www, обновлены файлы /etc/exports и /etc/fstab и применены правила командой exportfs -r; на клиенте (верхнее окн

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Настройка общего пользовательского каталога. На сервере (нижнее окно) создан каталог /home/rsvishnyakov/common с правами 700 и тестовым файлом rsvishnyakov@server.txt, выполнено его bind-монтирование в /srv/nfs/home/rsvishnyakov и экспорт через /etc/exports и /etc/fstab. На клиенте (верхнее окно) после перемонтирования показан отказ в доступе (Permission denied) при попытке чтения каталога от имени root.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Проверка записи в общий каталог от имени пользователя. На клиенте (верхнее окно) выполнен переход под учётную запись rsvishnyakov и в примонтированной директории создан файл rsvishnyakov@client.txt; на сервере (нижнее окно) подтверждено наличие обоих файлов (rsvishnyakov@client.txt и rsvishnyakov@server.txt) в /home/rsvishnyakov/common.

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Создание скриптов автоматизации Vagrant. В каталоге /vagrant/provision/ сохранена копия /etc/exports и созданы исполняемые скрипты client/nfs.sh (верхнее окно) и server/nfs.sh (нижнее окно), воспроизводящие установку пакетов, настройку firewalld, SELinux, bind-монтирования и автозапуска службы NFS.

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Редактирование Vagrantfile на хост-машине. В блоки конфигурации виртуальных машин server и client добавлены вызовы провижининга для автоматического запуска созданных скриптов provision/server/nfs.sh и provision/client/nfs.sh при развёртывании окружения.

![11](image/11.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели навыки настройки сервера NFS для удалённого доступа к ресурсам.

# Контрольные вопросы

1. Как называется файл конфигурации, содержащий общие ресурсы NFS?
Основной файл конфигурации, в котором описываются экспортируемые (общие) каталоги NFS и права доступа к ним, называется /etc/exports (дополнительные файлы настроек также могут располагаться в каталоге /etc/exports.d/).
2. Какие порты должны быть открыты в брандмауэре, чтобы обеспечить полный доступ к серверу NFS?
Для полноценной работы сервера NFS (включая монтирование ресурсов и корректную работу утилиты showmount) в брандмауэре необходимо открыть порты трёх служб:
 * 2049 (TCP/UDP) — основная служба nfs;
 * 111 (TCP/UDP) — служба rpc-bind (portmapper);
 * 20048 (TCP/UDP) — служба mountd.
В firewalld достаточно разрешить соответствующие предопределённые сервисы: nfs, rpc-bind и mountd.
3. Какую опцию следует использовать в /etc/fstab, чтобы убедиться, что общие ресурсы NFS могут быть установлены автоматически при перезагрузке?
В поле параметров монтирования файла /etc/fstab необходимо указать опцию _netdev. Она сообщает системе, что ресурс является сетевым, поэтому его монтирование откладывается до момента полной инициализации сетевых интерфейсов при загрузке операционной системы.


