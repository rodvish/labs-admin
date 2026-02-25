---
## Front matter
title: "Отчёт по лабораторной работе 5"
subtitle: "Дискреционное разграничение прав в Linux. Исследование влияния дополнительных атрибутов"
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

Изучение механизмов изменения идентификаторов, применения SetUID- и Sticky-битов. Получение практических навыков работы в консоли с дополнительными атрибутами. Рассмотрение работы механизма смены идентификатора процессов пользователей, а также влияние бита Sticky на запись и удаление файлов.

# Выполнение лабораторной работы

Создали программу simpleid.c, после скомплилировали программу и убедились, что файл программы создан, выполнили программу simpleid, выполнили системную программу id.

![simpleid.c](image/1.png){ #fig:001 width=70% height=70% }

Код программы

![simpleid.c](image/2.png){ #fig:002 width=70% height=70% }

Усложнили программу, добавив вывод действительных идентификаторов, после скомпилировали и запустили simpleid2.c, от имени суперпользователя выполнили следующие команды, выполнили проверку правильности установки новых атрибутов и смены владельца файла simpleid2, запустили simpleid2 и id, и сравнили результаты

![simpleid2.c](image/3.png){ #fig:003 width=70% height=70% }

Код программы

![simpleid2.c](image/4.png){ #fig:004 width=70% height=70% }

Проделали те же самые действия относительно SetGID-бит

![SetGID-бит](image/5.png){ #fig:005 width=70% height=70% }

Проделали те же самые действия относительно SetGID-бит

![SetGID-бит](image/6.png){ #fig:005 width=70% height=70% }

Код программы

![SetGID-бит](image/7.png){ #fig:005 width=70% height=70% }

Создали программу readfile.c, откомпилировали её, сменили владельца и изменили права так, чтобы только суперпользователь смог прочитать его, а guest не мог, проверили, что пользователь guest не может прочитать файл readfile.c, сменили у программы readfile владельца и установите SetU’D-бит, проверили, может ли программа readfile прочитать файл readfile.

![readfile.c](image/8.png){ #fig:006 width=70% height=70% }

Код программы

![readfile.c](image/9.png){ #fig:006 width=70% height=70% }

Проверили, может ли программа readfile прочитать файл /etc/shadow

![readfile.c](image/10.png){ #fig:007 width=70% height=70% }

Выяснили, установлен ли атрибут Sticky на директории /tmp, от имени пользователя guest создайте файл file01.txt в директории /tmp со словом test, просмотрели атрибуты у только что созданного файла и разрешите чтение и запись для категории пользователей «все остальные

![file01](image/11.png){ #fig:007 width=70% height=70% }

От пользователя guest2 (не являющегося владельцем) попробовал прочитать файл /tmp/file01.txt, от пользователя guest2 попробовал дозаписать в файл /tmp/file01.txt слово test2, проверил содержимое файла, от пользователя guest2 попробовал записать в файл /tmp/file01.txt слово test3, стерев при этом всю имеющуюся в файле информацию, проверил содержимое файла, от пользователя guest2 попробовал удалить файл /tmp/file01.txt, повысил свои права до суперпользователя и выполнил после этого команду, снимающую атрибут t (Sticky-бит) с директории /tmp, покинул режим суперпользователя, от пользователя guest2 проверил, что атрибута t у директории /tmp нет

![file01](image/12.png){ #fig:007 width=70% height=70% }

Повторил предыдущие шаги

![file01](image/13.png){ #fig:008 width=70% height=70% }
 
Повысил свои права до суперпользователя и вернул атрибут t на директорию /tmp

![Права и атрибут](image/14.png){ #fig:010 width=70% height=70% }

# Вывод

Мы изучили механизмы изменения идентификаторов, применения SetUID- и Sticky-битов. Получили практические навыки работы в консоли с дополнительными атрибутами. Рассмотрели работы механизма смены идентификатора процессов пользователей, а также влияние бита Sticky на запись и удаление файлов.

