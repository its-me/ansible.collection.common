# Changelog

## 0.11.0

- Add `nginx` role.

## 0.10.0

- Add `facts` role.

## 0.9.0

- Disable recommended and suggested packages by default in the `apt` role, with `apt_install_recommends` and `apt_install_suggests` set to `false`; the role now always writes `/etc/apt/apt.conf.d/99-recommends`.
- Add counters to the rules and chain policies of the `nftables` role.
- Write `60-connections.conf` in the `postgresql` role only when `postgresql_listen_addresses` or `postgresql_max_connections` is given, and remove it otherwise.

## 0.8.0

- Add `postgresql` role.

## 0.7.1

- Read the managed header from the `ansible_managed` variable in the `sysctl` role and the `rename-user` playbook, instead of the `DEFAULT_MANAGED_STR` setting deprecated in ansible-core 2.22 and removed in 2.23.

## 0.7.0

- Add `nftables` role.

## 0.6.0

- Add `vnstat` role.

## 0.5.1

- Add an `Ansible managed` header to the files the `apt`, `users` and `sysctl` roles and the `rename-user` playbook write.
- Use the `containers` driver in the Molecule scenarios, so they run under Docker or Podman.

## 0.5.0

- Add `sysctl` role.

## 0.4.2

- Name the sudoers file `95-<user>` in the `rename-user` playbook, matching the `users` role.

## 0.4.1

- Stop removing the old `99recommends` settings file in the `apt` role.
- Add Molecule scenarios to the `apt` and `base` roles.

## 0.4.0

- Add `users` role.

## 0.3.3

- Rename `apt` role expired key settings file to `99-allowexpired`.
- Read facts from `ansible_facts` in the `apt` role, avoiding the `INJECT_FACTS_AS_VARS` deprecation warning.

## 0.3.2

- Install `base` role packages through its `apt` role dependency, which sets up the APT sources first.

## 0.3.1

- Rename `apt` role settings file to `99-recommends`, removing the file with the old name.
- Rename `base` role drop-ins to `00-access.conf` for SSH and `99-dns.conf` for systemd-resolved.

## 0.3.0

- Add `base` role.
- Add `community.general` dependency.

## 0.2.1

- Add Ansible managed header with last change time to `apt` role templates.

## 0.2.0

- Add `tools` playbooks: `add-swap`, `rename-user` and `upgrade`.
- Add `ansible.posix` dependency.

## 0.1.1

- Add `apt` role description for Galaxy.

## 0.1.0

- Add `apt` role.
