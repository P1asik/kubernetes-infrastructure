[English](README.en.md) · [Главы](docs/README.md) · [Диагностика](docs/troubleshooting.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/topology-dark.png">
  <img src="assets/topology-light.png" alt="Kubernetes Infrastructure. SSH от mgmt-01 через VMnet8 к k8s-worker-01">
</picture>

# Kubernetes Infrastructure

Собираю Kubernetes-кластер на трёх виртуальных машинах. Для управления выделил четвёртую, `mgmt-01`. С неё уже можно подключиться к любому узлу по короткому имени и выполнить команду без повторного ввода пароля.

С `mgmt-01` управляю пакетами на трёх узлах через [Ansible](docs/04-ansible.md). Проверил, что плейбук восстанавливает удалённый пакет только там, где он пропал. Kubernetes ещё не установлен.

## Топология

Все четыре ВМ работают на Ubuntu Server 24.04 LTS в VMware Workstation. На схеме выделен маршрут команды `ssh w1`. Обе машины находятся в одной подсети, поэтому для связи между ними шлюз не нужен.

| Узел | IPv4 | SSH с mgmt-01 | Назначение |
|---|---|---|---|
| mgmt-01 | 192.168.29.20 | локально | Управление |
| k8s-cp-01 | 192.168.29.11 | `ssh cp` | Будущий Control Plane |
| k8s-worker-01 | 192.168.29.12 | `ssh w1` | Будущий Worker |
| k8s-worker-02 | 192.168.29.13 | `ssh w2` | Будущий Worker |

## Что уже работает

1. [Виртуальные машины](docs/01-infrastructure.md). Для каждого узла сохранил исходное состояние после установки Ubuntu.
2. [Сеть и имена](docs/02-networking.md). Назначил статические адреса за пределами DHCP-пула и проверил связь в обе стороны между управляющей ВМ и каждым узлом.
3. [SSH и systemd](docs/03-ssh.md). Настроил вход под `ops` и общий SSH-агент для нескольких сессий MobaXterm.
4. [Ansible](docs/04-ansible.md). Собрал inventory, вынес девять пакетов в переменные группы и проверил повторный запуск на всех трёх узлах.

## Проверка доступа

На `mgmt-01` выполнил `hostname` на каждом из трёх узлов. Режим `BatchMode=yes` отключает интерактивные запросы. Каждая команда вернула имя нужной машины.

![Вывод команд, оформленный для документации. Получены k8s-cp-01, k8s-worker-01 и k8s-worker-02](assets/ssh-check.png)

## Как проверил восстановление пакетов

Вручную удалил `tree` на `k8s-worker-01`. Запустил [плейбук](ansible/playbooks/base-packages.yaml) сразу на трёх узлах. В первом отчёте выделен единственный узел, где Ansible вернул пакет. При повторном запуске везде `changed=0`.

![Сокращённый вывод двух запусков Ansible с mgmt-01](assets/ansible-check.svg)

## Дальше

[Шаблон /etc/hosts и роли Ansible](docs/04-ansible.md) → [containerd и kubeadm](docs/05-cluster.md) → [сеть и хранилище](docs/06-network-storage.md) → [Helm и PostgreSQL](docs/07-postgresql.md) → [мониторинг и логи](docs/08-observability.md) → [CI/CD и GitOps](docs/09-gitops.md) → [восстановление](docs/10-recovery.md)

В [плане работ](docs/README.md) для каждой главы указано, какой результат нужно проверить.
