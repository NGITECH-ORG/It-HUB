# IT Hub

### The shift ends. The knowledge stays with the team.

**Free, self-hosted help desk and IT operations platform developed by NGITECH.**

IT Hub brings support tickets, team tasks, hardware inventory, procedures, system connections and shared credentials into one workspace. It is designed for in-house IT teams in businesses, schools and other organisations that share a support queue and look after equipment across locations.

## Key features

- **IT tickets and tasks** — accept tickets without requiring an account, assign an owner, set a due date and track work with checklists, notes and attachments. Search guest tickets by their reference number.
- **Personal dashboards** — choose which sections appear, switch between cards and tables, and find entries with search and category filters. Turn a sticky note into a task.
- **Hardware inventory** — add devices manually or enrol Windows and Linux workstations. Record asset tags, locations, warranty dates and assignments. Export a filtered list to CSV or print it.
- **Workstation agents** — collect hardware and network configuration reports on demand or every 1, 12 or 24 hours. Send maintenance notices to an individual workstation, selected workstations or all compatible registered agents.
- **Knowledge base** — write procedures with rich text, checklists, attachments and references to web resources, network shares or file paths.
- **System directory** — save HTTP, HTTPS, RDP, VNC, SSH and Telnet addresses. Download RDP connection files, open supported links in local clients and link systems to accounts in the vault.
- **Credentials and 2FA codes** — share credentials through an encrypted vault and generate TOTP or HOTP codes for external accounts. Import entries from Ente Auth exports or Google Authenticator QR code images.
- **Team administration** — manage administrator, manager and member roles, review activity history and customise the organisation name, logo and welcome messages.

## Security and privacy

IT Hub runs in your own environment and uses a PostgreSQL database you supply. The vault encrypts usernames, passwords and confidential notes. Access follows user roles and the permissions on each entry. Viewing credentials requires unlocking the vault with your IT Hub password.

The 2FA module generates codes for accounts in external services. Password recovery by email uses an optional SMTP service. The backup tool saves the database and configuration, with a separate copy of the vault key.

## System requirements

| Component | Requirement |
| --- | --- |
| Server OS | Ubuntu 22.04+ or Debian 12+ with systemd |
| Server architecture | x64 or ARM64 |
| Database | An existing PostgreSQL 15+ database and a role with schema migration permissions |
| Runtime | Node.js 22.14+ and npm 10+. The installer can provision a private runtime when needed. |
| Deployment | Native, self-hosted installation |
| Interface and installer languages | English and Polish |
| Workstation agents | Windows and Linux, x64 and ARM64 |
| Licence | Freeware with no expiry or subscription |

## Download and installation

1. Download the IT Hub installation archive through an official NGITECH distribution channel.
2. Prepare a PostgreSQL database and a database role with permission to apply migrations.
3. Extract the archive and run `sudo bash instalator/install.sh --lang en` from the extracted directory.
4. Follow the installer prompts to connect the database, set the application address and create a local administrator account.
5. Sign in at the address configured during installation.

Installation and use require no licence activation key. Register workstation agents separately with the code provided in the hardware inventory.

[Installer guide (Polish)](instalator/README.md) · [Server setup and administration (Polish)](#dokumentacja-techniczna)

## Licensing

IT Hub is proprietary freeware distributed under the **NGITECH Freeware License (NFL) 1.0**. Private, educational, professional and commercial use is permitted under the licence terms. The licence is free of charge, has no expiry and sets no licence-based limits on the number of devices, users or your own installations. Third-party services may have separate charges.

[English licence](doc/IT_Hub_Licencja_NFL_EN.md) · [Polish licence](doc/IT_Hub_Licencja_NFL_PL.md)

## About this repository

The repository contains IT Hub application code, workstation agents, installer files and technical documentation. Use the project’s issue tracker for bug reports and feature requests.

[Hardware inventory and agents (Polish)](doc/SPRZET.md) · [API reference (Polish)](doc/API.md) · [Vault (Polish)](doc/SEJF.md) · [2FA codes (Polish)](doc/KODY_2FA.md)

## About NGITECH

NGITECH is an independent Polish software development company focused on IT infrastructure management, network diagnostics, cybersecurity tools and software solutions.

[Website](https://ngitech.org) · [GitHub](https://github.com/NGITECH-ORG) · [Contact](mailto:office.pl@ngitech.org)

Copyright © 2026 NGITECH Sp. z o.o. All rights reserved.
