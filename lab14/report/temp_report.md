---
## Front matter
title: "Отчёт по лабораторной работе 14"
subtitle: "Настройка файловых служб Sambа"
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

Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Выполнение лабораторной работы

Базовая настройка Samba на сервере. Создана группа sambagroup (GID 1010) с добавлением пользователя rsvishnyakov, подготовлена общая директория /srv/sambashare с правами для группы, в /etc/samba/smb.conf добавлены рабочая группа RSVIS-NET и ресурс [sambashare], а также выполнена проверка синтаксиса конфигурации командой testparm.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Запуск службы Samba и локальная проверка доступности ресурса. Служба smb запущена, добавлена в автозагрузку (systemctl enable) и проверена (active (running)), а команда smbclient -L //server подтвердила наличие опубликованного ресурса sambashare.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Просмотр описания службы Samba для межсетевого экрана. Открыт файл /usr/lib/firewalld/services/samba.xml, в котором определены используемые TCP-порты 139 и 445, а также зависимость от службы samba-client.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Настройка безопасности и учётной записи Samba на сервере. В firewalld разрешён сервис samba, для каталога /srv/sambashare назначен контекст SELinux samba_share_t и включён переключатель samba_export_all_rw, создан тестовый файл rsvishnyakov@server.txt от имени пользователя rsvishnyakov, а сам пользователь добавлен в базу паролей Samba командой smbpasswd -L -a.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Просмотр описания клиентской службы Samba для межсетевого экрана. Показано содержимое файла /usr/lib/firewalld/services/samba-client.xml с указанием UDP-порта 138 и включения сервиса netbios-ns.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Настройка Samba-клиента и проверка доступных ресурсов сервера. Завершена установка пакетов cifs-utils и samba-client, в firewalld открыта служба samba-client, создана группа sambagroup с пользователем rsvishnyakov, задана рабочая группа RSVIS-NET в /etc/samba/smb.conf и выполнена проверка ресурсов //192.168.1.1 через smbclient -L (анонимно и от имени пользователя rsvishnyakov).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Монтирование общего ресурса и настройка автомонтирования на клиенте. Создана точка монтирования /mnt/samba, выполнено ручное монтирование //192.168.1.1/sambashare с созданием тестового файла rsvishnyakov@client.txt, создан защищённый файл учётных данных /etc/samba/smbusers (chmod 600) и добавлена запись CIFS с опцией _netdev в /etc/fstab; после указания корректного пароля команда mount -a успешно примонтировала ресурс, и ls -l /mnt/samba отобразил оба файла.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Проверка автоматического монтирования после перезагрузки клиента. Выполнена перезагрузка клиентской ВМ (reboot), повторное подключение по vagrant ssh client и проверка содержимого /mnt/samba, подтвердившая сохранность подключения и доступность обоих тестовых файлов.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Создание скрипта автоматизации Vagrant для сервера. Конфигурация /etc/samba/smb.conf скопирована в /vagrant/provision/server/smb/etc/samba/, создан исполняемый скрипт provision/server/smb.sh для автоматической установки пакетов, настройки межсетевого экрана, пользователей, каталога /srv/sambashare, SELinux и запуска smb, проверены права доступа на файл.

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Создание скрипта автоматизации Vagrant для клиента. Файлы smb.conf и smbusers скопированы в /vagrant/provision/client/smb/etc/samba/, создан исполняемый скрипт provision/client/smb.sh для установки клиентских пакетов, настройки firewalld, группы, записи в /etc/fstab и монтирования ресурса, проверены права на выполнение скрипта.

![10](image/10.jpg){ #fig:001 width=70% height=70% }

Редактирование Vagrantfile на хост-машине. В блоки конфигурации виртуальных машин server и client добавлены разделы провижининга "SMB server" и "SMB client" для автоматического запуска скриптов provision/server/smb.sh и provision/client/smb.sh при развёртывании окружения.

![11](image/11.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Контрольные вопросы

1. Какова минимальная конфигурация для smb.conf для создания общего ресурса, который предоставляет доступ к каталогу /data?
В файле /etc/samba/smb.conf достаточно объявить секцию с именем ресурса в квадратных скобках и указать параметр path:
[data]
path = /data

При этом остальные параметры (например, доступ только на чтение read only = yes) примут значения по умолчанию из секции [global].
2. Как настроить общий ресурс, который даёт доступ на запись всем пользователям, имеющим права на запись в файловой системе Linux?
В секции нужного общего ресурса в файле /etc/samba/smb.conf необходимо добавить параметр writable = yes (либо эквивалентный ему read only = no).
3. Как ограничить доступ на запись к ресурсу только членам определённой группы?
В секции ресурса в /etc/samba/smb.conf нужно использовать параметр write list с указанием имени группы через символ @ (при сохранении значения по умолчанию read only = yes), например:
write list = @sambagroup

4. Какой переключатель SELinux нужно использовать, чтобы позволить пользователям получать доступ к домашним каталогам на сервере через SMB?
Переключатель samba_enable_home_dirs. Включить его на постоянной основе можно командой setsebool -P samba_enable_home_dirs on (или 1).
5. Как ограничить доступ к определённому ресурсу только узлам из сети 192.168.10.0/24?
В секции этого ресурса в файле /etc/samba/smb.conf необходимо указать параметр hosts allow:
hosts allow = 192.168.10.0/24

(также допускается запись hosts allow = 192.168.10.).
6. Какую команду можно использовать, чтобы отобразить список всех пользователей Samba на сервере?
Команду pdbedit -L (для вывода подробной информации о каждом пользователе — pdbedit -L -v).
7. Что нужно сделать пользователю для доступа к ресурсу, который настроен как многопользовательский ресурс?
Пользователю необходимо зарегистрировать свои учётные данные Samba в хранилище ключей ядра (keyring) с помощью утилиты cifscreds, выполнив команду cifscreds add <имя_или_IP_сервера> (или cifscreds add -u <логин> <сервер>) и введя свой пароль Samba.
8. Как установить общий ресурс Samba в качестве многопользовательской учётной записи, где пользователь alice используется как минимальная учётная запись пользователя?
При монтировании ресурса (командой mount или через /etc/fstab) нужно указать опцию multiuser, протокол аутентификации (например, sec=ntlmssp) и учётные данные пользователя alice (через username=alice или файл credentials):
mount -t cifs -o multiuser,sec=ntlmssp,username=alice,password=<пароль> //server/share /mnt/samba

Или в /etc/fstab с использованием файла учётных данных для alice:
//server/share /mnt/samba cifs multiuser,sec=ntlmssp,credentials=/etc/samba/alice.cred,_netdev 0 0

9. Как можно запретить пользователям просматривать учётные данные монтирования Samba в файле /etc/fstab?
Вынести строки username=... и password=... в отдельный файл учётных данных (например, /etc/samba/smbusers), ограничить доступ к нему только для root командой chmod 600 /etc/samba/smbusers, а в /etc/fstab вместо логина и пароля указать опцию credentials=/etc/samba/smbusers.
10. Какая команда позволяет перечислить все экспортируемые ресурсы Samba, доступные на определённом сервере?
Команда smbclient -L //<имя_или_IP_сервера> (с флагом -U <пользователь> для просмотра от имени конкретного пользователя или -N для анонимного запроса без пароля).


