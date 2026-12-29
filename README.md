<div align="center">

# 🛡️ Blue Team Home Lab

**A hands-on SOC lab built from scratch on one laptop:
logs → detection → SIEM → incident response.**

![Status](https://img.shields.io/badge/status-week%201%20of%2012%20done-2ea44f?style=for-the-badge)
![Focus](https://img.shields.io/badge/focus-SOC%20%2F%20Blue%20Team-0969da?style=for-the-badge)

![KVM](https://img.shields.io/badge/KVM%20%2F%20libvirt-hypervisor-555?logo=linux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11%20%2F%20Server-0078D6?logo=windows&logoColor=white)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3BB5E8)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-C8102E)

🌐 **English** · [Ўзбекча ↓](#-ўзбекча-қисқача)

</div>

---

## 🎯 What this lab is

I am moving from 6+ years of software engineering into **SOC / Blue Team** work.
This repo is my public lab notebook: every week I build one piece of a small
"company network", attack it **only inside my own isolated lab**, and write down how
the attack shows up in the logs and how to detect it.

> Each week has a write-up with the exact commands, the evidence, what went wrong,
> and what I learned.

## 🗺️ Roadmap

| Week | Topic | Status | Write-up |
|:---:|---|:---:|---|
| **1** | Lab foundation: KVM, isolated network, snapshots · Linux logs · **SSH brute-force detection** | ✅ Done | [EN](week01/README.md) · [Ўзб](week01/README.uz.md) |
| 2 | Windows 11: Event Logs (4624 / 4625 / 4688), audit policy, PowerShell logging, **Sysmon** | 🔜 Next | — |
| 3 | **Wazuh SIEM**: Linux + Windows agents, Sysmon ingestion | ⏳ Planned | — |
| 4 | **MITRE ATT&CK** + Atomic Red Team: 5 techniques → events → alerts | ⏳ Planned | — |
| 5 | Active Directory lab: DC, OUs, GPOs, Kerberos / NTLM | ⏳ Planned | — |
| 6 | AD attacks and their detection | ⏳ Planned | — |
| 7 | OPNsense firewall: segmentation, LAN / DMZ / ATTACK | ⏳ Planned | — |
| 8 | WAF: ModSecurity in front of DVWA / Juice Shop | ⏳ Planned | — |

## 🏗️ Lab architecture (target)

```mermaid
flowchart LR
    subgraph HOST["💻 Host: Debian 13 + KVM/libvirt"]
        direction LR
        FW["🧱 OPNsense<br/>(week 7)"]
        subgraph LAN["LAN"]
            DC["🏢 dc01<br/>Windows Server"]
            WIN["🖥️ win-client<br/>Windows 11 + Sysmon"]
        end
        subgraph DMZ["DMZ"]
            WEB["🌐 web-target<br/>DVWA · Juice Shop · WAF"]
        end
        subgraph ATTACK["ATTACK"]
            KALI["🐉 kali"]
        end
        LNX["🐧 ubuntu01<br/>✅ week 1"]
        SIEM["📊 Wazuh SIEM<br/>(week 3)"]
    end
    FW --- LAN
    FW --- DMZ
    FW --- ATTACK
    DC -. logs .-> SIEM
    WIN -. logs .-> SIEM
    WEB -. logs .-> SIEM
    LNX -. logs .-> SIEM
    KALI == "attacks (lab only)" ==> WIN
```

**Today:** one isolated libvirt network `10.10.50.0/24` (no route to the internet or my home LAN)
and `ubuntu01`. The rest is added week by week.

## 🔍 Highlights so far

| Finding | Why it matters in a SOC |
|---|---|
| Restoring a snapshot took **< 2 min**, but it also **wiped the logs** of the compromised state | Recovery destroys evidence → preserve first, then ship logs to a SIEM |
| `auth.log` showed **5** failed logins, journald showed **6** | rsyslog merges repeated lines; always cross-check a second source |
| 6 failed SSH logins from one IP, incl. a non-existent user | Classic **brute force** pattern (MITRE **T1110**) |
| Backdoor account created and removed in the drill | Persistence via local account (MITRE **T1136.001**) |

## 🧰 Skills practised

`Linux logs (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`network segmentation` · `snapshots vs backups` · `SSH hardening` · `MITRE ATT&CK mapping` ·
`incident write-ups`

## 📁 Repo structure

```
blue-team-homelab/
├── README.md              ← you are here
└── week01/
    ├── README.md          ← full write-up (EN)
    ├── README.uz.md       ← full write-up (UZ, Cyrillic)
    └── lab-isolated.xml   ← libvirt network definition
```

## ⚖️ Ethics

All attacks run **only** against virtual machines I own, on an isolated network.
No real company, school or personal data is used in this lab or in these write-ups.

---

<details>
<summary><b>🇺🇿 Ўзбекча (қисқача)</b></summary>

### Ўзбекча (қисқача)

Бу менинг шахсий **SOC / Blue Team** лабораториям. 6+ йиллик дастурчилик тажрибасидан
кейин киберхавфсизликка ўтяпман. Ҳар ҳафта битта кичик «компания тармоғи» қисмини
қураман, уни **фақат ўзимнинг изоляцияланган лабораториямда** ҳужумга учратаман ва ҳужум
логларда қандай кўринишини, уни қандай аниқлашни ёзиб бораман.

| Ҳафта | Мавзу | Ҳолат |
|:---:|---|:---:|
| 1 | Лаборатория асоси, Linux логлари, SSH brute-force'ни аниқлаш | ✅ [Ўқиш](week01/README.uz.md) |
| 2 | Windows Event Logs + Sysmon | 🔜 |
| 3 | Wazuh SIEM | ⏳ |
| 4 | MITRE ATT&CK + Atomic Red Team | ⏳ |

Барча ҳужумлар фақат ўзимга тегишли виртуал машиналарда бажарилади.

</details>
