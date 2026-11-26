---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 16
subtitle: Базовая защита от атак типа «brute force»
author:
  - Вишняков Родион Сергеевич
institute:
  - Российский университет дружбы народов, Москва, Россия
date: 25 ноября 2026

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

Получить навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».

# Процесс выполнения лабораторной работы

## Установка и первичная настройка fail2ban на сервере. Завершена установка пакетов fail2ban, служба добавлена в автозагрузку и запущена (systemctl enable --now fail2ban), создан конфигурационный файл /etc/fail2ban/jail.d/customisation.local с временем блокировки 3600 секунд и защитой для sshd (порты ssh и 2022), sshd-ddos и selinux-ssh; после перезапуска службы по журналу /var/log/fail2ban.log подтверждён запуск этих правил.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Расширение защиты на веб-сервер и почтовые службы. В файл /etc/fail2ban/jail.d/customisation.local добавлены секции фильтров для Apache (apache-auth, apache-badbots, apache-noscript, apache-overflows, apache-nohome, apache-botsearch, apache-fakegooglebot, apache-modsecurity, apache-shellshock) и почтовых сервисов (postfix, postfix-rbl, dovecot, postfix-sasl), выполнен перезапуск fail2ban и проверен журнал /var/log/fail2ban.log.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Проверка активных правил и изменение лимита попыток входа на сервере. Командой fail2ban-client status подтверждена работа 16 изоляторов (jails), проверен исходный статус изолятора sshd (0 блокировок), после чего для тестирования установлен лимит в 2 неудачные попытки (fail2ban-client set sshd maxretry 2).

![3](image/3.jpg){ #fig:002 width=70% height=70% }

##  Имитация атаки подбора пароля с клиентской ВМ. Выполняется подключение ssh rsvishnyakov@192.168.1.1 с преднамеренным многократным вводом неверного пароля (Permission denied).

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Проверка срабатывания блокировки и ручная разблокировка клиента на сервере. Вывод fail2ban-client status sshd фиксирует 3 неудачные попытки и блокировку клиентского адреса 192.168.1.2 (Currently banned: 1), после чего командой fail2ban-client set sshd unbanip 192.168.1.2 блокировка снимается и повторной проверкой подтверждается пустой список заблокированных IP.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Настройка и проверка «белого списка» (ignoreip). На сервере (нижнее окно) в /etc/fail2ban/jail.d/customisation.local добавлена строка ignoreip = 127.0.0.1/8 192.168.1.2 и перезапущена служба fail2ban. На клиенте (верхнее окно) повторно выполнены неудачные попытки входа по SSH, однако итоговая проверка fail2ban-client status sshd на сервере показывает отсутствие зафиксированных нарушений и блокировок (Currently banned: 0).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Создание скрипта автоматизации Vagrant на сервере. Файл customisation.local скопирован в /vagrant/provision/server/protect/etc/fail2ban/jail.d/, создан и сделан исполняемым (chmod +x) скрипт /vagrant/provision/server/protect.sh для установки epel-release и fail2ban, копирования конфигурации, восстановления контекстов SELinux и запуска службы.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Редактирование Vagrantfile на хост-машине. В блок конфигурации виртуальной машины server добавлен вызов провижининга server protect с указанием пути provision/server/protect.sh.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы получили навыки работы с программным средством Fail2ban для обеспечения базовой защиты от атак типа «brute force».
