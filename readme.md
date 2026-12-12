Ansible Base
============

Base setup of a server.

## Role Variables

- `base_timezone`: Timezone to configure on the host
- `base_unattended_update_enabled`: Whether unattended updates should be enabled (default: `true`)
- `base_unattended_reboot_enabled`: Whether the server may reboot automatically if an update needs it (default: `true`)
- `base_unattended_reboot_time`: Daily time of the automatic reboot (default: `"05:00"`)
- `base_unattended_reboot_k3s_drain_hook`: Whether the server is a k3s server node (`k3s.service`) that is drained before the automatic reboot and uncordoned after it (default: `false`)
- `base_unattended_reboot_k3s_drain_timeout`: Timeout of `k3s kubectl drain` before the automatic reboot (default: `"300s"`)
- `base_unattended_reboot_k3s_node_name`: Name of the k3s node, only needed when k3s runs with its own `node-name` (default: `""`, the lowercased hostname, as k3s names the node)

## Automatic Reboot

unattended-upgrades installs the updates. If an update needs a reboot (`/var/run/reboot-required`), the server reboots at `base_unattended_reboot_time`. How it reboots, and when it checks for logged-in users, depends on `base_unattended_reboot_k3s_drain_hook`.

**Without k3s** (`false`): unattended-upgrades reboots by itself (`Unattended-Upgrade::Automatic-Reboot`). It checks for logged-in users when it finishes installing the updates, not at the reboot time: if nobody is logged in then, the server reboots at the next `base_unattended_reboot_time`, even if a user has logged in since.

**k3s node** (`true`): unattended-upgrades has no hook that runs before its reboot, so it does not reboot. The timer `k3s-reboot.timer` runs `/usr/local/bin/k3s-reboot.sh` instead. If a user is logged in at that time, it does not reboot. Otherwise:

1. If k3s is not installed yet, it reboots without a drain.
2. It drains the node with `--dry-run=server` first. If a PodDisruptionBudget allows no disruption, it does not reboot, and it evicts and cordons nothing. The dry run checks each pod on its own, so it does not catch a PodDisruptionBudget that allows fewer disruptions than it has pods on the node.
3. It drains the node and reboots. If the drain fails or hits `base_unattended_reboot_k3s_drain_timeout`, it does not reboot, and `k3s-uncordon.service` uncordons the node at once. The pods evicted until then are down until they start again after the uncordon.
4. After the boot, `k3s-uncordon.service` uncordons the node. It retries every 15 seconds until k3s answers.

A node that was already cordoned before the drain stays cordoned. A failed run shows as a failed `k3s-reboot.service`, and it is tried again the next day.

On a single-node cluster, every PodDisruptionBudget must allow as many disruptions as it has pods on the node (compare `ALLOWED DISRUPTIONS` in `kubectl get pdb -A` with the pods each one selects), or the node never reboots.

Use it only on k3s server nodes. An agent node (`k3s-agent.service`) has no kubeconfig for `k3s kubectl`, so `k3s-reboot.sh` fails there every day and the node never reboots.

## Example Playbook

```yaml
- hosts: all
  tasks:
    - ansible.builtin.include_role:
        name: ansible-base
      vars:
        base_timezone: "Europe/Rome"
```

## Build & Publish

To build and publish the role, visit the GitHub Actions page of the repository and trigger the workflow "Release Package" manually.
