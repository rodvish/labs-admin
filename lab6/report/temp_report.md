---
## Front matter
title: "Отчёт по лабораторной работе 6"
subtitle: "Мандатное разграничение прав в Linux"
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

Развить навыки администрирования ОС Linux. Получить первое практическое знакомство с технологией SELinux1.
Проверить работу SELinx на практике совместно с веб-сервером Apache.

# Выполнение лабораторной работы

Вошли в систему с полученными учётными данными и убедились, что SELinux работает в режиме enforcing политики targeted

![SELinux](image/1.png){ #fig:001 width=70% height=70% }

Нашли веб-сервер Apache в списке процессов, определили его контекст безопасности и занесите эту информацию в отчёт, посмотрели текущее состояние переключателей SELinux для Apache

![Apache](image/2.png){ #fig:002 width=70% height=70% }

Посмотрели статистику по политике 

![Статистика](image/3.png){ #fig:003 width=70% height=70% }

Определили тип файлов и поддиректорий, находящихся в директории /var/www, определили тип файлов, находящихся в директории /var/www/html, определили круг пользователей, которым разрешено создание файлов в директории /var/www/html

![Файлы](image/4.png){ #fig:004 width=70% height=70% }

Создали от имени суперпользователя html-файл /var/www/html/test.html

![html-файл](image/5.png){ #fig:005 width=70% height=70% }

Обратились к файлу через веб-сервер

![Файл](image/8.png){ #fig:006 width=70% height=70% }

Проверили контекст файла и изменили его

![Контекст файла](image/9.png){ #fig:006 width=70% height=70% }

Проверили контекст файла снова

![Контекст файла](image/10.png){ #fig:007 width=70% height=70% }

Попробовал ещё раз получить доступ к файлу через веб-сервер

![Доступ к файлу](image/11.png){ #fig:007 width=70% height=70% }

Проанализировал ситуацию.Просмотрел log-файлы веб-сервера Apach.

![log-файлы](image/12.png){ #fig:007 width=70% height=70% }

В файле /etc/httpd/httpd.conf нашел строчку Listen 80 и заменил её на Listen 81

![/etc/httpd/httpd.conf](image/13.png){ #fig:008 width=70% height=70% }

Проанализировал лог-файлы

![лог-файлы](image/14.png){ #fig:009 width=70% height=70% }
 
Проанализировал лог-файлы

![лог-файлы](image/15.png){ #fig:009 width=70% height=70% }

Выполнил команду и убедился, что порт 81 появился в списке

![Порт 81](image/16.png){ #fig:009 width=70% height=70% }

Попробовал запустить веб-сервер Apache ещё раз, вернул контекст httpd_sys_cоntent__t к файлу /var/www/html/ test.html

![Apache](image/17.png){ #fig:009 width=70% height=70% }

Попробовал получить доступ к файлу через веб-сервер

![Доступ к файлу](image/18.png){ #fig:009 width=70% height=70% }

Исправил обратно конфигурационный файл apache, вернув Listen 80

![Listen 80](image/19.png){ #fig:009 width=70% height=70% }

Удалил привязку http_port_t к 81 порту, проверил, что порт 81 удалён, удалил файл /var/www/html/test.html

![Порт и файл](image/20.png){ #fig:009 width=70% height=70% }

# Вывод

Я Развил навыки администрирования ОС Linux. Получил первое практическое знакомство с технологией SELinux1.
Проверил работу SELinx на практике совместно с веб-сервером Apache.

