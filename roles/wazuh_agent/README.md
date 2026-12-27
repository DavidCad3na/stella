# wazuh_agent

Installs, enrolls and starts the Wazuh 5.x agent on Debian-based hosts.

**Status:** running on `node0` and `node1`.

## Requirements

- A Wazuh manager reachable on 1517/tcp, running the agent's version or later.
- An enrollment token in a root-only file on the host. The token carries the
  manager's address, so the role has no setting for it.

## Variables

| Variable | Set in | Purpose |
|---|---|---|
| `wazuh_agent_enrollment_token_file` | `defaults/main.yml` | Path to the token file on the host |
| `wazuh_agent_version` | `inventory/group_vars/proxmox.yml` | Exact package version to install |

## Enrollment

The role enrolls a host once, when `/var/ossec/etc/client.keys` is missing or
empty, then starts the agent. After that the token file can be deleted. A host
with neither a key nor a token gets the package, but the agent stays stopped.

Enrollment output is hidden. If that task fails, run the command on the host to
see why:

    /var/ossec/bin/wazuh-agent-auth --token-file /etc/homelab/wazuh-enrollment-token

It refuses to run while the agent is running.
