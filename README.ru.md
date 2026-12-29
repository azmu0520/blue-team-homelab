<div align="center">

# 🛡️ Blue Team Home Lab

**Практическая SOC-лаборатория, собранная с нуля на одном ноутбуке:
логи → детектирование → SIEM → реагирование на инциденты.**

![Status](https://img.shields.io/badge/status-week%201%20of%2012%20done-2ea44f?style=for-the-badge)
![Focus](https://img.shields.io/badge/focus-SOC%20%2F%20Blue%20Team-0969da?style=for-the-badge)

![KVM](https://img.shields.io/badge/KVM%20%2F%20libvirt-hypervisor-555?logo=linux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11%20%2F%20Server-0078D6?logo=windows&logoColor=white)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3BB5E8)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-C8102E)

<a href="README.en.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_ENGLISH-open_%E2%86%97-57606a?style=for-the-badge&labelColor=1f2328" alt="ENGLISH"></a>&nbsp;<a href="README.uz.md"><img src="https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%BF_%D0%8E%D0%97%D0%91%D0%95%D0%9A%D0%A7%D0%90-open_%E2%86%97-57606a?style=for-the-badge&labelColor=1f2328" alt="ЎЗБЕКЧА"></a>&nbsp;<a href="README.ru.md"><img src="https://img.shields.io/badge/%F0%9F%87%B7%F0%9F%87%BA_%D0%A0%D0%A3%D0%A1%D0%A1%D0%9A%D0%98%D0%99-%E2%9C%94_selected-d52b1e?style=for-the-badge&labelColor=1f2328" alt="РУССКИЙ"></a>

</div>

---

## 🎯 Что это за лаборатория

После 6+ лет в разработке ПО я перехожу в **SOC / Blue Team**.
Этот репозиторий — мой открытый лабораторный журнал: каждую неделю я собираю одну часть
небольшой «корпоративной сети», атакую её **только внутри своей изолированной лаборатории**
и описываю, как атака выглядит в логах и как её обнаружить.

> По каждой неделе есть отчёт: точные команды, доказательства, что пошло не так
> и что я понял.

## 🗺️ План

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

## 🏗️ Архитектура лаборатории (цель)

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

## 🔍 Главные находки

| Находка | Почему это важно в SOC |
|---|---|
| Восстановление из снапшота заняло **< 2 мин**, но **стёрло и логи** скомпрометированного состояния | Восстановление уничтожает улики → сначала сохранить, затем отправлять логи в SIEM |
| `auth.log` показал **5** неудачных входов, journald — **6** | rsyslog объединяет повторяющиеся строки; всегда сверяться со вторым источником |
| 6 неудачных SSH-входов с одного IP, включая несуществующего пользователя | Классический **brute force** (MITRE **T1110**) |
| В учениях создана и удалена бэкдор-учётка | Закрепление через локальную учётную запись (MITRE **T1136.001**) |

## 🧰 Отработанные навыки

`логи Linux (journalctl, auth.log, last)` · `grep / awk / sort / uniq` · `KVM / libvirt / virsh` ·
`сегментация сети` · `снапшоты vs бэкапы` · `SSH hardening` · `MITRE ATT&CK` ·
`отчёты по инцидентам`

## 📁 Структура репозитория

```
blue-team-homelab/
├── README.md / .uz.md / .ru.md   ← главная страница (EN / ЎЗБ / РУ)
└── week01/
    ├── README.md          ← полный отчёт (EN)
    ├── README.uz.md       ← полный отчёт (ЎЗБ)
    └── lab-isolated.xml   ← конфигурация сети libvirt
```

## ⚖️ Этика

Все атаки выполняются **только** против моих собственных виртуальных машин в изолированной сети.
В лаборатории и отчётах не используются реальные данные компаний, школ или людей.
