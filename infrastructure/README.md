# Infrastructure

## Overview

This repository documents my home lab environment, focusing on
virtualization, Windows Server administration, and enterprise IT infrastructure.

## Technologies

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| Oracle VirtualBox | Virtualization platform         |
| Windows Server    | Active Directory infrastructure |
| Debian 13         | Physical Linux server           |
| Tailscale         | Remote access between networks  |

## Virtual Machines

| VM Name | Operating System | Role              | Status    |
| ------- | ---------------- | ----------------- | --------- |
| DC01    | Windows Server   | Domain Controller | Completed |

## Physical Machines

| Hostname | Operating System | Role         | Status      |
| -------- | ---------------- | ------------ | ----------- |
| homelab  | Debian 13        | Linux server | In progress |

See [Debian Server](../debian-server/README.md) for more details.

## Current Implementation

### Active Directory

- Installed and configured Active Directory Domain Services.
- Created a domain environment.
- Configured Organizational Units.
- Created and organized user accounts.
- Configured security groups.

See [Active Directory](../active-directory/README.md) for more details.

### Debian Server

- Installed Debian 13 on a Dell laptop.
- Configured SSH key authentication from Windows.
- Configured remote access with Tailscale.

See [Debian Server](../debian-server/README.md) for more details.

## Future Improvements

- Introduce Windows client workstations.
- Configure Group Policies.
- Expand network infrastructure.
- Introduce Ubuntu Server.
- Implement centralized logging and monitoring.
