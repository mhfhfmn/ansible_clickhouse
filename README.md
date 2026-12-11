# Ansible Playbook: ClickHouse + Vector

Playbook для автоматической установки и настройки ClickHouse (аналитическая СУБД) и Vector (сборщик логов) на хостах с RedHat-совместимыми ОС (RHEL/CentOS/Rocky/AlmaLinux).

## Что делает playbook

Playbook состоит из двух play:

1. Install Clickhouse (тег: clickhouse)

Выполняется на хостах группы clickhouse:

- Скачивает RPM-пакеты ClickHouse (client, server, common-static) с официального репозитория.

- Устанавливает пакеты через yum (с отключённой проверкой GPG-подписи для common-static).

- Запускает и включает службу clickhouse-server.

- Настраивает listen_host на 0.0.0.0 через файл /etc/clickhouse-server/config.d/listen.xml (чтобы ClickHouse принимал подключения с других хостов).

- Открывает порт 8123/tcp в firewalld для HTTP-интерфейса (используется Vector).

- Создаёт базу данных logs (тег db).

- Создает таблицу logs.vector_logs, если такая отсутствует

2. Install Vector (тег: vector)

Выполняется на хостах группы vector:

- Скачивает архив Vector (vector-<version>-x86_64-unknown-linux-musl.tar.gz) с официального CDN (с повторными попытками при сетевых сбоях).

- Распаковывает архив во временную директорию.

- Копирует бинарник в /usr/bin/vector.

- Создаёт директорию конфигурации /etc/vector.

- Деплоит конфигурацию из Jinja2-шаблона vector.yaml.j2 в /etc/vector/vector.yaml.

- Создаёт systemd unit-файл /etc/systemd/system/vector.service.

- Запускает и включает службу vector.

## Параметры (переменные)
Переменные хранятся в group_vars/:

1. group_vars/clickhouse/vars.yml

| Переменная | Значение по умолчанию | Описание |
|------------|-----------------------|----------|
| clickhouse_version | "22.3.3.44" | Версия ClickHouse для установки |
| clickhouse_packages | [clickhouse-client, clickhouse-server, clickhouse-common-static] | Список пакетов для скачивания |
| ansible_ssh_common_args | '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null' | Отключения проверки fingerprint |

2. group_vars/vector/vars.yml

| Переменная | Значение по умолчанию | Описание |
|------------|-----------------------|----------|
| vector_version | "0.62.0" | Версия Vector для установки |
| vector_config_dir | "/etc/vector" | Директория для конфигурации Vector |
| vector_data_dir | "/var/lib/vector" | Директория для данных Vector |

## Теги

| Тег | Что запускает | Пример использования |
|-----|---------------|----------------------|
| clickhouse | Весь play установки ClickHouse (включая создание БД) | `ansible-playbook site.yml --tags clickhouse` |
| vector | Весь play установки Vector | `ansible-playbook site.yml --tags vector` |
| db_create | Только задачу создания базы данных logs | `ansible-playbook site.yml --tags db_create` |

## Inventory

Файл inventory: `inventory/prod.yml`

Playbook ожидает две группы хостов:

| Группа | Назначение | Пример хоста |
|---|---|---|
| `clickhouse` | Хосты для установки ClickHouse | `clickhouse-01` |
| `vector` | Хосты для установки Vector | `vector-01` |

Пример `inventory/prod.yml`:

```yaml
clickhouse:
  hosts:
    clickhouse-01:
      ansible_host: 10.100.0.154
      ansible_user: root
      ansible_password: SecretPass
      ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'

vector:
  hosts:
    vector-01:
      ansible_host: 10.100.0.148
      ansible_user: root
      ansible_password: SecretPass
      ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null'
```

### Параметры подключения

| Параметр | Описание |
|----------|----------|
| ansible_host | IP-адрес или DNS-имя хоста |
| ansible_user | Пользователь для SSH-подключения (в примере — root) |
| ansible_password | Пароль пользователя которым ansible подключается к managed host. Используется, если не настроена аутентификация по SSH-ключу. **Не рекомендуется хранить в открытом виде** — для production используйте Ansible Vault или SSH-ключи.
| ansible_ssh_common_args |	Дополнительные аргументы SSH. В примере: `-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null` — отключает проверку ключа хоста и не сохраняет его в known_hosts. Используется для тестовых окружений, чтобы избежать ошибок при первом подключении к новым хостам. Не рекомендуется для production — снижает защиту от MITM-атак. |

#### Примечание

Хранение ansible_password в открытом виде в инвентаре допустимо только для тестовых стендов. В production используйте Ansible Vault для шифрования паролей или настройте аутентификацию по SSH-ключам (ansible_ssh_private_key_file).

## Запуск

### Предварительные требования

- Ansible 2.10+
- Коллекция ansible.posix (для модуля firewalld): `ansible-galaxy collection install ansible.posix`
- Хосты в инвентаре inventory/prod.yml с настроенным SSH-доступом

### Полный запуск

`ansible-playbook -i inventory/prod.yml site.yml`

### Запуск только ClickHouse

`ansible-playbook -i inventory/prod.yml site.yml --tags clickhouse`

### Запуск только Vector

`ansible-playbook -i inventory/prod.yml site.yml --tags vector`

### Создание базы данных logs и таблицы logs.vector_logs

`ansible-playbook -i inventory/prod.yml site.yml --tags db_create`
