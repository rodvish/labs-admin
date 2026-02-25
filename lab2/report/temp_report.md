---
## Front matter
title: "Отчёт по лабораторной работе 2"
subtitle: "Дискреционное разграничение прав в Linux. Основные атрибуты"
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

Получение практических навыков работы в консоли с атрибутами файлов, закрепление теоретических основ дискреционного разграничения доступа в современных системах с открытым кодом на базе ОС Linux1.

# Выполнение лабораторной работы

Создали учётную запись пользователя guest и задали пароль

![Учетная запись](image/01.png){ #fig:001 width=70% height=70% }

Определили директорию, уточнили имя моего пользователя, его группу, а также группы, куда входит пользователь и сравнили команду id с командой groups

![Пользователь](image/02.png){ #fig:002 width=70% height=70% }

Просмотрели файл /etc/passwd

![Просмотр файла](image/03.png){ #fig:003 width=70% height=70% }

Использовали команду grep, дабы уместить всё на экране монитора, далее определили существующие в системе директории

![Директории](image/04.jpg){ #fig:004 width=70% height=70% }

Проверили, какие расширенные атрибуты установлены на поддиректориях, находящихся в директории /home, создали поддиректорию dir1 и безуспешно попытались определить какие права доступа и расширенные атрибуты были выставлены на директорию dir1

![Поддиректория](image/05.png){ #fig:005 width=70% height=70% }

Сняли с директории dir1 все атрибуты 

![Директория dir1](image/06.png){ #fig:006 width=70% height=70% }

Попытались создать в директории dir1 файл file1

![Попытка создать файл](image/07.jpg){ #fig:007 width=70% height=70% }

Заполнил таблицу «Установленные права и разрешённые действия»

![Таблица](image/08.png){ #fig:008 width=70% height=70% }

Заполнил таблицу "Минимальные права для совершения операций"

![Таблица](image/09.jpg){ #fig:009 width=70% height=70% }

# Вывод

Мы получили практические навыкы работы в консоли с атрибутами файлов, закрепление теоретических основ дискреционного разграничения доступа в современных системах с открытым кодом на базе ОС Linux1.

