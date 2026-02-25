---
## Front matter
title: "Отчёт по лабораторной работе 3"
subtitle: "Дискреционное разграничение прав в Linux. Два пользователя"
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

Получение практических навыков работы в консоли с атрибутами файлов для групп пользователей.

# Выполнение лабораторной работы

Создаю учетную запись пользователя guest2

![Учетная запись](image/01.png){ #fig:001 width=70% height=70% }

Для обоих пользователей командой pwd определяю директорию в которой нахожусь, уточняю имя моего пользователя, его группу, кто входит в неё и к каким группам принадлежит он сам, определяю в какие группы входят пользователи guest и guest2, сравниваю вывод команды groups с выводом команд id -Gn и id -G.

![Guest](image/02.png){ #fig:002 width=70% height=70% }

![Guest2](image/03.png){ #fig:003 width=70% height=70% }

Сравниваю полученную информацию с содержимым файла /etc/group. Просматриваю файл

![Файл](image/04.png){ #fig:004 width=70% height=70% }

От имени пользователя guest2 выполняю регистрацию пользователя guest2 в группе guest

![Guest2](image/05.png){ #fig:005 width=70% height=70% }

От имени пользователя guest меняю права директории /home/guest, разрешив все действия для пользователей группы. От имени пользователя guest снимаю с директории /home/guest/dir1 все атрибуты и проверяю правильность снятия атрибут

![Guest](image/06.png){ #fig:006 width=70% height=70% }

Заполняю таблицу 3.1(Меняя атрибуты у директории dir1 и файла file1 от имени пользова-
теля guest и делая проверку от пользователя guest2)

![Таблица 3.1](image/07.png){ #fig:007 width=70% height=70% }

![Таблица 3.1](image/08.png){ #fig:008 width=70% height=70% }

![Таблица 3.1](image/09.png){ #fig:009 width=70% height=70% }

![Таблица 3.1](image/10.png){ #fig:010 width=70% height=70% }

![Таблица 3.1](image/11.png){ #fig:011 width=70% height=70% }

![Таблица 3.1](image/12.png){ #fig:012 width=70% height=70% }

Получившаяся таблица 3.1

![Таблица 3.1](image/13.png){ #fig:013 width=70% height=70% }
 
Получившаяся таблица 3.2

![Таблица 3.2](image/14.png){ #fig:014 width=70% height=70% }

# Вывод

Мы получили практические навыки работы в консоли с атрибутами файлов для групп пользователей.

