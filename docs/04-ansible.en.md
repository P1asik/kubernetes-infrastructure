[Project](../README.en.md) / 04 · [Русский](04-ansible.md) · [Files](../ansible/)

# Managing nodes with Ansible

I installed Ansible Core 2.16.3 on `mgmt-01`. The [inventory](../ansible/inventory.ini) groups `control_plane` and `workers` under `kubernetes`. Ansible connects to those three hosts over SSH as `ops` and runs tasks locally on `mgmt-01`.

## Inventory and system information

I run commands from the `ansible` directory so Ansible loads the [project configuration](../ansible/ansible.cfg). After rebooting the management VM, I unlock the SSH key once.

```console
cd ansible
ansible-inventory --graph
ansible all -m ping
ansible-playbook playbooks/system-info.yaml
```

All four machines returned `pong`. The [system report](../ansible/playbooks/system-info.yaml) collects the OS version, kernel, IP address and resources. These are the CPU and memory values reported by Ubuntu.

| Host | Group | vCPU | Memory, MiB |
|---|---|---:|---:|
| mgmt-01 | management | 2 | 1919 |
| k8s-cp-01 | control_plane | 2 | 3868 |
| k8s-worker-01 | workers | 3 | 4869 |
| k8s-worker-02 | workers | 3 | 4870 |

## Package baseline

The [group variables](../ansible/group_vars/kubernetes.yaml) list nine utilities. The [playbook](../ansible/playbooks/base-packages.yaml) uses `apt` with `state: present` and refreshes the APT index when it is more than an hour old. The `-K` flag prompts for the sudo password.

I previewed the changes on the control plane. After the dry run, `dpkg -s tree` confirmed the package was still missing. I then applied the playbook to the control plane and expanded the run to the entire group.

```console
ansible-playbook playbooks/base-packages.yaml -l k8s-cp-01 -K --check --diff
ansible-playbook playbooks/base-packages.yaml -l k8s-cp-01 -K --diff
ansible-playbook playbooks/base-packages.yaml -K --diff
ansible-playbook playbooks/base-packages.yaml -K
```

Each node initially lacked `dnsutils`, `traceroute` and `tree`. By the time I ran the playbook on all three nodes, only the workers needed those packages.

## Testing configuration drift

I manually removed `tree` from the first worker. A group-wide run with `--check --diff` predicted one installation. I applied the change and ran the playbook again to verify idempotence.

![Condensed play recaps. Only the first worker changed during recovery. No changes on the next run.](../assets/ansible-check.svg)

The next playbook run restored the package. Drift checks currently run on demand.

## VM shutdown

[shutdown.yaml](../ansible/playbooks/shutdown.yaml) schedules a local shutdown on each VM. I preview the targets with `ansible-playbook playbooks/shutdown.yaml --list-hosts`.

| Group | Delay from command receipt |
|---|---|
| workers | 1 minute |
| control_plane | 2 minutes |
| management | 3 minutes |

> **Warning.** `ansible-playbook playbooks/shutdown.yaml -K` schedules shutdown on all four VMs, including the management VM. Add `--limit kubernetes` to keep it running.

All four machines accepted the original shutdown commands. I moved `mgmt-01` to the third minute in the repository version. Each timer runs independently. I check for **Powered Off** in VMware before taking snapshots. I will revisit shutdown procedures once Kubernetes is running.

## Next

Generate `/etc/hosts` from inventory using Jinja2 and move reusable tasks into roles.
