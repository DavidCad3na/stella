# wazuh_agent

Installs, enrolls and starts the Wazuh 5.x agent on Debian-based hosts.

**Status:** in development.

## Requirements

- A Wazuh manager reachable on 1517/tcp, running the agent's version or later.
- An enrollment token in a root-only file on the host. The token carries the
  manager's address, so the role has no setting for it.

## Variables

| Variable | Set in | Purpose |
|---|---|---|
| `wazuh_agent_enrollment_token_file` | `defaults/main.yml` | Path to the token file on the host |
| `wazuh_agent_version` | `inventory/group_vars/proxmox.yml` | Exact package version to install |
