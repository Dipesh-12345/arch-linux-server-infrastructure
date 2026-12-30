# Arch Linux Server Infrastructure

**Linux System Administration · Virtualisation · Docker · Nginx · MySQL · SSH**

A practical Linux server environment built with Arch Linux in VMware Workstation. The project documents Linux account and permission management, SSH remote administration, Docker-based services, Nginx web serving and reverse proxying, and database administration through phpMyAdmin.

> **Scope:** Educational lab demonstration, not a production deployment. Configuration files in this repository are safe example templates and may need adapting to the actual lab.

## Overview

The lab used an Arch Linux virtual machine hosted in VMware Workstation. It covered:

- Linux installation, disk layout and system administration.
- User and group administration, directory ownership and permissions.
- OpenSSH remote administration, with direct root login disabled and access restricted to named accounts.
- Docker and Docker Compose for Nginx, MySQL and phpMyAdmin.
- Nginx web serving and reverse proxy configuration.
- Browser checks of the EcoGoods demonstration page and phpMyAdmin.

## Architecture

```mermaid
flowchart TD
    A[Windows host] --> B[VMware Workstation]
    B --> C[Arch Linux virtual machine]
    C --> D[Docker Engine and Compose]
    D --> E[Nginx web server / reverse proxy]
    D --> F[MySQL database]
    D --> G[phpMyAdmin]
    H[Web browser] --> E
    E --> G
    G --> F
```

Conceptual overview of the main lab components.

## Technologies

| Technology | Role |
|---|---|
| VMware Workstation | Virtual machine hosting |
| Arch Linux | Server operating system |
| Pacman | Package management |
| systemd | Service management |
| OpenSSH | Remote administration |
| Docker | Container runtime |
| Docker Compose | Multi-service management |
| Nginx | Web server and reverse proxy |
| MySQL | Relational database |
| phpMyAdmin | Browser-based database administration |
| Windows Terminal / browser | Remote access and application testing |

## Virtual machine specification

| Component | Configuration |
|---|---:|
| Operating system | Arch Linux |
| Memory | 4 GB RAM |
| CPU | 2 processor cores |
| Virtual disk | 40 GB |
| Hypervisor | VMware Workstation |

Documented disk layout: approximately 512 MB for `/boot`, 14 GB for `/home`, and 25.5 GB for `/`.

## Quick start

Requires Docker with the Compose plugin. Run from the repository root:

```bash
cp .env.example .env      # then edit .env and set your own passwords
docker compose --env-file .env -f configuration/docker-compose.example.yml up -d
```

| Address | Shows |
|---|---|
| `http://localhost:8080/` | Placeholder web page |
| `http://localhost:8080/phpmyadmin/` | phpMyAdmin login |

Stop the services with:

```bash
docker compose --env-file .env -f configuration/docker-compose.example.yml down
```

## Documentation

- [Lab installation](documentation/installation.md)
- [Users and groups](documentation/user-management.md)
- [SSH configuration](documentation/ssh-configuration.md)
- [Docker setup](documentation/docker-setup.md)
- [Nginx setup](documentation/nginx-setup.md)
- [Learning resources](references/resources.md)

## Verification

```bash
lsblk
df -h
sudo systemctl status sshd
docker --version
docker compose version
docker ps
curl http://localhost:8080
```

Run these checks in the relevant environment and record your own output.

## Troubleshooting

A reverse-proxy routing issue caused phpMyAdmin requests to return HTTP 404. The Nginx proxy path configuration was reviewed and corrected, after which the route was tested again.

## Repository structure

```text
.
├── README.md
├── .env.example
├── .gitignore
├── configuration/
│   ├── docker-compose.example.yml
│   ├── nginx/
│   │   ├── default.conf.example
│   │   └── html/index.html
│   └── ssh/sshd_config.example
├── documentation/
├── references/resources.md
└── screenshots/
```

## Security notes

- Never commit passwords, tokens, private keys, `.env` files or real database credentials.
- Redact credentials and personal information from screenshots.
- If a real credential was previously exposed, rotate it before making the repository public.
- Do not expose phpMyAdmin or database services publicly without appropriate access controls.

## Author

**Dipesh**
