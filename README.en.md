[Русский](README.md) · [Chapters in Russian](docs/README.md) · [Troubleshooting in Russian](docs/troubleshooting.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/topology-dark.png">
  <img src="assets/topology-light.png" alt="Kubernetes Infrastructure. SSH from mgmt-01 to k8s-worker-01 over VMnet8">
</picture>

# Kubernetes Infrastructure

I’m building a three-node Kubernetes cluster on Ubuntu Server 24.04 LTS in VMware Workstation. A fourth VM, `mgmt-01`, provides a single place to administer the nodes.

I use [Ansible](docs/04-ansible.en.md) on `mgmt-01` to manage packages on all three nodes. I tested recovery by removing a package from one worker. Kubernetes installation is still ahead.

## Topology

The highlighted path shows what happens when I run `ssh w1`. Both machines share the same subnet, so their traffic stays on the virtual switch.

| Host | IPv4 | SSH from mgmt-01 | Role |
|---|---|---|---|
| mgmt-01 | 192.168.29.20 | local | Management |
| k8s-cp-01 | 192.168.29.11 | `ssh cp` | Planned control plane |
| k8s-worker-01 | 192.168.29.12 | `ssh w1` | Planned worker |
| k8s-worker-02 | 192.168.29.13 | `ssh w2` | Planned worker |

## What works today

- **VMs.** Each guest has a clean installation snapshot. All four guests share a physical host.
- **Networking.** I assigned addresses outside the VMware DHCP pool on VMnet8 and configured local name resolution through `/etc/hosts`. I verified connectivity in both directions between the management VM and each node.
- **SSH.** The `ops` account uses Ed25519 authentication. A systemd user service shares one agent across terminal sessions. A fresh login can reuse an unlocked identity. Restarting the agent requires unlocking it again.
- **[Ansible](docs/04-ansible.en.md).** Three playbooks report system information, manage nine packages and schedule VM shutdowns.

## Verification

I ran `hostname` on each node from `mgmt-01`. With `BatchMode=yes`, SSH cannot prompt for a password. Each alias returned the expected hostname. The image reproduces the command output for readability.

![Remote hostname checks for the control plane and both workers](assets/ssh-check.png)

## Recovering from package drift

I removed `tree` from `k8s-worker-01` and ran the [package playbook](ansible/playbooks/base-packages.yaml) across all three nodes. Only that worker needed a change. The next run reported `changed=0` everywhere.

![Condensed Ansible recaps for the recovery run and the repeat run](assets/ansible-check.svg)

## Configuration examples

[Netplan](configs/netplan/mgmt-01.yaml) · [SSH client](configs/ssh/config.example) · [systemd user service](configs/systemd/lab-ssh-agent.service)

## Planned work

1. Generate `/etc/hosts` from inventory with Jinja2 and organize reusable tasks into roles.
2. Bootstrap Kubernetes with containerd, kubeadm and a CNI plugin. Check that all three nodes report Ready.
3. Test service routing and persistent storage, then deploy PostgreSQL with Helm.
4. Collect metrics and logs, test alert delivery and automate deployment with CI and Argo CD.
5. Restore a backup into an isolated database and compare it with the source.
