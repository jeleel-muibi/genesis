# Genesis Contribution Backlog

Personal tracker for issues and small PR candidates found while reviewing
`CesarTest/genesis`. Use this file to decide what to open upstream over time.

## Contribution Status

| Item | Status | Link |
| --- | --- | --- |
| Run pull request CI on the default branch | Draft PR opened | https://github.com/CesarTest/genesis/pull/1 |

## Issue Drafts

### 1. Sanitize example inventories to remove hard-coded credentials

Status: not opened

Suggested labels: security, documentation, good first issue

Problem:
Several example inventory files include real-looking usernames, sudo passwords,
and Redfish passwords. Even when these are lab-only values, they encourage users
to commit credentials in inventory files and can trigger secret scanning.

Evidence:
- `hosts/target/inventory` has `ansible_become_pass: cesar`.
- `hosts/rhcsa/inventory`, `hosts/rke2/inventory`, and `hosts/gitops/inventory`
  also include `ansible_become_pass`.
- `hosts/rhcsa/host_vars/baremetal.yml`, `hosts/rke2/host_vars/baremetal.yml`,
  and `hosts/gitops/host_vars/baremetal.yml` include `redfish_password`.

Suggested fix:
- Replace sample passwords with obvious placeholders such as
  `CHANGE_ME_USE_ANSIBLE_VAULT`.
- Add a short README note showing how to use Ansible Vault or environment-backed
  variables for sensitive values.
- Consider adding a secret scanning or lint check to prevent regressions.

### 2. Fix malformed hosts in `hosts/rhcsa/inventory`

Status: not opened

Suggested labels: bug, inventory, good first issue

Problem:
`ansible-inventory --list` creates a host named
`servera199.maas.lab serverb199.maas.lab` under the `servers` group. The group
entries are missing YAML mapping colons, and line 29 also contains a tab.

Reproduction:

```bash
ansible-inventory --list
```

Observed:
The `servers` group contains a single combined host instead of separate
`servera199.maas.lab` and `serverb199.maas.lab` hosts.

Suggested fix:
Change group host entries to explicit mappings:

```yaml
servers:
  hosts:
    servera199.maas.lab:
    serverb199.maas.lab:
```

Apply the same pattern to other groups where host names are listed without
mapping colons.

### 3. Align `genesisCli` provisioning action with repo playbook

Status: not opened

Suggested labels: bug, cli

Problem:
The interactive menu advertises bare-metal provisioning as `B6_provision.yml`,
but the `7_provision()` function points to
`/usr/share/idas_core/ansible/provision.yaml`. This looks like a legacy iDAS
path and may fail on a fresh Genesis checkout.

Evidence:
- Menu entry references `B6_provision.yml`.
- `playbooks/B6_provision.yml` exists in the repo.
- `genesisCli` function `7_provision()` uses `/usr/share/idas_core/...`.

Suggested fix:
Use the repository playbook path:

```bash
local PLAYBOOK="${WORKING_PATH}/playbooks/B6_provision.yml"
```

Also review the troubleshooting and test actions for other legacy
`/usr/share/idas_core` paths.

### 4. Document contributor bootstrap and validation commands

Status: not opened

Suggested labels: documentation, ci, good first issue

Problem:
The README says to clone the project and run `genesisCli`, but it does not show
how contributors should install roles, collections, Python lint tools, or run
the same checks as CI.

Evidence:
- `requirements.txt` only lists `ruff`.
- CI runs `ansible-lint` and Ruff.
- `ansible-playbook --syntax-check playbooks/G1_refresh.yml` fails before role
  installation because `bifrost-prep-for-install` is unavailable.

Suggested fix:
Add a contributor setup section with commands like:

```bash
python3 -m pip install -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
ansible-galaxy role install -r roles/requirements.yml
ansible-lint
ruff check .
```

If `ansible-lint` is expected locally, add it to `requirements.txt` or document
the container-based workflow.

### 5. Remove stale ansible-lint ignore entries

Status: not opened

Suggested labels: cleanup, ci

Problem:
`.ansible-lint-ignore` references files that are not present in the repository:
`playbooks/aap_content.yml` and `playbooks/idm_example.yml`.

Suggested fix:
Remove stale ignore entries or regenerate the ignore file against the current
codebase.

### 6. Complete Rocky 10 image metadata in `G1_refresh.yml`

Status: not opened

Suggested labels: bug, images

Problem:
The default Rocky 10 image entry in `playbooks/G1_refresh.yml` has `image`,
`checksum`, and `checksum_algorithm`, but unlike adjacent Rocky entries it does
not define `distro` or `release`.

Why it matters:
Later image-building logic expects distro and release fields for naming and DIB
input. Missing metadata can produce incomplete image names or skipped build
steps.

Suggested fix:
Add:

```yaml
distro: "rocky"
release: "10"
```

### 7. Reduce broad `ignore_errors` usage in lifecycle playbooks

Status: not opened

Suggested labels: reliability, ansible

Problem:
Several lifecycle plays use `ignore_errors: yes` around destructive or critical
operations such as node removal, Ironic installation, image copy, and image
creation. This can hide partial failures and make later lifecycle steps harder
to diagnose.

Suggested fix:
- Remove play-level `ignore_errors` where failures should stop execution.
- Use targeted `failed_when` or `ignore_errors` only for known benign failures.
- Register command results and report useful remediation messages.

### 8. Make hard-coded lab host entries configurable in `genesisCli`

Status: not opened

Suggested labels: cli, configuration

Problem:
`genesisCli` dependency setup mutates `/etc/hosts` with a hard-coded
`cdglab.duckdns.org` entry and `192.168.1.133`. This is surprising for users
outside the original lab environment.

Suggested fix:
- Remove the hard-coded host mutation from default dependency setup.
- Make host alias injection opt-in and driven by inventory variables.
- Document when it is required.
