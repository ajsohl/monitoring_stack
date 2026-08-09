# Monitoring Stack Phase 1

This Ansible project deploys Prometheus and Grafana with Docker Compose on a
dedicated Debian or Ubuntu monitoring VM. It creates persistent bind mounts,
provisions Prometheus as Grafana's default data source, validates configuration,
and verifies both services after deployment.

## Prerequisites

- A Debian or Ubuntu VM reachable over SSH
- An Ansible user with passwordless `sudo`, or use `--ask-become-pass`
- Ansible installed on the control node

## Configure

1. Update the host and SSH user in `inventories/homelab/hosts.yml`.
2. Review `inventories/homelab/group_vars/monitoring.yml`.
3. Create and encrypt the Grafana secret:

   ```bash
   cp inventories/homelab/group_vars/vault.yml.example \
      inventories/homelab/group_vars/vault.yml
   ansible-vault encrypt inventories/homelab/group_vars/vault.yml
   ```

4. Install the required collection:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

## Deploy

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

After deployment, Grafana is available on port `3000` and Prometheus on port
`9090` of the monitoring VM.

## Operations

Re-running the playbook reconciles configuration and containers idempotently.
To deliberately upgrade, change a pinned image version in `monitoring.yml`,
review the upstream release notes, and run the playbook again.

Back up these directories to preserve runtime data:

- `/opt/monitoring/prometheus/data`
- `/opt/monitoring/grafana/data`

The Grafana admin environment variables initialize credentials only when its
database is first created. Changing the vaulted password later does not reset
an existing Grafana administrator password.