[Главы](README.md) / 04 · [English](04-ansible.en.md) · [Файлы](../ansible/)

# Управление узлами через Ansible

Установил Ansible Core 2.16.3 на `mgmt-01`. В [inventory](../ansible/inventory.ini) объединил группы `control_plane` и `workers` в `kubernetes`. К этим трём машинам Ansible подключается по SSH под `ops`. На самой `mgmt-01` задачи выполняются локально.

## Что видит Ansible

Запускаю команды из каталога `ansible`, чтобы Ansible подхватил [конфигурацию проекта](../ansible/ansible.cfg). После перезагрузки управляющей ВМ сначала [разблокирую ключ](03-ssh.md).

```console
cd ansible
ansible-inventory --graph
ansible all -m ping
ansible-playbook playbooks/system-info.yaml
```

Все четыре машины вернули `pong`. [Отчёт](../ansible/playbooks/system-info.yaml) собирает факты об ОС, ядре, IP и ресурсах. Вот сколько памяти видит Ubuntu на каждой ВМ.

| Машина | Группа | vCPU | Память, МиБ |
|---|---|---:|---:|
| mgmt-01 | management | 2 | 1919 |
| k8s-cp-01 | control_plane | 2 | 3868 |
| k8s-worker-01 | workers | 3 | 4869 |
| k8s-worker-02 | workers | 3 | 4870 |

## Базовые пакеты

Список из девяти утилит храню в [group_vars/kubernetes.yaml](../ansible/group_vars/kubernetes.yaml). [Плейбук](../ansible/playbooks/base-packages.yaml) передаёт его модулю `apt` с параметром `state: present`. Если индекс APT старше часа, модуль обновляет его. Пароль sudo ввожу при запуске через `-K`.

Сначала проверил план на одной машине. После `--check` команда `dpkg -s tree` подтвердила, что пакет ещё отсутствует. Затем установил пакеты на Control Plane и запустил тот же плейбук на всей группе.

```console
ansible-playbook playbooks/base-packages.yaml -l k8s-cp-01 -K --check --diff
ansible-playbook playbooks/base-packages.yaml -l k8s-cp-01 -K --diff
ansible-playbook playbooks/base-packages.yaml -K --diff
ansible-playbook playbooks/base-packages.yaml -K
```

На каждом из трёх узлов не хватало `dnsutils`, `traceroute` и `tree`. При запуске на всей группе Ansible установил их только на воркерах. На Control Plane все девять пакетов уже были.

## Проверка дрейфа конфигурации

Вручную удалил `tree` с первого воркера. Проверка всей группы с `--check --diff` показала одну предстоящую установку. Запустил плейбук без `--check`, затем повторил его для проверки идемпотентности.

![Сокращённый PLAY RECAP. Изменения только на первом воркере, затем ноль на всех трёх узлах](../assets/ansible-check.svg)

Пакет вернулся при следующем запуске плейбука. Автоматическую проверку по расписанию пока не настраивал.

## Выключение ВМ

[shutdown.yaml](../ansible/playbooks/shutdown.yaml) планирует выключение на каждой ВМ. Перед запуском сверяю список машин через `ansible-playbook playbooks/shutdown.yaml --list-hosts`.

| Группа | Задержка с момента получения команды |
|---|---|
| workers | 1 минута |
| control_plane | 2 минуты |
| management | 3 минуты |

> **Внимание.** `ansible-playbook playbooks/shutdown.yaml -K` запланирует выключение всех четырёх ВМ, включая управляющую. Чтобы оставить её включённой, добавляю `--limit kubernetes`.

В первом запуске все четыре машины приняли команды. В версии из репозитория перенёс `mgmt-01` на третью минуту. Таймеры независимы. Перед снимком проверяю состояние **Powered Off** в VMware. После установки Kubernetes порядок остановки потребуется пересмотреть.

## Дальше

Планирую собирать `/etc/hosts` из inventory через шаблон Jinja2 и вынести повторяющиеся задачи в роли.

[Диагностика](troubleshooting.md) · [Сборка кластера](05-cluster.md)
