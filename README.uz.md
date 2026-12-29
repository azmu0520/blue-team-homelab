<div align="center">

# 🛡️ Blue Team Home Lab

**Битта ноутбукда нолдан қурилган амалий SOC лаборатория:
логлар → аниқлаш → SIEM → инцидентга жавоб.**

![Status](https://img.shields.io/badge/status-week%201%20of%2012%20done-2ea44f?style=for-the-badge)
![Focus](https://img.shields.io/badge/focus-SOC%20%2F%20Blue%20Team-0969da?style=for-the-badge)

![KVM](https://img.shields.io/badge/KVM%20%2F%20libvirt-hypervisor-555?logo=linux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11%20%2F%20Server-0078D6?logo=windows&logoColor=white)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3BB5E8)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-C8102E)

<a href="README.en.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_ENGLISH-open_%E2%86%97-57606a?style=for-the-badge&labelColor=1f2328" alt="ENGLISH"></a>&nbsp;<a href="README.uz.md"><img src="https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%BF_%D0%8E%D0%97%D0%91%D0%95%D0%9A%D0%A7%D0%90-%E2%9C%94_selected-1eb53a?style=for-the-badge&labelColor=1f2328" alt="ЎЗБЕКЧА"></a>&nbsp;<a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA_%D0%A0%D0%A3%D0%A1%D0%A1%D0%9A%D0%98%D0%99-open_%E2%86%97-57606a?style=for-the-badge&labelColor=1f2328" alt="РУССКИЙ"></a>

</div>

---

## 🎯 Бу лаборатория нима

6+ йиллик дастурчилик тажрибасидан кейин **SOC / Blue Team** йўналишига ўтяпман.
Бу репо — менинг очиқ лаборатория дафтарим: ҳар ҳафта кичик «компания тармоғи»нинг
битта қисмини қураман, уни **фақат ўзимнинг изоляцияланган лабораториямда** ҳужумга
учратаман ва ҳужум логларда қандай кўринишини, уни қандай аниқлашни ёзиб бораман.

> Ҳар бир ҳафтада ҳисобот бор: аниқ буйруқлар, далиллар, нима нотўғри кетгани
> ва нимани ўргангани.

## 🗺️ Йўл харитаси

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

## 🏗️ Лаборатория архитектураси (мақсад)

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

## 🔍 Асосий топилмалар

| Топилма | SOC'да нега муҳим |
|---|---|
| Snapshot'дан тиклаш **2 дақиқадан кам** вақт олди, лекин бузилган ҳолатнинг **логларини ҳам ўчирди** | Тиклаш далилни йўқ қилади → аввал сақлаш, кейин логларни SIEM'га юбориш |
| `auth.log` **5** та, journald эса **6** та муваффақиятсиз киришни кўрсатди | rsyslog такрорланган қаторларни бирлаштиради; ҳар доим иккинчи манба билан текшириш |
| Битта IP'дан 6 та муваффақиятсиз SSH кириш, жумладан мавжуд бўлмаган фойдаланувчи | Классик **brute force** (MITRE **T1110**) |
| Машқда орқа эшик аккаунт яратилди ва олиб ташланди | Локал аккаунт орқали persistence (MITRE **T1136.001**) |

## 🧰 Амалиётдаги кўникмалар

`Linux логлари (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`тармоқ сегментацияси` · `snapshot ва backup` · `SSH hardening` · `MITRE ATT&CK` ·
`инцидент ҳисоботлари`

## 📁 Репо тузилиши

```
blue-team-homelab/
├── README.md / .uz.md / .ru.md   ← бош саҳифа (EN / ЎЗБ / РУ)
└── week01/
    ├── README.md          ← тўлиқ ҳисобот (EN)
    ├── README.uz.md       ← тўлиқ ҳисобот (ЎЗБ)
    └── lab-isolated.xml   ← libvirt тармоқ конфигурацияси
```

## ⚖️ Этика

Барча ҳужумлар **фақат** ўзимга тегишли виртуал машиналарда, изоляцияланган тармоқда бажарилади.
Бу лабораторияда ва ҳисоботларда ҳеч қандай ҳақиқий компания, мактаб ёки шахсий маълумот ишлатилмайди.
