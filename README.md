# ansible collection common

Common roles and playbooks for Debian server management.

## Roles

- **[apt](roles/apt)** — Manages APT on Debian: repositories, keys, pinning and package installation.
- **[base](roles/base)** — Configures base settings on Debian: hostname, locale, timezone, SSH, DNS and packages.
- **[facts](roles/facts)** — Writes custom local facts to `/etc/ansible/facts.d` on Debian, readable by root only, for other roles to call.
- **[nftables](roles/nftables)** — Manages an nftables firewall on Debian.
- **[nginx](roles/nginx)** — Installs nginx on Debian, configures it in `nginx.conf` and manages its sites.
- **[postgresql](roles/postgresql)** — Installs and configures a PostgreSQL server from the PostgreSQL repository on Debian, with settings derived from its resources.
- **[sysctl](roles/sysctl)** — Manages kernel parameters on Debian with sysctl.
- **[users](roles/users)** — Manages users, groups, SSH authorized keys and sudo access on Debian.
- **[vnstat](roles/vnstat)** — Installs and configures the vnStat network traffic monitor on Debian.

## Tools

Standalone playbooks in [tools](tools):

- **add-swap.yaml** — Creates and persists a swap file sized from RAM, idempotently.
- **rename-user.yaml** — Renames a user (default: `debian`), its group, home directory and sudo rights.
- **upgrade.yaml** — Safe APT upgrade with autoremove/autoclean, warning about packages kept back.

Run them from the `tools` directory, see its [README](tools/README.md) for usage.

## Installation

```bash
ansible-galaxy collection install its_me.common
```

Or in `requirements.yml`:

```yaml
collections:
  - name: its_me.common
```

## Usage

Use roles by their fully qualified name:

```yaml
- name: Install packages
  hosts: all
  roles:
    - role: its_me.common.apt
      apt_packages:
        - curl
```

As a dependency in another role's `meta/main.yml`:

```yaml
dependencies:
  - role: its_me.common.apt
    apt_packages:
      - curl
```

See each role's README for its variables.

## Development

Roles and tools are included as git submodules; clone with:

```bash
git clone --recurse-submodules https://github.com/its-me/ansible.collection.common.git
```

## License

[GPL-3.0-or-later](LICENSE)
