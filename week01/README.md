# Week 1: Lab foundation and Linux log analysis

🌐 **English** · [Ўзбекча](README.uz.md)

**Goal:** build an isolated KVM lab, deploy a first Linux server, practise snapshot recovery,
and detect an SSH brute-force attempt from logs.

**Time spent:** ~__ h · **Host:** Debian 13, KVM/QEMU + libvirt + virt-manager

---

## 1. Lab network

```
   Internet  ✖  (no route: isolated network, no <forward>)
┌──────────────── host (Debian 13) ────────────────┐
│  home Wi-Fi           ✖  lab is not bridged here │
│                                                  │
│  virbr50 ── 10.10.50.1   (host side of the lab)  │
│     │   network: lab-isolated  10.10.50.0/24     │
│     │   DHCP:    10.10.50.100 – .200             │
│     └── ubuntu01   10.10.50.104  (Ubuntu 24.04.5)│
│                                                  │
│  VM disks: /data/lab/disks   ISOs: /data/lab/iso │
└──────────────────────────────────────────────────┘
```

| VM | OS | vCPU | RAM | Disk | Network |
|---|---|---|---|---|---|
| ubuntu01 | Ubuntu Server 24.04.5 LTS | 2 | 2 GB | 20 GB qcow2 (LVM inside) | lab-isolated |

Network definition: [`lab-isolated.xml`](lab-isolated.xml). There is no `<forward>` element,
so the VMs can reach each other and the host but never the internet or the home LAN.
I confirmed this: the Ubuntu installer had to continue without a network mirror, and
`motd` failed to reach `changelogs.ubuntu.com`.

## 2. Build steps (short)

```bash
sudo apt update && sudo apt install libvirt-daemon-system libvirt-clients virt-manager
sudo usermod -aG libvirt "$USER"                      # -a: append, never drop other groups
sudo virsh net-define lab-isolated.xml && sudo virsh net-start lab-isolated && sudo virsh net-autostart lab-isolated
sha256sum -c SHA256SUMS --ignore-missing              # ISO integrity: OK
sudo virt-install --name ubuntu01 --osinfo ubuntu24.04 --memory 2048 --vcpus 2 \
  --disk path=/data/lab/disks/ubuntu01.qcow2,size=20,format=qcow2 \
  --cdrom /data/lab/iso/ubuntu-24.04.5-live-server-amd64.iso \
  --network network=lab-isolated --graphics spice --noautoconsole
```

## 3. Snapshot and recovery drill

| Step | Command | Result |
|---|---|---|
| Clean snapshot (VM off) | `sudo virsh snapshot-create-as ubuntu01 clean "Fresh install"` | `clean` created |
| Simulated compromise | `sudo useradd -m hacker` + `echo HACKED \| sudo tee /etc/motd` | backdoor user (T1136.001) + defacement |
| Restore | `sudo virsh snapshot-revert ubuntu01 clean && sudo virsh start ubuntu01` | **< 2 minutes** |
| Proof | `grep hacker /etc/passwd` | empty: backdoor gone |

**Lesson:** the revert also erased the logs of the compromised boot (`last -x` no longer
showed it). Recovery destroys evidence, so in a real incident preserve evidence first and
ship logs off the host to a SIEM. That is Week 3 (Wazuh).

## 4. SSH brute-force detection

From the host I made 6 failed SSH logins (3 × invalid user `hacker`, 3 × `labadmin`), then
investigated on `ubuntu01`.

| Check | Result |
|---|---|
| `grep "Failed password" /var/log/auth.log \| wc -l` | **5** lines |
| `grep -c "message repeated" /var/log/auth.log` | 1: rsyslog merged two identical lines |
| `journalctl -u ssh \| grep -c "Failed password"` | **6** events (true count) |
| Source IPs | `6 × 10.10.50.1` (one source → brute force, MITRE T1110) |

**Finding:** `wc -l` counts lines, not events. Always cross-check a second log source.

## 5. Ten log commands

| # | Command | What it shows | Why a SOC analyst uses it |
|---|---|---|---|
| 1 | `journalctl -n 10 --no-pager` | last 10 journal entries | quick look at what just happened |
| 2 | `journalctl -u ssh --no-pager` | entries from one service (unit) | focus on one daemon during triage |
| 3 | `journalctl --since today -t sudo` | today's sudo usage | who ran what as root |
| 4 | `systemctl status <service> --no-pager` | service state, binary path, PID, recent log lines | spot unknown or suspicious services (T1543) |
| 5 | `last -x \| head` | logins, reboots, shutdowns | timeline: who logged in, when the box restarted |
| 6 | `sudo lastb` | failed logins | quick brute-force check |
| 7 | `grep "Failed password" /var/log/auth.log` | failed SSH passwords | raw evidence of password guessing |
| 8 | `grep "Failed password" /var/log/auth.log \| wc -l` | number of failed lines | measure the attack size |
| 9 | `grep "Failed password" /var/log/auth.log \| awk '{print $(NF-3)}' \| sort \| uniq -c` | failed attempts per source IP | find the attacker IP |
| 10 | `grep -E "Invalid user\|Accepted" /var/log/auth.log` | guessed usernames and successful logins | "many Failed then Accepted" means the brute force succeeded |

## 6. What I learned (in my own words)

- An isolated network is the simplest form of segmentation: my lab VMs can reach the host but
  not the internet or my home LAN, and I proved it from the installer and `motd` errors.
- A snapshot is not a backup. Both are point-in-time copies, but a snapshot lives inside the
  same disk file, so if the disk is lost or encrypted, the snapshot is lost too.
- Restoring a snapshot is fast (< 2 min), but it also wipes the logs of the compromised state.
  In a real incident: preserve evidence first, then recover, and send logs to a SIEM.
- "Inactive" does not always mean "off": Ubuntu starts `sshd` on demand through `ssh.socket`.
- Numbers from one log source can mislead (`auth.log` showed 5 lines, journald showed 6
  events), so I always cross-check a second source before writing a conclusion.

## 7. Problems I hit

| Problem | Cause | Fix |
|---|---|---|
| `apt install` → `404 Not Found` | stale package lists (Debian 13.7 → 13.8) | `sudo apt update` |
| `virt-install` → `No module named 'gi'` | pyenv `python3` shadows the system Python | run with `sudo` (clean PATH) |
| `ssh` service `inactive` | Ubuntu 24.04 starts sshd via `ssh.socket` | check `systemctl is-active ssh.socket` |
| `virbr50 DOWN` | no VM attached yet | normal, `UP` once a VM starts |
