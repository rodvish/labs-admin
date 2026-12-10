---
## Front matter
title: "Отчёт по лабораторной работе 5"
subtitle: "Расширенная настройка HTTP-сервера Apache"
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

Приобретение практических навыков по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP.

# Выполнение лабораторной работы

Создание каталогов и установка утилиты openssl через пакетный менеджер dnf.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

Интерактивный ввод данных для генерации самоподписанного SSL-сертификата

![2](image/2.jpg){ #fig:002 width=70% height=70% }

Настройка виртуального хоста Apache для работы по HTTPS с перенаправлением с порта 80 на 443

![3](image/3.jpg){ #fig:002 width=70% height=70% }

Открытие HTTPS-порта в брандмауэре, проверка модуля mod_ssl и перезапуск веб-сервера.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

Создание тестового файла index.php, настройка прав доступа, контекстов SELinux и перезапуск Apache.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

Открытие нашего веб-сервера в браузере

![6](image/6.jpg){ #fig:002 width=70% height=70% }

Внесение изменений в настройки внутреннего окружения виртуальной машины

![7](image/7.jpg){ #fig:003 width=70% height=70% }

Обновление скрипта автоматизации
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

# Вывод

Мы приобрели практические навыки по расширенному конфигурированию HTTP-сервера Apache в части безопасности и возможности использования PHP.

# Контрольные вопросы

1. В чём отличие HTTP от HTTPS?
HTTP передаёт данные в открытом текстовом виде и по умолчанию использует порт 80/TCP, тогда как HTTPS — это тот же протокол HTTP, поверх которого добавлено шифрование и проверка подлинности через TLS (ранее SSL), обычно на порту 443/TCP. За счёт этого при HTTPS злоумышленник в канале связи не может прочитать или незаметно изменить передаваемые данные и сложнее подменить сам сервер.

2. Каким образом обеспечивается безопасность контента веб-сервера при работе через HTTPS?
Безопасность обеспечивается механизмами протокола TLS:

    Шифрование трафика: данные между клиентом и сервером шифруются (обычно с использованием симметричного сеансового ключа, согласованного через асимметричную криптографию или ECDHE), поэтому перехваченный контент нельзя прочитать.

    Аутентификация сервера и проверка целостности: сервер предъявляет TLS-сертификат с открытым ключом и доменным именем, клиент проверяет подпись сертификата и целостность каждого пакета через MAC/AEAD (например, GCM), что защищает от подмены и модификации контента на пути от сервера к браузеру.

3. Что такое сертификационный центр? Приведите пример.
Сертификационный центр (Certificate Authority, CA) — это доверенная организация или служба, которая проверяет заявителя и выпускает/подписывает цифровые сертификаты (например, в формате X.509), связывающие открытый ключ и доменное имя с подписью CA. Клиенты доверяют сайту по HTTPS, если его сертификат подписан центром из их списка доверенных корневых CA. Примеры: Let’s Encrypt, DigiCert, GlobalSign (а также внутренний корпоративный CA, например на базе openssl или FreeIPA/Active Directory).
