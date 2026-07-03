# Homelab File Server — Proxmox LXC + Samba

A lightweight NAS-style file server built as an LXC container on Proxmox VE, sharing storage across a Windows 11 PC and other VMs on the same LAN via Samba (SMB).

## Overview

- **Host:** Proxmox VE
- **Container type:** LXC (Debian/Ubuntu template)
- **Networking:** Bridged to LAN (`vmbr0`), static IP
- **File sharing:** Samba (SMB), with NFS planned for Linux clients
- **Storage:** Dedicated mount point, separate from the container's OS disk

## Why LXC instead of a full VM

A full VM was considered, but an LXC container was chosen instead:

- Much lower overhead — no separate kernel, minimal RAM/CPU footprint
- Faster to start/stop
- Sufficient isolation for a file-serving role (no need for a separate kernel or OS-level isolation a full VM would provide)

## Architecture

```
┌─────────────────────────────┐
│         Proxmox Host        │
│                              │
│  ┌────────────────────────┐ │
│  │  LXC: fileserver        │ │
│  │  192.168.86.200/24      │ │
│  │                          │ │
│  │  rootfs: 16G (OS disk)  │ │
│  │  mp0: /data — 100G      │ │◄──── dedicated mount point,
│  │                          │      separate from OS disk
│  │  Samba (smbd)            │
│  │  share: \\...\data       │
│  └────────────────────────┘ │
└───────────────┬──────────────┘
                │  LAN (192.168.86.0/24)
                │
        ┌───────┴────────┐
        │  Windows 11 PC  │
        │  \\192.168.86.200\data │
        └─────────────────┘
```

## Setup Steps

### 1. Create the LXC container

Via Proxmox web UI → **Create CT**:
- Template: Ubuntu 24.04 (or Debian 12)
- Disk: 16GB (OS only — file storage kept separate)
- CPU: 2 cores
- Memory: 1024MB
- Network: bridged to `vmbr0`, static IP

```
IPv4: 192.168.86.200/24
Gateway: 192.168.86.1
```

### 2. Add a dedicated storage mount point

Container → **Resources** → **Add** → **Mount Point**, mounted at `/data`, sized to available storage pool capacity (100GB in this build). Kept separate from the OS disk so the container can be rebuilt without risking file data.

Resulting config (`pct config <ctid>`):

```
mp0: local:104/vm-104-disk-1.raw,mp=/data,backup=1,size=100G
net0: name=eth0,bridge=vmbr0,firewall=1,gw=192.168.86.1,ip=192.168.86.200/24,type=veth
rootfs: local:104/vm-104-disk-0.raw,size=16G
```

### 3. Enable SSH access

```bash
apt update && apt install -y openssh-server
systemctl enable --now ssh
```

Enabled password authentication for initial setup (uncommented `PasswordAuthentication yes` in `/etc/ssh/sshd_config`), with a plan to move to SSH key-based auth for production use.

### 4. Install and configure Samba

```bash
apt install -y samba
cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
```

Share definition added to `/etc/samba/smb.conf`:

```ini
[data]
   path = /data
   browseable = yes
   read only = no
   guest ok = no
   valid users = joshua
   create mask = 0664
   directory mask = 0775
```

### 5. Create a dedicated Samba user

```bash
adduser joshua
smbpasswd -a joshua
```

Kept the Samba service account separate from root, following least-privilege practice — the share user has no more access than it needs.

### 6. Set permissions and restart

```bash
chown -R joshua:joshua /data
chmod -R 775 /data
systemctl restart smbd
```

### 7. Connect from Windows

```
\\192.168.86.200\data
```

Authenticated with the Samba user credentials, mapped as a network drive.

## Lessons Learned / Notes

- `lost+found` on the mount point threw permission errors during `chown`/`chmod` — this is expected (filesystem-reserved directory, not something an unprivileged user needs access to) and safe to ignore.
- SSH password auth can silently fail if `PasswordAuthentication` is commented out (not just set to `no`) in `sshd_config` — commented lines don't take effect, so the setting falls back to its compiled default.
- Kept the AD/Kerberos learning lab (separate Samba-as-AD-DC project) isolated from this file server, on its own private Proxmox network, to avoid mixing "learning/breaking things" with "daily-use infrastructure."

## Planned Next Steps

- [ ] Mount the `data` share from other homelab VMs (Kali, Ubuntu, Debian) — via SMB or NFS
- [ ] Bind-mount and share an external USB drive through the same container
- [ ] Move SSH auth from password to key-based
- [ ] Consider NFS export alongside SMB for Linux-native performance
