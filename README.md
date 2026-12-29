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

<sub>👇 Click a language to open · Тилни танлаб босинг · Нажмите на язык, чтобы открыть</sub>

</div>

<details>
<summary><a name="lang-en"><img height="44" src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_ENGLISH-Read_in_English_%E2%96%BE-0969da?style=for-the-badge&labelColor=1f2328" alt="English"></a></summary>

### 🎯 What this lab is

I am moving from 6+ years of software engineering into **SOC / Blue Team** work.
This repo is my public lab notebook: every week I build one piece of a small
"company network", attack it **only inside my own isolated lab**, and write down how
the attack shows up in the logs and how to detect it.

> Each week has a write-up with the exact commands, the evidence, what went wrong,
> and what I learned.

### 🗺️ Roadmap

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

### 🏗️ Lab architecture (target)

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

### 🔍 Highlights so far

| Finding | Why it matters in a SOC |
|---|---|
| Restoring a snapshot took **< 2 min**, but it also **wiped the logs** of the compromised state | Recovery destroys evidence → preserve first, then ship logs to a SIEM |
| `auth.log` showed **5** failed logins, journald showed **6** | rsyslog merges repeated lines; always cross-check a second source |
| 6 failed SSH logins from one IP, incl. a non-existent user | Classic **brute force** pattern (MITRE **T1110**) |
| Backdoor account created and removed in the drill | Persistence via local account (MITRE **T1136.001**) |

### 🧰 Skills practised

`Linux logs (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`network segmentation` · `snapshots vs backups` · `SSH hardening` · `MITRE ATT&CK mapping` ·
`incident write-ups`

### 📁 Repo structure

```
blue-team-homelab/
├── README.md          ← this page (EN / ЎЗБ / РУ)
└── week01/
    ├── README.md          ← full write-up (EN)
    ├── README.uz.md       ← full write-up (UZ, Cyrillic)
    └── lab-isolated.xml   ← libvirt network definition
```

### ⚖️ Ethics

All attacks run **only** against virtual machines I own, on an isolated network.
No real company, school or personal data is used in this lab or in these write-ups.

</details>

<details>
<summary><a name="lang-uz"><img height="44" src="https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%BF_%D0%8E%D0%97%D0%91%D0%95%D0%9A%D0%A7%D0%90-%D0%8E%D0%B7%D0%B1%D0%B5%D0%BA%D1%87%D0%B0_%D1%9E%D2%9B%D0%B8%D1%88_%E2%96%BE-1eb53a?style=for-the-badge&labelColor=1f2328" alt="Ўзбекча"></a></summary>

### 🎯 Бу лаборатория нима

6+ йиллик дастурчилик тажрибасидан кейин **SOC / Blue Team** йўналишига ўтяпман.
Бу репо — менинг очиқ лаборатория дафтарим: ҳар ҳафта кичик «компания тармоғи»нинг
битта қисмини қураман, уни **фақат ўзимнинг изоляцияланган лабораториямда** ҳужумга
учратаман ва ҳужум логларда қандай кўринишини, уни қандай аниқлашни ёзиб бораман.

> Ҳар бир ҳафтада ҳисобот бор: аниқ буйруқлар, далиллар, нима нотўғри кетгани
> ва нимани ўргангани.

### 🗺️ Йўл харитаси

| Ҳафта | Мавзу | Ҳолат | Ҳисобот |
|:---:|---|:---:|---|
| **1** | Лаборатория асоси: KVM, изоляцияланган тармоқ, snapshot · Linux логлари · **SSH brute-force'ни аниқлаш** | ✅ Тайёр | [Ўзб](week01/README.uz.md) · [EN](week01/README.md) |
| 2 | Windows 11: Event Logs (4624 / 4625 / 4688), audit policy, PowerShell логлари, **Sysmon** | 🔜 Кейинги | — |
| 3 | **Wazuh SIEM**: Linux + Windows агентлари, Sysmon логларини улаш | ⏳ Режада | — |
| 4 | **MITRE ATT&CK** + Atomic Red Team: 5 техника → event → alert | ⏳ Режада | — |
| 5 | Active Directory лаборатория: DC, OU, GPO, Kerberos / NTLM | ⏳ Режада | — |
| 6 | AD ҳужумлари ва уларни аниқлаш | ⏳ Режада | — |
| 7 | OPNsense firewall: сегментация, LAN / DMZ / ATTACK | ⏳ Режада | — |
| 8 | WAF: DVWA / Juice Shop олдида ModSecurity | ⏳ Режада | — |

### 🏗️ Лаборатория архитектураси (мақсад)

```mermaid
flowchart LR
    subgraph HOST["💻 Ҳост: Debian 13 + KVM/libvirt"]
        direction LR
        FW["🧱 OPNsense<br/>(7-ҳафта)"]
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
        LNX["🐧 ubuntu01<br/>✅ 1-ҳафта"]
        SIEM["📊 Wazuh SIEM<br/>(3-ҳафта)"]
    end
    FW --- LAN
    FW --- DMZ
    FW --- ATTACK
    DC -. логлар .-> SIEM
    WIN -. логлар .-> SIEM
    WEB -. логлар .-> SIEM
    LNX -. логлар .-> SIEM
    KALI == "ҳужумлар (фақат лаб)" ==> WIN
```

**Ҳозир:** битта изоляцияланган libvirt тармоғи `10.10.50.0/24` (интернетга ва уй тармоғига
йўл йўқ) ва `ubuntu01`. Қолганлари ҳафтама-ҳафта қўшилади.

### 🔍 Асосий топилмалар

| Топилма | SOC'да нега муҳим |
|---|---|
| Snapshot'дан тиклаш **2 дақиқадан кам** вақт олди, лекин бузилган ҳолатнинг **логларини ҳам ўчирди** | Тиклаш далилни йўқ қилади → аввал сақлаш, кейин логларни SIEM'га юбориш |
| `auth.log` **5** та, journald эса **6** та муваффақиятсиз киришни кўрсатди | rsyslog такрорланган қаторларни бирлаштиради; ҳар доим иккинчи манба билан текшириш |
| Битта IP'дан 6 та муваффақиятсиз SSH кириш, жумладан мавжуд бўлмаган фойдаланувчи | Классик **brute force** (MITRE **T1110**) |
| Машқда орқа эшик аккаунт яратилди ва олиб ташланди | Локал аккаунт орқали persistence (MITRE **T1136.001**) |

### 🧰 Амалиётдаги кўникмалар

`Linux логлари (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`тармоқ сегментацияси` · `snapshot ва backup` · `SSH hardening` · `MITRE ATT&CK` ·
`инцидент ҳисоботлари`

### 📁 Репо тузилиши

```
blue-team-homelab/
├── README.md          ← шу саҳифа (EN / ЎЗБ / РУ)
└── week01/
    ├── README.md          ← тўлиқ ҳисобот (EN)
    ├── README.uz.md       ← тўлиқ ҳисобот (ЎЗБ)
    └── lab-isolated.xml   ← libvirt тармоқ конфигурацияси
```

### ⚖️ Этика

Барча ҳужумлар **фақат** ўзимга тегишли виртуал машиналарда, изоляцияланган тармоқда бажарилади.
Бу лабораторияда ва ҳисоботларда ҳеч қандай ҳақиқий компания, мактаб ёки шахсий маълумот ишлатилмайди.

</details>

<details>
<summary><a name="lang-ru"><img height="44" src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA_%D0%A0%D0%A3%D0%A1%D0%A1%D0%9A%D0%98%D0%99-%D0%A7%D0%B8%D1%82%D0%B0%D1%82%D1%8C_%D0%BD%D0%B0_%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%BE%D0%BC_%E2%96%BE-d52b1e?style=for-the-badge&labelColor=1f2328" alt="Русский"></a></summary>

### 🎯 Что это за лаборатория

После 6+ лет в разработке ПО я перехожу в **SOC / Blue Team**.
Этот репозиторий — мой открытый лабораторный журнал: каждую неделю я собираю одну часть
небольшой «корпоративной сети», атакую её **только внутри своей изолированной лаборатории**
и описываю, как атака выглядит в логах и как её обнаружить.

> По каждой неделе есть отчёт: точные команды, доказательства, что пошло не так
> и что я понял.

### 🗺️ План

| Неделя | Тема | Статус | Отчёт |
|:---:|---|:---:|---|
| **1** | Основа лаборатории: KVM, изолированная сеть, снапшоты · логи Linux · **обнаружение SSH brute-force** | ✅ Готово | [EN](week01/README.md) · [Ўзб](week01/README.uz.md) |
| 2 | Windows 11: Event Logs (4624 / 4625 / 4688), audit policy, логирование PowerShell, **Sysmon** | 🔜 Далее | — |
| 3 | **Wazuh SIEM**: агенты Linux + Windows, приём логов Sysmon | ⏳ В плане | — |
| 4 | **MITRE ATT&CK** + Atomic Red Team: 5 техник → события → алерты | ⏳ В плане | — |
| 5 | Лаборатория Active Directory: DC, OU, GPO, Kerberos / NTLM | ⏳ В плане | — |
| 6 | Атаки на AD и их детектирование | ⏳ В плане | — |
| 7 | Межсетевой экран OPNsense: сегментация LAN / DMZ / ATTACK | ⏳ В плане | — |
| 8 | WAF: ModSecurity перед DVWA / Juice Shop | ⏳ В плане | — |

### 🏗️ Архитектура лаборатории (цель)

```mermaid
flowchart LR
    subgraph HOST["💻 Хост: Debian 13 + KVM/libvirt"]
        direction LR
        FW["🧱 OPNsense<br/>(неделя 7)"]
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
        LNX["🐧 ubuntu01<br/>✅ неделя 1"]
        SIEM["📊 Wazuh SIEM<br/>(неделя 3)"]
    end
    FW --- LAN
    FW --- DMZ
    FW --- ATTACK
    DC -. логи .-> SIEM
    WIN -. логи .-> SIEM
    WEB -. логи .-> SIEM
    LNX -. логи .-> SIEM
    KALI == "атаки (только лаба)" ==> WIN
```

**Сейчас:** одна изолированная сеть libvirt `10.10.50.0/24` (без выхода в интернет и в домашнюю сеть)
и `ubuntu01`. Остальное добавляется по неделям.

### 🔍 Главные находки

| Находка | Почему это важно в SOC |
|---|---|
| Восстановление из снапшота заняло **< 2 мин**, но **стёрло и логи** скомпрометированного состояния | Восстановление уничтожает улики → сначала сохранить, затем отправлять логи в SIEM |
| `auth.log` показал **5** неудачных входов, journald — **6** | rsyslog объединяет повторяющиеся строки; всегда сверяться со вторым источником |
| 6 неудачных SSH-входов с одного IP, включая несуществующего пользователя | Классический **brute force** (MITRE **T1110**) |
| В учениях создана и удалена бэкдор-учётка | Закрепление через локальную учётную запись (MITRE **T1136.001**) |

### 🧰 Отработанные навыки

`логи Linux (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`сегментация сети` · `снапшоты vs бэкапы` · `SSH hardening` · `MITRE ATT&CK` ·
`отчёты по инцидентам`

### 📁 Структура репозитория

```
blue-team-homelab/
├── README.md          ← эта страница (EN / ЎЗБ / РУ)
└── week01/
    ├── README.md          ← полный отчёт (EN)
    ├── README.uz.md       ← полный отчёт (ЎЗБ)
    └── lab-isolated.xml   ← конфигурация сети libvirt
```

### ⚖️ Этика

Все атаки выполняются **только** против моих собственных виртуальных машин в изолированной сети.
В лаборатории и отчётах не используются реальные данные компаний, школ или людей.

</details>
