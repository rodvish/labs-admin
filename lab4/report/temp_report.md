---
## Front matter
title: "Отчёт по лабораторной работе 4"
subtitle: "Дискреционное разграничение прав в Linux. Расширенные атрибуты"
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

Получение практических навыков работы в консоли с расширенными атрибутами файлов.

# Выполнение лабораторной работы

Попытался определить расширенные атрибуты файла,попытался установить на файл права, разрешающие чтение и запись для владельца файла, попытался установить на файл расширенный атрибут a от имени пользователя guest

![Guest](image/01.png){ #fig:001 width=70% height=70% }

Повысил права на третьей консоли, установил расширенный атрибут a на файл от имени суперпользователя, выполнил чтение файла, попытался стереть имеющуюся в нем информацию и удалить файл

![file1](image/02.png){ #fig:002 width=70% height=70% }

Создал файл и попытался установить на него права

![file1](image/03.png){ #fig:003 width=70% height=70% }

Снял расширенный атрибут a с файла от имени суперпользователя и повторил операции, которые мне ранее не удавалось выполнить

![Атрибут](image/04.png){ #fig:004 width=70% height=70% }

Повторил мои действия по шагам, заменив атрибут «a» атрибутом «i»

![Замена атрибута](image/05.png){ #fig:005 width=70% height=70% }

# Вывод

Мы получили практические навыки работы в консоли с расширенными атрибутами файлов.
