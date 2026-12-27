# Stella

Manages my home servers with Ansible in pull mode: each server fetches this
repository and applies its own configuration.

**Status:** running on both Proxmox nodes. A signed commit pushed to `main`
reaches them without anyone logging in.

## Servers

| Host | Role | Managed here |
|---|---|---|
| `node0`, `node1` | Proxmox VE 9 cluster | Wazuh agent, automatic updates |
| `heimdall` | Router, firewall, DHCP/DNS, QDevice host | Not yet |
| `wazuh` | Wazuh 5 manager | No |

Networking, firewalls, corosync and `/etc/pve` are left out on purpose. A mistake
there could cut a node off from the fix.

## How it works

```mermaid
flowchart LR
    push[Signed push to main] --> lint[ansible-lint]
    lint -->|passes| stable[stable branch]
    stable --> node1[node1 applies it, twice]
    node1 -->|healthy both times| node0[node0 applies the same commit]
```

1. GitHub Actions lints each push to `main`. If it passes, the workflow moves the
   `stable` branch to that commit.
2. `node1` checks `stable` every 30 seconds. It verifies the commit's signature,
   applies it, then checks that key services are running and the cluster has
   quorum.
3. After two passes in a row, `node0` verifies and applies that same commit.

On each node, `ansible-pull` clones the repository and runs `local.yml`. The
playbook lists the roles, and the inventory says which hosts get them. A host runs
only the part that matches its own hostname.

The nodes pull because GitHub can't reach them. No ports are open to the internet
for this, and GitHub holds no login for any server.

If a commit fails on `node1`, `node0` stays on the last good one. Nothing is rolled
back automatically: the fix is another commit.

### Why commits must be signed

The nodes apply this repository as root, so push access alone would mean root on
every node. Each node therefore refuses any commit that isn't signed with a key it
already trusts. Force pushes are blocked on `main` and `stable`, so neither branch
can be moved back to an old signed commit.

The [`ansible_pull` role](roles/ansible_pull/README.md) covers the details,
including how to replace a signing key.

## Usage

### Make a change

Commit with the trusted signing key and push to `main`. Commits and merges made on
github.com are refused, so merge locally.

To see what a node is running:

```bash
cat /var/lib/ansible-pull/last-good        # last commit that passed
journalctl -u ansible-pull.service -n 40   # recent runs
systemctl list-timers ansible-pull.timer   # next check
```

### Set up a node

This assumes a Proxmox node that is already in the cluster, with Ansible and git
installed.

1. Add its hostname to `inventory/hosts.yml`.
2. Check that it can reach the first host without a prompt:
   `ssh -o BatchMode=yes root@node1 true`
3. Create a Wazuh enrollment token on the manager and save it on the node, in
   `/etc/homelab/wazuh-enrollment-token`, readable only by root.
4. Run this once, as root. It enrolls the Wazuh agent and starts the update timer:

   ```bash
   ansible-pull -U https://github.com/DavidCad3na/stella.git
   ```

5. Run it again. It should report `changed=0`.
6. Delete the token file.

A run by hand follows `main` and skips the signature and health checks, so use it
only for setup.

### Pause updates

```bash
systemctl disable --now ansible-pull.timer
```

## Secrets

No secrets are stored in this repository. Hosts read them from root-only local
files. The signing key in the inventory is the public half.

## Repository layout

| Path | Contents |
|---|---|
| `local.yml` | Playbook that `ansible-pull` runs |
| `inventory/` | Managed hosts and their settings |
| `roles/wazuh_agent/` | Installs, enrolls and starts the Wazuh agent |
| `roles/ansible_pull/` | Applies new commits on a timer |
| `.github/workflows/` | Lints each push and moves `stable` |
| `docs/decisions/` | Why things are built this way |
| `docs/incidents/` | What broke and what I learned |

## Roadmap

- [x] Wazuh agent on both nodes
- [x] Automatic updates from signed commits
- [ ] Suricata on `heimdall`, sending alerts to Wazuh
- [ ] Attack range on `node0`
- [ ] Isolated malware analysis lab on `node0`
- [ ] VPN for remote access
- [ ] Wazuh alerts for failed updates
