# Debian Server

## Overview

This project involves setting up a Dell laptop as a physical
Linux server running Debian.

The objective is to practice Linux administration and manage
the server remotely from a Windows computer over SSH.

## Environment

| Component        | Configuration      |
| ---------------- | ------------------ |
| Hardware         | Dell laptop        |
| Operating System | Debian 13          |
| Hostname         | homelab            |
| Remote Access    | OpenSSH server     |
| Client           | Windows PowerShell |

## Implementation

### 1. Package Repositories

Configured the main, security, and updates repositories
in `/etc/apt/sources.list`.

```text
deb http://deb.debian.org/debian/ trixie main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware
deb http://deb.debian.org/debian/ trixie-updates main contrib non-free-firmware
```

### 2. System Clock

Corrected the system time and enabled time synchronization.

```bash
sudo date -s "2026-12-24 18:05:00 EST"
sudo timedatectl set-timezone America/Toronto
sudo timedatectl set-ntp true
sudo hwclock --systohc
```

### 3. SSH Access

Installed the OpenSSH server and enabled it at boot.

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

Connected from Windows PowerShell:

```powershell
ssh hossane@192.168.1.178
```

## Testing and Verification

- Verified that `apt update` completed without signature errors.
- Verified that the SSH service was running.
- Verified remote login from Windows PowerShell.

## Challenges and Troubleshooting

| Issue                                                                                                   | Cause                                                                                                                    | Resolution                                                            |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| `apt update` rejected every repository with `OpenPGP signature verification failed` and `is not signed` | The system clock was set in the past, so valid signatures appeared to come from the future (`Not live until 2026-12-24`) | Corrected the clock with `date -s`, then enabled time synchronization |

**Lesson learned:** Check the system clock before troubleshooting
signing keys or repositories. Signature checks were left enabled
throughout instead of being bypassed.

## Future Improvements

- Reserve a fixed IP address for the server in the router.
- Configure SSH key authentication and disable password login.
- Configure a host firewall.
- Check whether the clock survives a power-off, which would rule out a failing CMOS battery.
