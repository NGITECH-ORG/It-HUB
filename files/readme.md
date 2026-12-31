
# IT Hub 1.19.2 — Ubuntu and Debian

**The shift ends. The knowledge stays with the team.**

Official distribution of IT Hub, a free, self-hosted help desk and IT operations platform developed by NGITECH. It combines support tickets, team tasks, hardware inventory, a knowledge base, a system connection catalogue and an encrypted credential vault.

## System requirements

- Ubuntu 22.04 or later, or Debian 12 or later, with systemd
- x64 or ARM64 server
- An existing PostgreSQL 15+ database and a database user with permission to apply schema migrations
- Internet access during installation to fetch dependencies

## Downloads

- `it-hub-1.19.2.tar.gz` — native installation package
- `it-hub-1.19.2.tar.gz.sha256` — SHA-256 checksum

## Verify package integrity

Save both files in the same directory and verify the archive before extracting it.

```bash
sha256sum -c it-hub-1.19.2.tar.gz.sha256
```

## Installation

Prepare the PostgreSQL database, then extract the archive and run the installer.

```bash
tar -zxf it-hub-1.19.2.tar.gz
cd it-hub-1.19.2
sudo bash instalator/install.sh --lang en
```

The installer prompts for database connection details, the application address and a local administrator account. Use `--lang pl` for the Polish installer. When upgrading an existing IT Hub installation with a custom Nginx configuration, add `--keep-nginx` to preserve it.

## Licence

IT Hub is proprietary freeware distributed under the **NGITECH Freeware License (NFL) 1.0**. The licence permits private, educational, professional and commercial use under its terms. It is free of charge and has no expiry. Installation and use require no activation key or subscription.

## Official resources

- [NGITECH website](https://ngitech.org)
- [IT Hub repository and installation documentation](https://github.com/NGITECH-ORG/It-HUB)
- [Contact NGITECH](mailto:office.pl@ngitech.org)

---

Copyright © 2026 NGITECH Sp. z o.o. All rights reserved.
