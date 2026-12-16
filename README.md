# Домашнее задание №4 «Работа с roles»

## Описание

Playbook предназначен для установки и настройки ClickHouse,
Vector и LightHouse на трёх виртуальных машинах Ubuntu в Yandex Cloud.

Для каждого компонента используется отдельная роль.
Установка Nginx выполняется через pre_tasks.
Зависимости и версии ролей указаны в requirements.yml.

## Репозитории

- [Основной playbook](https://github.com/lackerok/rab_roles)
- [Vector Role](https://github.com/lackerok/vector-role)
- [LightHouse Role](https://github.com/lackerok/lighthouse-role)
- [ClickHouse Role](https://github.com/AlexeySetevoi/ansible-clickhouse)

## Версии ролей

ClickHouse 1.13

Vector 1.0.0

LightHouse 1.0.0

## Установка и запуск

```bash
cd playbook
ansible-galaxy role install -r requirements.yml -p roles
ansible-playbook -i inventory/prod.yml site.yml
```

Для запуска необходимо указать актуальные IP-адреса
и путь к SSH-ключу в inventory/prod.yml.

## Результаты выполнения

### Установка ролей через Ansible Galaxy

<img width="937" height="374" alt="01_roles png" src="https://github.com/user-attachments/assets/b7528648-5a6e-41f0-b887-83326e1fc8de" />

### Проверка синтаксиса и списка хостов

<img width="933" height="428" alt="02_syntax_check png" src="https://github.com/user-attachments/assets/8b1b8fce-59b0-4e62-bf4f-60f6d8256bd6" />

### Пробный запуск playbook с флагом --check

<img width="899" height="187" alt="03_playbook_check" src="https://github.com/user-attachments/assets/69684225-92c6-432d-806f-200fc46a1142" />

Пробный запуск выполнен успешно на всех трёх хостах.
Ошибок подключения и выполнения задач не обнаружено.
