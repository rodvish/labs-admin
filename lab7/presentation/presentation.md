---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 7
subtitle: Расширенные настройки межсетевого экрана
author:
  - Вишняков Родион Сергеевич
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 10 декабря 2026

## i18n babel
babel-lang: russian
babel-otherlangs: english

## Formatting pdf
toc: false
toc-title: Содержание
slide_level: 2
aspectratio: 169
section-titles: true
theme: Madrid
---

# Цели и задачи работы

## Цель лабораторной работы

Получить навыки настройки межсетевого экрана в Linux в части переадресации портов и настройки Masquerading.

# Процесс выполнения лабораторной работы

## Запуск ВМ server через vagrant up server (с предупреждением об IP, оканчивающемся на .1, настройкой nat и intnet, пробросом порта 2222 -> 22, выполнением провижионера common hostname), вход по vagrant ssh server и переход в root (sudo -i)

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Копирование шаблона /usr/lib/firewalld/services/ssh.xml в /etc/firewalld/services/ssh-custom.xml и изменение порта в XML-описании службы с 22 на 2022

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Вывод списка доступных в firewalld служб командой firewall-cmd --get-services до перезагрузки конфигурации (новая служба ssh-custom ещё не подхвачена)

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Выполнение firewall-cmd --reload, повторный вывод firewall-cmd --get-services (служба ssh-custom появилась в списке) и проверка активных служб в текущей зоне через firewall-cmd --list-services

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Добавление службы ssh-custom в текущую конфигурацию и постоянно (--permanent) с последующим firewall-cmd --reload и проверкой firewall-cmd --list-services.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Запуск ВМ client через vagrant up client (с сообщением об ошибке при изменении eth1.nmconnection, но активацией соединений), вход по vagrant ssh client, а на стороне server — перезагрузка firewalld и добавление проброса порта 2022/tcp -> 22 (--add-forward-port)

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Проверка подключения по SSH на нестандартный порт 2022 к vagrant@server.rsvishnyakov.net (ssh -p 2022 vagrant@server.rsvishnyakov.net) с успешным входом в систему

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Проверка параметров net.*forwarding (sysctl -a | grep forward), включение net.ipv4.ip_forward = 1 через /etc/sysctl.d/90-forward.conf, добавление маскарадинга (--add-masquerade --permanent) в зоне public и перезагрузка firewalld
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## На узле client показана попытка ssh vagrant@192.168.1.2 (ошибка проверки ключа хоста из-за несовпадения с записью [server.rsvishnyakov.net]:2022), неудачный синтаксис ping -c 4.8.8.8.8 и успешный ping -c 4 ya.ru (проверка выхода в сеть через NAT/маскарадинг на server)

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Создание каталогов в /vagrant/provision/server/firewall/, копирование ssh-custom.xml и 90-forward.conf, создание firewall.sh с правами +x и запись в него скрипта автоматической настройки конфигов, правил firewalld и контекстов SELinux (restorecon -vR /etc)

![10](image/10.jpg){ #fig:001 width=70% height=70% }

## Показан фрагмент Vagrantfile со строгим порядком выполнения shell-провижионеров (preserve_order: true) для виртуальной машины server: server dns (provision/server/dns.sh), server dummy (provision/server/01-dummy.sh), server mysql (provision/server/mysql.sh), server firewall (provision/server/firewall.sh) и server http (provision/server/http.sh)

![11](image/11.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы получили навыки настройки межсетевого экрана в Linux в части переадресации портов и настройки Masquerading.
