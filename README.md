<div align="center">

<img src="https://cdn.nanos-world.com/teams/e2e0cf2c-4222-451b-86af-8d73fe8bca9d/images/1793976325_76cedc87-d70c-43a3-9768-12751cb80b15.webp" alt="NYX — Star Wars: The Old Republic" width="20%" />

### NYX™ · INFRASTRUCTURE AUTOMATION

<sub>BUILD · AUTOMATE · DEPLOY</sub>

</div>

---

### ABOUT

Infrastructure automation for **NYX**, a persistent, multi-planet
**Star Wars RP** project powered by **nanos world** and **Unreal Engine 5**.

This repository provides a modular Ansible foundation for remote infrastructure
provisioning, starting with a single-server laboratory and evolving towards
a multi-node Kubernetes architecture managed through GitOps.

### TOOLS & TECHNOLOGIES

<p align="center"><sub><b>CURRENT FOUNDATION</b></sub></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=linux&amp;theme=dark" width="48" height="48" title="Linux" alt="Linux" />
  <img src="https://skillicons.dev/icons?i=ansible&amp;theme=dark" width="48" height="48" title="Ansible" alt="Ansible" />
  <img src="https://skillicons.dev/icons?i=git&amp;theme=dark" width="48" height="48" title="Git" alt="Git" />
  <img src="https://skillicons.dev/icons?i=github&amp;theme=dark" width="48" height="48" title="GitHub" alt="GitHub" />
</p>

| Technology | Responsibility |
|---|---|
| Linux | Ubuntu-based control and target environments |
| Ansible | Configuration management and provisioning |
| Git | Infrastructure version control |
| GitHub | Source code hosting and collaboration |

### IMPLEMENTED

- Modular monorepo structure with reusable Ansible collections.
- Environment-specific laboratory inventory configured for SSH.
- Local collection `nyx.common` (`0.1.0`), with declared Ansible Core compatibility.
- Reusable `nyx.common.filesystem` role with configurable defaults.
- Directory management with explicit ownership and permissions.
- Collection discovery, role resolution and laboratory host selection verified.

Remote SSH connectivity, privilege escalation and end-to-end provisioning
remain to be validated. The earlier local filesystem tests do not establish
remote idempotence for the migrated collection.

| Path | Purpose | Ownership | Permissions |
|---|---|---|---|
| `/etc/nyx` | NYX-specific host configuration | `root:root` | `0750` |
| `/var/lib/nyx` | NYX-specific host data | `root:root` | `0750` |

### REPOSITORY STRUCTURE

```text
nyx-infrastructure/
├── ansible.cfg
├── ansible/
│   ├── collections/
│   │   └── ansible_collections/
│   │       └── nyx/
│   │           └── common/
│   │               ├── galaxy.yml
│   │               ├── README.md
│   │               ├── meta/
│   │               │   └── runtime.yml
│   │               └── roles/
│   │                   └── filesystem/
│   │                       ├── defaults/main.yml
│   │                       └── tasks/main.yml
│   ├── inventories/
│   │   └── lab/
│   │       └── hosts.yml
│   └── playbooks/
│       └── filesystem.yml
├── .gitignore
└── README.md
```

| Path | Responsibility |
|---|---|
| `ansible.cfg` | Default inventory and collection search paths |
| `ansible/inventories/lab/hosts.yml` | Laboratory hosts and SSH connection settings |
| `ansible/collections/` | Reusable Ansible automation |
| `ansible/collections/ansible_collections/nyx/common/galaxy.yml` | Collection identity, version and dependencies |
| `ansible/collections/ansible_collections/nyx/common/meta/runtime.yml` | Declared Ansible Core compatibility |
| `ansible/playbooks/filesystem.yml` | Filesystem preparation playbook |

### USAGE

Run from the repository root on the Ansible control node (Linux or WSL),
not on the managed server.

**Prerequisites**

- Git and a Linux-compatible Ansible control environment.
- Ansible Core `>=2.20.1,<2.21` (declared compatibility range; development uses `2.20.1`).
- For remote execution: a reachable laboratory host, SSH access, Python on the
  managed host and the required privilege escalation permissions.
- Confirm the host address and SSH user in `ansible/inventories/lab/hosts.yml`.
  Keep credentials and private keys outside version control.

**Static validation**

Check collection discovery and inventory:

```bash
ansible --version
ansible-galaxy collection list nyx.common
ansible-inventory --graph
```

Validate the playbook and inspect its targets and tasks:

```bash
ansible-playbook ansible/playbooks/filesystem.yml --syntax-check
ansible-playbook ansible/playbooks/filesystem.yml --list-hosts
ansible-playbook ansible/playbooks/filesystem.yml --list-tasks
```

The expected target is `nyx-lab-01`, and the filesystem task belongs to
`nyx.common.filesystem`. These checks do not connect to or configure the host.

**Remote provisioning (planned validation)**

Once SSH access and privilege escalation have been verified, preview changes:

```bash
ansible-playbook ansible/playbooks/filesystem.yml --check --diff -K
```

Apply the configuration only to the verified laboratory host:

```bash
ansible-playbook ansible/playbooks/filesystem.yml -K
```

Run again to test idempotence. When the managed state is already correct,
the recap should report `changed=0` and no failures. The `-K` option prompts
for the privilege escalation password when required by the environment.

### ROADMAP

- [x] Ansible filesystem role
- [x] Modular `nyx.common` collection
- [x] Environment-specific inventory and SSH configuration
- [ ] Remote connectivity, privilege escalation and idempotence validation
- [ ] Repository quality checks and CI
- [ ] Linux host preparation and hardening
- [ ] Single-node k0s cluster with embedded etcd
- [ ] Helm, Argo CD, GitHub Actions and GHCR
- [ ] Networking, TLS, persistent storage and secrets management
- [ ] nanos world deployment with OpenKruiseGame (single active instance)
- [ ] PostgreSQL and web applications
- [ ] VictoriaMetrics, VictoriaLogs, Grafana and alerting
- [ ] Encrypted off-host backups and recovery testing
- [ ] Three-node cluster and controlled game server failover validation

Kubernetes, GitOps and the remaining platform services are planned, not deployed
by the current foundation. The single-node environment has no physical high
availability; multi-node recovery and storage replication must be tested.

---

### COPYRIGHT

Copyright © 2026 NYX. All rights reserved.

No license is granted for use, modification, or redistribution,
For permission requests, please contact the author.
