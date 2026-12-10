---
## Front matter
title: "Отчёт по лабораторной работе 2"
subtitle: "Настройка DNS-сервера"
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

Приобретение практических навыков по установке и конфигурированию DNS-сервера, усвоение принципов работы системы доменных имён.

# Выполнение лабораторной работы

Отредактирован /etc/named.conf, перезапущена служба named и выполнен запрос dig @127.0.0.1 www.yandex.ru, вернувший NOERROR и три A-записи (77.88.55.88, 77.88.44.55, 5.255.255.77)

![1](image/1.jpg){ #fig:001 width=70% height=70% }

В интерактивном режиме nmcli для интерфейса eth0 задан DNS 127.0.0.1 и игнорирование авто-DNS, перезапущен NetworkManager и открыт сервис dns в firewalld (временно и постоянно)

![2](image/2.jpg){ #fig:002 width=70% height=70% }

В редакторе nano открыт файл /etc/named/rodvish.net с описанием прямой зоны rodvish.net (master/fz/rodvish.net) и обратной зоны 1.168.192.in-addr.arpa (master/rz/192.168.1), где пока запрещены обновления (allow-update { none; };

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Добавлена строка подключения /etc/named/rodvish.net в /etc/named.conf, дважды открывался файл зон для редактирования и созданы каталоги /var/named/master/fz и /var/named/master/rz.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Показано сохранение в nano файла прямой зоны /var/named/master/fz/rodvish.net с записями SOA, NS, A (192.168.1.1) для server и ns
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Показано редактирование в nano файла обратной зоны /var/named/master/rz/192.168.1 с записями SOA, NS, A и PTR (server.rodvish.net., ns.rodvish.net.)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Выделена последовательность команд для применения настроек: смена владельца named:named на /etc/named и /var/named, восстановление контекстов SELinux (restorecon), включение параметра SELinux named_write_master_zones и перезапуск named

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Выполнены проверки работы DNS командами dig ns.rodvish.net, host -l rodvish.net, host -a rodvish.net, host -t A rodvish.net и host -t PTR 192.168.1.1 — все записи разрешаются корректно
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

Скопированы конфиги и файлы зон BIND в каталог провижионинга /vagrant/provision/server/dns/ и создан исполняемый скрипт dns.sh, автоматизирующий установку пакетов, копирование конфигов, настройку прав, SELinux, firewalld, DNS на eth0 и запуск named

![9](image/9.jpg){ #fig:001 width=70% height=70% }

Показан фрагмент Vagrantfile в редакторе с настройкой приватной сети (192.168.1.1), блока virtualbox и подключением shell-провижионеров provision/server/dns.sh и provision/server/01-dummy.sh

![10](image/10.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по установке и конфигурированию DNS-сервера, усвоили принципы работы системы доменных имён.

# Контрольные вопросы

1. Что такое DNS?
Распределённая система доменных имён, преобразующая понятные человеку имена узлов и доменов в IP-адреса и обратно.

2. Каково назначение кэширующего DNS-сервера?
Временно сохраняет ответы на выполненные DNS-запросы, чтобы ускорять последующие обращения клиентов и снижать нагрузку на внешние DNS-серверы и сеть.

3. Чем отличается прямая DNS-зона от обратной?
Прямая зона сопоставляет доменные имена IP-адресам (записи `A`, `AAAA`), а обратная зона — IP-адреса доменным именам (записи `PTR`).

4. В каких каталогах и файлах располагаются настройки DNS-сервера? Кратко охарактеризуйте, за что они отвечают.
В RHEL/Rocky Linux (BIND): `/etc/named.conf` — главный конфиг демона; `/etc/named/` — дополнительные конфиги зон, ключи (`keys/`) и политики; `/var/named/` (включая подкаталоги зон, например `master/`) — файлы самих зон и корневых подсказок

5. Что указывается в файле resolv.conf?
IP-адреса DNS-серверов (`nameserver`), домены поиска (`search` / `domain`) и параметры работы резолвера (`options`).

6. Какие типы записи описания ресурсов есть в DNS и для чего они используются?
`A` / `AAAA` — IPv4/IPv6-адрес узла; `PTR` — обратное имя для IP-адреса; `NS` — авторитетный сервер имён зоны; `MX` — почтовый сервер домена; `CNAME` — каноническое имя (псевдоним); `SOA` — параметры зоны и серийный номер; `TXT` — текстовые данные (SPF, DKIM и др.).

7. Для чего используется домен in-addr.arpa?
Для организации обратного разрешения IPv4-адресов в доменные имена с записью октетов IP-адреса в обратном порядке.

8. Для чего нужен демон named?
Реализует службу DNS-сервера BIND: обрабатывает запросы клиентов, отвечает за свои зоны и/или выполняет рекурсию и кэширование.

9. В чём заключаются основные функции slave-сервера и master-сервера?
Master-сервер хранит эталонную копию зоны и принимает изменения/динамические обновления; slave-сервер (secondary) реплицирует зону с master-сервера и обеспечивает отказоустойчивость при ответах на запросы.

10. Какие параметры отвечают за время обновления зоны?
В записи `SOA`: `refresh` (интервал проверки обновлений ведомым сервером), `retry` (повтор запроса при ошибке), `expire` (срок актуальности зоны без связи с master) и `minimum` (TTL для отрицательных ответов/кэша по умолчанию), а также TTL самих записей.

11. Как обеспечить защиту зоны от скачивания и просмотра?
Запретить передачу зоны (`allow-transfer { none; };` или только доверенным slave-серверам), ограничить запросы/рекурсию (`allow-query`, `allow-recursion`), при необходимости использовать TSIG-ключи.

12. Какая запись RR применяется при создании почтовых серверов?
Запись `MX` (Mail eXchanger) с указанием приоритета и имени почтового сервера (дополнительно в DNS настраивают `A`/`AAAA`, `PTR` и `TXT` для SPF/DKIM/DMARC).

13. Как протестировать работу сервера доменных имён?
Утилитами `dig`, `host` или `nslookup` (проверка прямых и обратных запросов, `NS`/`SOA`/`MX`, указание конкретного DNS-сервера), а также `named-checkconf` и `named-checkzone` для проверки конфигурации и файлов зон.

14. Как запустить, перезапустить или остановить какую-либо службу в системе?
Через `systemctl`: `systemctl start <служба>`, `systemctl restart <служба>`, `systemctl stop <служба>` (также `enable`/`disable` для автозагрузки и `status` для проверки состояния).

15. Как посмотреть отладочную информацию при запуске какого-либо сервиса или службы?
Посмотреть вывод и логи юнита через `systemctl status <служба>` и `journalctl -u <служба> -xe` (либо запустить сервис/демон в режиме отладки с флагом `-d`/`-g`/повышенным уровнем логирования, если поддерживается).

16. Где храниться отладочная информация по работе системы и служб? Как её посмотреть?
Управляется `systemd-journald` (журнал в `/run/log/journal/` или `/var/log/journal/`) и текстовыми логами в `/var/log/` (например, `/var/log/messages`, `/var/log/secure`). Смотрят через `journalctl` (с фильтрами по юниту `-u`, времени `--since`, слежением `-f`) или читая файлы в `/var/log/`.

17. Как посмотреть, какие файлы использует в своей работе тот или иной процесс? Приведите несколько примеров.
Утилитами `lsof` и `fuser` (или через `/proc/<PID>/fd`):

* `lsof -p <PID>` — все открытые файлы и дескрипторы процесса по PID;
* `lsof -u named` — файлы, открытые процессами пользователя `named`;
* `lsof /var/log/messages` — процессы, использующие конкретный файл.

18. Приведите несколько примеров по изменению сетевого соединения при помощи командного интерфейса nmcli.

* `nmcli connection modify "eth0" ipv4.dns "127.0.0.1"` — задать DNS-сервер;
* `nmcli connection modify "eth0" ipv4.ignore-auto-dns yes` — игнорировать DNS от DHCP;
* `nmcli connection up "eth0"` — применить настройки и активировать соединение.

19. Что такое SELinux?
Модуль безопасности ядра Linux, реализующий принудительный контроль доступа (MAC) на основе политик и меток независимо от прав обычных пользователей и `root`.

20. Что такое контекст (метка) SELinux?
Набор атрибутов безопасности (обычно `пользователь:роль:тип:уровень`), привязанный к объектам (файлам, каталогам, портам) и субъектам (процессам) для проверки разрешений по политике.

21. Как восстановить контекст SELinux после внесения изменений в конфигурационные файлы?
Утилитой `restorecon` (например, `restorecon -Rv /etc/named /var/named`) на основе правил контекстов файловой системы.

22. Как создать разрешающие правила политики SELinux из файлов журналов, содержащих сообщения о запрете операций?
С помощью `audit2allow` (из пакета `policycoreutils-python-utils`): проанализировать записи `AVC` из журнала/аудита и сгенерировать модуль политики (`ausearch -m avc -ts recent | audit2allow -M <имя_модуля>` и `semodule -i <имя_модуля>.pp`), предварительно убедившись, что блокировка не вызвана ошибкой конфигурации.

23. Что такое булевый переключатель в SELinux?
Параметр политики (`boolean`), включающий или отключающий (`on`/`off` или `1`/`0`) определённый набор правил SELinux без пересборки политики.

24. Как посмотреть список переключателей SELinux и их состояние?
Командой `getsebool -a` (или `semanage boolean -l`).

25. Как изменить значение переключателя SELinux?
Командой `setsebool <имя_переключателя> on|off` (временно до перезагрузки) или с флагом `-P` (`setsebool -P <имя_переключателя> on|off`) для сохранения в постоянной политике.
