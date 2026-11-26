---
## Front matter
lang: ru-RU
title: Презентация по лабораторной работе 14
subtitle: Настройка файловых служб Sambа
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

Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Процесс выполнения лабораторной работы

## Базовая настройка Samba на сервере. Создана группа sambagroup (GID 1010) с добавлением пользователя rsvishnyakov, подготовлена общая директория /srv/sambashare с правами для группы, в /etc/samba/smb.conf добавлены рабочая группа RSVIS-NET и ресурс [sambashare], а также выполнена проверка синтаксиса конфигурации командой testparm.

![1](image/1.jpg){ #fig:001 width=70% height=70% }

## Запуск службы Samba и локальная проверка доступности ресурса. Служба smb запущена, добавлена в автозагрузку (systemctl enable) и проверена (active (running)), а команда smbclient -L //server подтвердила наличие опубликованного ресурса sambashare.

![2](image/2.jpg){ #fig:002 width=70% height=70% }

## Просмотр описания службы Samba для межсетевого экрана. Открыт файл /usr/lib/firewalld/services/samba.xml, в котором определены используемые TCP-порты 139 и 445, а также зависимость от службы samba-client.

![3](image/3.jpg){ #fig:002 width=70% height=70% }

## Настройка безопасности и учётной записи Samba на сервере. В firewalld разрешён сервис samba, для каталога /srv/sambashare назначен контекст SELinux samba_share_t и включён переключатель samba_export_all_rw, создан тестовый файл rsvishnyakov@server.txt от имени пользователя rsvishnyakov, а сам пользователь добавлен в базу паролей Samba командой smbpasswd -L -a.

![4](image/4.jpg){ #fig:003 width=70% height=70% }

## Просмотр описания клиентской службы Samba для межсетевого экрана. Показано содержимое файла /usr/lib/firewalld/services/samba-client.xml с указанием UDP-порта 138 и включения сервиса netbios-ns.
 
![5](image/5.jpg){ #fig:001 width=70% height=70% }

## Настройка Samba-клиента и проверка доступных ресурсов сервера. Завершена установка пакетов cifs-utils и samba-client, в firewalld открыта служба samba-client, создана группа sambagroup с пользователем rsvishnyakov, задана рабочая группа RSVIS-NET в /etc/samba/smb.conf и выполнена проверка ресурсов //192.168.1.1 через smbclient -L (анонимно и от имени пользователя rsvishnyakov).

![6](image/6.jpg){ #fig:002 width=70% height=70% }

## Монтирование общего ресурса и настройка автомонтирования на клиенте. Создана точка монтирования /mnt/samba, выполнено ручное монтирование //192.168.1.1/sambashare с созданием тестового файла rsvishnyakov@client.txt, создан защищённый файл учётных данных /etc/samba/smbusers (chmod 600) и добавлена запись CIFS с опцией _netdev в /etc/fstab; после указания корректного пароля команда mount -a успешно примонтировала ресурс, и ls -l /mnt/samba отобразил оба файла.

![7](image/7.jpg){ #fig:003 width=70% height=70% }

## Проверка автоматического монтирования после перезагрузки клиента. Выполнена перезагрузка клиентской ВМ (reboot), повторное подключение по vagrant ssh client и проверка содержимого /mnt/samba, подтвердившая сохранность подключения и доступность обоих тестовых файлов.
 
![8](image/8.jpg){ #fig:001 width=70% height=70% }

## Создание скрипта автоматизации Vagrant для сервера. Конфигурация /etc/samba/smb.conf скопирована в /vagrant/provision/server/smb/etc/samba/, создан исполняемый скрипт provision/server/smb.sh для автоматической установки пакетов, настройки межсетевого экрана, пользователей, каталога /srv/sambashare, SELinux и запуска smb, проверены права доступа на файл.

![9](image/9.jpg){ #fig:001 width=70% height=70% }

## Создание скрипта автоматизации Vagrant для клиента. Файлы smb.conf и smbusers скопированы в /vagrant/provision/client/smb/etc/samba/, создан исполняемый скрипт provision/client/smb.sh для установки клиентских пакетов, настройки firewalld, группы, записи в /etc/fstab и монтирования ресурса, проверены права на выполнение скрипта.

![10](image/10.jpg){ #fig:001 width=70% height=70% }

## Редактирование Vagrantfile на хост-машине. В блоки конфигурации виртуальных машин server и client добавлены разделы провижининга "SMB server" и "SMB client" для автоматического запуска скриптов provision/server/smb.sh и provision/client/smb.sh при развёртывании окружения.

![11](image/11.jpg){ #fig:001 width=70% height=70% }

# Выводы по проделанной работе

## Вывод

Мы приобрели навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB.
