# ansible collection common

Common roles for Debian server management.

## Roles

- **[apt](roles/apt)** — Manages APT on Debian: repositories, keys, pinning and package installation.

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

Roles are included as git submodules; clone with:

```bash
git clone --recurse-submodules https://github.com/its-me/ansible.collection.common.git
```

## License

[GPL-3.0-or-later](LICENSE)
