# MernSible

Ansible project for provisioning and deploying a MERN stack across two target nodes (`db-01` and `web-01`) as part of a DevOps course assignment.

## Architecture & Roles

- **Inventory (`inventory/hosts`):**
  - `db-01` (`192.168.56.10`) — groups: `common_nodes`, `dbserver`
  - `web-01` (`192.168.56.11`) — groups: `common_nodes`, `webserver`
- **Roles (`roles/`):**
  - `comman`: Baseline packages, `mernapp` user/group, and SSH directory/key setup.
  - `dbserver`: MongoDB `7.0` repository, service configuration (`mongod.conf`), and root user setup.
  - `webserver`: Node.js `20` setup, Express backend, React production build, and `pm2` process management (`mern-backend`) using `community.general`.

## Prerequisites

- Ansible (`ansible-core` / `ansible`) inside WSL 2 (Ubuntu) or Linux
- `community.general` collection:

```bash
ansible-galaxy collection install community.general
```

## Validation & Inspection

Run from `/mnt/k/projects/MernSible` inside WSL (Ubuntu):

```bash
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook playbook.yml --syntax-check
ANSIBLE_CONFIG=./ansible.cfg ansible-inventory --list
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook playbook.yml --list-tasks
```

## Notes for Review

- Running from `/mnt/k/...` in WSL triggers a world-writable directory warning that ignores local `ansible.cfg` by default; passing `ANSIBLE_CONFIG=./ansible.cfg` loads the project config explicitly.
- Lab IPs (`192.168.56.10/11`), SSH key path (`~/.ssh/id_rsa`), and default credentials in `group_vars` (such as `ChangeMe_StrongPass123!`) are for testing only and should be rotated before production.

## License

MIT-0 — see `LICENSE`.