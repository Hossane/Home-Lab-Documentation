# Debian Server

## Overview

This project involves setting up a Dell laptop as a physical
Linux server running Debian.

The objective is to practice Linux administration and manage
the server remotely from a Windows computer over SSH.

## Environment

| Component        | Configuration             |
| ---------------- | ------------------------- |
| Hardware         | Dell Latitude E5250       |
| Operating System | Debian 13                 |
| Hostname         | homelab                   |
| Remote Access    | OpenSSH server, Tailscale |
| Client           | Windows PowerShell        |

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
ssh <username>@<server-ip>
```

### 4. SSH Key Authentication

Created an Ed25519 key pair on Windows, protected with a passphrase,
and added the public key to the server.

```powershell
ssh-keygen -t ed25519
type $HOME\.ssh\id_ed25519.pub | ssh <username>@<server-ip> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### 5. Remote Access with Tailscale

Installed Tailscale on the server and the Windows computer. This allows
SSH access from any network without opening a port on the router.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Key expiry was disabled for the server so it stays connected while unattended.

### 6. Unattended Operation

Disabled sleep so the server stays reachable.

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

## Testing and Verification

- Verified that `apt update` completed without signature errors.
- Verified that the SSH service was running.
- Verified remote login from Windows PowerShell.
- Verified SSH key authentication.
- Rebooted the server and reconnected from a phone hotspot over Tailscale.

## Challenges and Troubleshooting

| Issue                                                                                                   | Cause                                                                                                                    | Resolution                                                            |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| `apt update` rejected every repository with `OpenPGP signature verification failed` and `is not signed` | The system clock was set in the past, so valid signatures appeared to come from the future (`Not live until 2026-12-24`) | Corrected the clock with `date -s`, then enabled time synchronization |
| SSH failed with `Connection timed out`                                                                  | The two machines' addresses were on different subnets, and the server's IP address had changed                           | Used the server's current IP address, then set up Tailscale           |

**Lesson learned:** Check the system clock before troubleshooting
signing keys or repositories. Signature checks were left enabled
throughout instead of being bypassed.

## Future Improvements

- Disable SSH password login.
- Configure a host firewall.
- Enable automatic security updates.
- Test automatic startup after a power outage.
- Deploy services with Docker.
