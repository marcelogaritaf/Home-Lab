# Homelab — mgfserver

Build log for my homelab: hardware, installation, troubleshooting, and server hardening.

---

## 1. Hardware

| Component | Details |
|---|---|
| Machine | Toshiba Satellite S55-B5258 (battery removed, runs on AC only) |
| CPU | Intel Core i7-4710HQ (4 cores / 8 threads, 4th gen) |
| RAM | 8 GB DDR3L (2x4GB) |
| System disk | 256 GB SATA SSD, **connected via USB 3.0** enclosure (see section 5) |
| Data disk | Toshiba MQ01ABD100 1TB 5400 RPM (previous system disk), available for data and backups |
| Network | Wired Ethernet (Realtek RTL8111, interface `enp8s0`) |

> The internal SATA port is faulty (see section 2), so every disk connects over USB 3.0.

### Disk health (SMART, checked with CrystalDiskInfo)
| Disk | SMART status | Notes |
|---|---|---|
| Toshiba 1TB (MQ01ABD100) | **Good** | Attributes 05, C4, C5, C6 all at 0 |
| HGST 500GB (HTS725050A7E630) | **Caution** | C5 = 104 pending sectors; 05/C4/C6 at 0. Not trusted for primary data |

---

## 2. Incident: internal SATA port failure on the Toshiba

### Symptom
The Ubuntu Server installation took ~2 hours and showed:
```
EXT4-fs (dm-0): failed to convert unwritten extents to written extents -- potential data loss! (error -5)
```
`error -5` = EIO (input/output error).

### Diagnosis
```bash
dmesg | grep -iE "ata[0-9]|i/o error|blk_update" | tail -30
```
Relevant messages:
```
ata6.00: irq_stat 0x28000000, host bus error, interface fatal error
ata6: SError: { UnrecovData HostInt Handshk }
ata6.00: failed command: WRITE FPDMA QUEUED
ata6: hard resetting link
ata6: SATA link up 1.5 Gbps
ata6.00: configured for UDMA/33
```
- **No** `UNC` or `medium error` messages → the disk surface was fine.
- The errors were **link/communication** errors (`HostInt`, `Handshk`, `interface fatal error`) → the problem was on the laptop's controller/connector side.

### Mitigation attempts
1. Kernel parameter in GRUB (after `---`):
   ```
   libata.force=1.5Gbps,noncq
   ```
   - Lesson learned: a space after the comma split it into two parameters and `noncq` was ignored. Verified with `cat /proc/cmdline` and `dmesg | grep -i ncq`.
2. Disabling NCQ at runtime:
   ```bash
   echo 1 > /sys/block/sda/device/queue_depth
   ```
3. Result: **errors persisted** even at the lowest link speed with NCQ disabled.

### Root cause and fix
- Hardware failure in the Toshiba's internal SATA port/controller.
- **Workaround:** moved the 1TB disk to a USB 3.0 enclosure → clean install, no `ata` errors.
- This confirmed the disk was healthy and the port was the problem.

---

## 3. Ubuntu Server installation

- Version: **Ubuntu Server 26.04.1 LTS**
- Bootable USB created with Rufus (GPT + UEFI non-CSM, ISO image mode)
- Installer language: English. Keyboard: Spanish (Latin American)
- Network: DHCP → `192.168.100.34/24` on `enp8s0`
- Hostname: `mgfserver` — User: `marce10`
- OpenSSH server installed during setup
- No extra snaps (Docker will be installed from the official repository)

### Storage layout (LVM, no encryption)
Original layout on the 1TB HDD:
```
sda1   1G     /boot/efi  (fat32)
sda2   2G     /boot      (ext4)
sda3   ~928G  LVM PV → VG ubuntu-vg
  └─ ubuntu-lv  100G  /  (ext4)
     (~828 GB free in ubuntu-vg to grow with lvextend or create new LVs)
```
Current layout on the 256GB SSD (same structure, approximate sizes):
```
part1  1G     /boot/efi  (fat32)
part2  2G     /boot      (ext4)
part3  ~235G  LVM PV → VG ubuntu-vg
  └─ ubuntu-lv  100G  /  (ext4)
     (~135 GB free in ubuntu-vg)
```
- A "256 GB" disk shows ~238 GB in Linux: manufacturers count 1 GB = 1000 MB, the OS counts 1 GiB = 1024 MiB.
- No LUKS: an encrypted server asks for the passphrase on every boot and can't come back on its own after a power outage.

### Post-install checks
```bash
lsblk
ip a
sudo dmesg | grep -iE "error|fail" | tail -10
```
Messages reviewed and assessed as **non-critical**:
- `KHO: Failed to reserve ... scratch area` → kexec handover feature disabled; not needed.
- `RAS: Correctable Errors collector initialized` → not an error.
- `Unable to locate IOAPIC for GSI 37/38` → Toshiba BIOS ACPI table quirk; no impact.
- **No disk errors (`ata`, `I/O error`, `EXT4-fs`).**

---

## 4. Hardening

### 4.1 SSH key authentication
On my main PC (Git Bash):
```bash
ssh-keygen -t ed25519 -C "marcelo@main-pc"
ssh-copy-id mgfserver
```
Shortcut in `~/.ssh/config` (main PC):
```
Host mgfserver
    HostName 192.168.100.34
    User marce10
```
- Lesson learned: the key pair is generated **on the client** (the machine you connect from), not on the server. Diagnosed with `ssh -v` (`Next authentication method: password`).
- Rule: one key per device; never copy a private key between devices.

### 4.2 SSH: disable password and root login
`/etc/ssh/sshd_config.d/00-hardening.conf`:
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
- `00-` prefix: sshd uses the **first** value it finds (alphabetical order), so this file wins over `50-cloud-init.conf`.
```bash
sudo sshd -t                  # validate syntax
sudo systemctl restart ssh
```
Tests (from a new window, keeping the existing session open as a safety net):
```bash
ssh mgfserver                                 # key login works ✅
ssh -o PubkeyAuthentication=no mgfserver      # Permission denied (publickey) ✅
```
- Emergency access: the Toshiba's physical console still accepts username and password.

### 4.3 Firewall (ufw)
```bash
sudo ufw allow OpenSSH        # allow SSH first
sudo ufw enable               # then enable the firewall
sudo ufw status verbose
```
Result:
```
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)
22/tcp (OpenSSH)      ALLOW IN    Anywhere
22/tcp (OpenSSH v6)   ALLOW IN    Anywhere (v6)
```
- Principle of least privilege: only SSH is open.

### 4.4 Lid closed without suspending
`/etc/systemd/logind.conf.d/lid.conf`:
```
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```
```bash
sudo systemctl restart systemd-logind
```
Tested: SSH session stays alive with the lid closed ✅

### 4.5 Unattended boot
- Tested with `sudo reboot`: the server comes back on its own from the USB disk and SSH responds ✅

### 4.6 Automatic security updates
```bash
systemctl status unattended-upgrades      # active (running)
cat /etc/apt/apt.conf.d/20auto-upgrades
```
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

### Useful commands
| Command | Purpose |
|---|---|
| `w` / `who` | List open sessions (local TTY vs remote `pts/N`, source IP) |
| `uptime` | Time since boot, sessions, and load |
| `systemctl status/restart <service>` | Manage services |
| `sudo ss -tlnp` | Listening ports |
| `sudo dmesg` | Kernel messages (requires sudo on Ubuntu) |

---

## 5. Migration: HDD → SSD (rebuild, not clone)

The system disk was replaced with a 256 GB SATA SSD (connected via USB 3.0). The SSD is faster for the OS, packages, and future containers; the 1TB HDD is kept for data and backups.

### Why rebuild instead of cloning
- Cloning a 1TB disk onto a 256GB disk is not straightforward (the target is smaller than the source).
- Rebuilding from this README tests the documentation itself: if a step is missing or unclear, the rebuild exposes it.
- Goal: the server should be reproducible from documentation, not dependent on a disk image.

### Steps
1. Installed Ubuntu Server 26.04.1 LTS on the SSD with the same options as section 3 (LVM, no LUKS, OpenSSH server).
2. Same network card (same MAC address) → the router assigned the same IP, `192.168.100.34`. The `~/.ssh/config` shortcut kept working without changes.
3. **SSH trust reset on the client:**
   - My personal key pair (`id_ed25519` on my main PC) did **not** change and was **not** regenerated.
   - The server's **host key** changed (new installation), so the old fingerprint in my `known_hosts` no longer matched. Removed it:
     ```bash
     ssh-keygen -R 192.168.100.34
     ```
   - The new server has an empty `authorized_keys`, so I copied my existing public key again and accepted the new host fingerprint:
     ```bash
     ssh-copy-id mgfserver
     ```
4. Repeated the full hardening from section 4: SSH hardening (`00-hardening.conf` + negative test), ufw, lid switch, automatic security updates, and the reboot test.

### Lessons learned
- **Two different keys are involved in SSH:** my personal key (identifies me to the server) and the server's host key (identifies the server to me, stored in `known_hosts`). A reinstall changes only the host key.
- **`ssh-keygen` does different things depending on the flag:** with `-t` it generates a key pair (and would overwrite the existing one if saved to the same path); with `-R` it removes a host from `known_hosts`.
- **Booting from USB is slower** than from an internal disk, because the firmware and kernel must initialize the USB controllers first. The first reboot looked like a failure but only needed more time.
- **Measure instead of guessing:** establish a boot-time baseline so slow boots can be detected later.
  ```bash
  systemd-analyze                 # total boot time (firmware, loader, kernel, userspace)
  systemd-analyze blame | head    # slowest services
  ```
