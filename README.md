# Stella

Manages my home servers with Ansible in pull mode: each server fetches this
repository and applies its own configuration.

**Status:** early development. The first role, `wazuh_agent`, is in progress.

## Servers

| Host | Role | Managed here |
|---|---|---|
| `node0`, `node1` | Proxmox VE 9 cluster | In progress |
| `heimdall` | Router, firewall, DHCP/DNS, QDevice host | Not yet |
| `wazuh` | Wazuh 5 manager | No |

## How it works

<!-- TODO: how ansible-pull, local.yml and the inventory fit together. -->

## Usage

<!-- TODO: prerequisites, token file setup, first run, how to verify. -->

## Secrets

No secrets are stored in this repository. Hosts read them from root-only local
files.

## Repository layout

| Path | Contents |
|---|---|
| `local.yml` | Playbook that `ansible-pull` runs |
| `inventory/` | Managed hosts and their settings |
| `roles/` | Ansible roles |
| `docs/decisions/` | Why things are built this way |
| `docs/incidents/` | What broke and what I learned |

## Roadmap

<!-- TODO -->
