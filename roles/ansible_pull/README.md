# ansible_pull

Applies this repository to each host on a systemd timer, so a signed commit
pushed to `main` reaches the nodes without anyone logging in.

**Status:** running on `node0` and `node1`. A new host needs one `ansible-pull` run
by hand to start its timer.

## What happens after a push

1. GitHub Actions runs `ansible-lint` on `main`.
2. If it passes, the `promote` job moves `stable` to that commit.
3. The first host (`node1`) checks `stable` every 30 seconds. It verifies the
   signature on a new commit, applies it, then checks its own health: the listed
   services are running and the cluster has quorum.
4. After two passes in a row, it records the commit in
   `/var/lib/ansible-pull/last-good`.
5. The other hosts read that file over SSH, verify the signature themselves and
   apply exactly that commit.

When nothing is new, a host applies the current commit again once an hour to undo
changes made by hand.

If the commit fails on the first host, the others stay on the last good one.
Nothing is rolled back on the first host: push a fix or a revert, and it applies
that on its next check.

The second pass is there because a commit can change the update script itself.
The first pass still runs the old copy.

## Signed commits

Push access is not enough to change a host. Each host runs
`ansible-pull --verify-commit`, which refuses a commit without an SSH signature
from a key in `ansible_pull_signing_keys`.

An old signed commit still passes that check. Blocking force pushes on `main` and
`stable` in GitHub stops someone from moving a branch back to one.

Only the newest commit's signature is checked, and signing it vouches for
everything beneath it. Look at what `git pull` brings in before committing on top.

Commits made on github.com, including merges, are signed by GitHub and refused.
Make the merge locally, or push a signed commit on top.

To replace a key, add the new one in a commit signed with the old one. Once every
host has it, remove the old one in a commit signed with the new one. If the key is
lost, edit `/etc/ansible-pull/allowed_signers` on each host by hand.

## Before enabling it

- `ansible_pull_signing_keys` holds the public key, and the private key has a
  passphrase.
- The GitHub account uses two-factor login.
- Force pushes and deletion are blocked on `main` and `stable`.
- The Wazuh agent is enrolled on every host. Until then the health check fails.
- Each host can run `ssh root@node1 true` as root without a prompt.

## Variables

Defaults are in `defaults/main.yml`. The Proxmox values are in
`inventory/group_vars/proxmox.yml`.

| Variable | Default | Purpose |
|---|---|---|
| `ansible_pull_repository` | this repository | Where to pull from |
| `ansible_pull_branch` | `stable` | Branch the first host follows |
| `ansible_pull_first_host` | empty | Host that tries each commit first |
| `ansible_pull_health_services` | none | Services that must be running |
| `ansible_pull_signing_keys` | none | SSH public keys allowed to sign commits |
| `ansible_pull_interval` | `30s` | Wait between checks for a new commit |
| `ansible_pull_reapply_minutes` | `60` | How often to apply the current commit again |

## Checking it

    systemctl list-timers ansible-pull.timer
    journalctl -u ansible-pull.service -n 40
    cat /var/lib/ansible-pull/last-good

To run it now, use `systemctl start ansible-pull.service`. Running plain
`ansible-pull` by hand follows `main` and skips the signature and health checks.

To pause it, run `systemctl disable --now ansible-pull.timer`. A manual
`ansible-pull` run turns it back on.
