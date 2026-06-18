# Semaphore Ansible Role

---

## Table of Contents

1. [Overview](#1-overview)
2. [Supported Operating Systems](#2-supported-operating-systems)
3. [Prerequisites & Known Limitations](#3-prerequisites--known-limitations)
4. [Role Structure](#4-role-structure)
5. [Configuration Overview](#5-configuration-overview)
6. [Installation Flow](#6-installation-flow)
7. [Running the Playbook](#7-running-the-playbook)
8. [Validation & Testing](#8-validation--testing)
9. [Best Practices Followed](#9-best-practices-followed)
10. [Troubleshooting](#10-troubleshooting)
11. [Conclusion](#11-conclusion)
12. [References](#12-references)
13. [Author](#13-author)

---

## 1. Overview

Semaphore is an open-source web-based UI for running and managing Ansible automation.
It is commonly used by operations teams to standardize playbook execution, manage inventories, and maintain execution history.

Official documentation:
[https://docs.ansible-semaphore.com](https://docs.ansible-semaphore.com)

---

## 2. Supported Operating Systems

| OS Family    | Versions               |
| ------------ | ---------------------- |
| Debian       | Ubuntu 20+, Debian 10+ |
| RedHat       | CentOS 8+, RHEL 8+     |
| Amazon Linux | Amazon Linux 2         |

OS detection is handled using `ansible_os_family`.

---

## 3. Prerequisites & Known Limitations

### System Requirements

| Requirement | Description    |
| ----------- | -------------- |
| RAM         | 4 GB RAM       |
| CPU         | 2 vCPU or more |
| Disk        | 30 GB          |

### Python & Ansible Requirements

| Package               | Purpose               |
| --------------------- | --------------------- |
| ansible               | Playbook execution    |
| boto3 & botocore      | AWS dynamic inventory |
| amazon.aws collection | aws_ec2 plugin usage  |

Install required packages:

```bash
pip install ansible boto3 botocore
ansible-galaxy collection install amazon.aws
```

### Environment Setup

It is recommended to use a Python virtual environment:

```bash
python3 -m venv ansible-venv
source ansible-venv/bin/activate
pip install ansible
```

---

## 4. Role Structure

```
roles/
└── semaphore/
    ├── defaults/main.yml
    ├── vars/main.yml
    ├── handlers/main.yml
    ├── tasks/main.yml
    └── templates/
        ├── config.json.j2
        └── semaphore.service.j2

inventory/aws_ec2.yml
semaphore.yml
```

---

## 5. Configuration Overview

Semaphore configuration is fully driven by variables defined in
`roles/semaphore/defaults/main.yml`.

| Configuration Area                 | Description                                                                                                                |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Core & Runtime Settings            | Controls Semaphore version, system user/group, install paths, data directories, temp paths, ports, and bind address.       |
| Database Configuration (Mandatory) | Supports PostgreSQL and MySQL. Defines DB host, port, credentials, and dialect required for Semaphore to function.         |
| Security & Authentication          | Includes cookie encryption, access key encryption, TLS/HTTPS, and authentication methods (local, LDAP, OAuth/OIDC).        |
| Notifications & Integrations       | Supports Email and Telegram alert configuration. Note: Job-level success/failure notifications are limited in OSS version. |
| Operations & Recovery              | Covers admin user bootstrap, max parallel task control, SSH config usage, and disaster recovery (config/DB restore).       |

---

## 6. Installation Flow

High-level execution flow:

1. Validate OS compatibility
2. Install required system dependencies
3. Configure external database connectivity
4. Deploy Semaphore binary
5. Render configuration files
6. Create systemd service
7. Enable and start Semaphore

---

## 7. Running the Playbook

```bash
ansible-playbook -i inventory/aws_ec2.yml semaphore.yml -u ubuntu --private-key ~/your-key.pem
```

Expected result:

```
failed=0
```

---

## 8. Validation & Testing

### Service Status

```bash
sudo systemctl status semaphore
```

### Port Validation

```bash
curl -I http://localhost:3000
```

### Browser Access

```
http://<EC2_PUBLIC_IP>:3000
```

---

## 9. Best Practices Followed

| Practice          | Description           |
| ----------------- | --------------------- |
| FQMN              | ansible.builtin usage |
| Handlers          | Clean systemd reload  |
| OS awareness      | OS-family-based logic |
| External DB usage | No embedded database  |
| Idempotency       | Safe re-runs          |
| Upgrade-safe      | No runtime hacks      |

---

## 10. Troubleshooting

| Issue                  | Fix                              |
| ---------------------- | -------------------------------- |
| Semaphore not starting | journalctl -u semaphore -n 50    |
| DB connection issues   | Check /etc/semaphore/config.json |
| Port already in use    | sudo lsof -i:3000                |
| Inventory errors       | Verify amazon.aws installation   |


### Known Platform Limitations

The following are **Semaphore OSS limitations**:

* Access control is supported **only at project level**
* Job/template-level permissions are not supported
* Native job lifecycle notifications are limited
* Slack/email integrations do not auto-trigger per job

These are platform constraints, not role limitations.

---

## 11. Conclusion

This role delivers a reusable and environment-agnostic foundation for Semaphore installation. Centralizing the implementation while externalizing configuration enables seamless adoption across multiple platforms with predictable outcomes.

---

## 12. References

| Purpose                   | Link                                                                           |
| ------------------------- | ------------------------------------------------------------------------------ |
| Semaphore Role Repository | [https://github.com/OT-OSM/semaphoreui](https://github.com/OT-OSM/semaphoreui) |
| Semaphore Documentation   | [https://docs.ansible-semaphore.com](https://docs.ansible-semaphore.com)       |
| Ansible Documentation     | [https://docs.ansible.com](https://docs.ansible.com)                           |

---

## 13. Author

**Author:** Divya Mishra

**Last Updated:** 29-Dec-2025

---
