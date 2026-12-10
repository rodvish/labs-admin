---
## Front matter
title: "Отчёт по лабораторной работе 1"
subtitle: "Подготовка лабораторного стенда"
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

Целью данной работы является приобретение практических навыков установки Rocky Linux на виртуальную машину с помощью инструмента Vagrant.

# Выполнение лабораторной работы

Выведены конфигурации DNS-зон BIND (`rodvish.net` и обратная `1.168.192.in-addr.arpa`) с политикой обновления для `DHCP_UPDATER`, а также содержимое файлов прямой и обратной зон с записями `SOA`, `NS`, `A`, `PTR` и `MX`.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Проверен файл TSIG-ключа `/etc/named/keys/dhcp_updater.key`, запущена проверка конфига `named-checkconf` и показан конфигурационный файл `/etc/kea/kea-dhcp4.conf` с настройками подсети `192.168.1.0/24`, пула адресов `192.168.1.30–192.168.1.199`, интерфейса `eth1` и динамических обновлений DDNS.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Показана конфигурация службы `kea-dhcp-ddns` (`/etc/kea/kea-dhcp-ddns.conf`) с указанием локального адреса `127.0.0.1`, порта `53001`, подключением TSIG-ключей, настройками зон `forward-ddns` и `reverse-ddns` для `DHCP_UPDATER` и началом вывода файла `/etc/kea/tsig-keys.json`.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Показан ключ `DHCP_UPDATER` (`hmac-sha512`) в `/etc/kea/tsig-keys.json`, выполнена проверка синтаксиса конфигураций Kea командами `kea-dhcp4 -t` и `kea-dhcp-ddns -t`, а также начат просмотр статуса служб `named`, `kea-dhcp4` и `kea-dhcp-ddns`.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Продолжен вывод статуса служб: `named` активен, но в логах видны таймауты и ошибки при разрешении внешних имён; `kea-dhcp4` и `kea-dhcp-ddns` запущены и работают в штатном режиме.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Показан статус `kea-dhcp4` и более подробные логи `kea-dhcp-ddns` (запуск сокета управления, завершение проверки конфигурации и старт сервера DDNS).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Выведен файл аренд `/var/lib/kea/kea-leases4.csv` (пока только строка заголовков столбцов), последние 10 записей журнала `kea-dhcp-ddns` через `journalctl` и выполнены два запроса `dig` к `192.168.1.1` (прямой для `hostname.rodvish.net` и обратный для `192.168.1.30`).

![7](image/7.jpg){ #fig:003 width=70% height=70% }

На клиентском хосте активирован сетевой интерфейс `eth1` (`nmcli connection up eth1`) и проверены его параметры через `ip a show eth1` — интерфейс в состоянии `UP`, ему назначен IP-адрес `192.168.1.2/24`.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки установки Rocky Linux на виртуальную машину с помощью инструмента Vagrant.

# Контрольные вопросы

1. Для чего предназначен Vagrant?
Для автоматизации создания, настройки и управления воспроизводимыми виртуальными машинами и средами разработки или тестирования по описанию в конфигурационном файле.

2. Что такое box-файл? В чём назначение Vagrantfile?
Box-файл — это упакованный базовый образ виртуальной машины с диском и метаданными, из которого создаются рабочие ВМ. Vagrantfile — это конфигурационный файл проекта, где задаются параметры ВМ (образ, память, процессор, сеть, общие папки и автоматическая настройка).

3. Приведите описание и примеры вызова основных команд Vagrant.

* Запуск и создание ВМ — создаёт (если ещё не создана) и запускает виртуальную машину по настройкам из Vagrantfile (вызывается как vagrant up).
* Выключение ВМ — корректно останавливает гостевую систему виртуальной машины (вызывается как vagrant halt).
* Перезагрузка ВМ — перезапускает виртуальную машину и применяет изменения конфигурации, при необходимости повторно запуская настройку (вызывается как vagrant reload или vagrant reload с параметром повторной настройки).
* Подключение по SSH — открывает консоль внутри запущенной виртуальной машины или выбранного узла (вызывается как vagrant ssh либо vagrant ssh с именем машины).
* Проверка состояния — показывает текущий статус виртуальных машин, например запущена ли она или выключена (вызывается как vagrant status).
* Удаление ВМ — останавливает и удаляет виртуальную машину и её ресурсы (вызывается как vagrant destroy).
* Работа с образами — выводит список скачанных box-образов или добавляет новый образ в локальное хранилище (вызывается как vagrant box list или vagrant box add).
* Повторная настройка — заново запускает сценарии автоматической настройки на уже работающей машине (вызывается как vagrant provision).

4. Дайте построчные пояснения содержания файлов vagrant-rocky.pkr.hcl, ks.cfg, Vagrantfile, Makefile.

* vagrant-rocky.pkr.hcl — конфиг Packer: описывает нужные плагины, параметры исходной виртуальной машины и ISO-образа Rocky Linux, команды загрузки установщика, учётные данные для подключения, шаги донастройки системы и упаковку готового образа в box-файл.
* ks.cfg — сценарий автоматической установки Kickstart: задаёт режим установки и источник пакетов, язык, раскладку и часовой пояс, сетевые настройки, пароли и пользователей, разметку диска и загрузчик, параметры безопасности и служб, список пакетов и команды после установки.
* Vagrantfile — конфиг Vagrant: задаёт версию конфигурации, базовый box-файл, имя хоста, сетевые интерфейсы и проброс портов, общие папки, ресурсы гипервизора (память, ядра) и сценарии автоматической настройки при запуске.
* Makefile — файл автоматизации сборок: задаёт переменные и именованные цели с командами для проверки, сборки образа, добавления box-файла, запуска машин и очистки временных файлов, а также отмечает цели, не соответствующие файлам на диске.
