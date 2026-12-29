# 1-ҳафта: Лаборатория асоси ва Linux логларини таҳлил қилиш

🌐 [English](README.md) · **Ўзбекча**

**Мақсад:** изоляцияланган KVM лаборатория қуриш, биринчи Linux серверни ўрнатиш,
snapshot орқали тиклашни машқ қилиш ва логлардан SSH brute-force ҳужумини аниқлаш.

**Ҳост:** Debian 13, KVM/QEMU + libvirt + virt-manager

---

## 1. Лаборатория тармоғи

```
   Интернет  ✖  (йўл йўқ: изоляцияланган тармоқ, <forward> йўқ)
┌──────────────── ҳост (Debian 13) ─────────────────┐
│  уй Wi-Fi             ✖  лаборатория бу ерга уланмайди │
│                                                   │
│  virbr50 ── 10.10.50.1   (ҳостнинг лаборатория томони) │
│     │   тармоқ: lab-isolated  10.10.50.0/24       │
│     │   DHCP:   10.10.50.100 – .200               │
│     └── ubuntu01   10.10.50.104  (Ubuntu 24.04.5) │
│                                                   │
│  VM дисклари: /data/lab/disks   ISO: /data/lab/iso │
└───────────────────────────────────────────────────┘
```

| VM | ОС | vCPU | RAM | Диск | Тармоқ |
|---|---|---|---|---|---|
| ubuntu01 | Ubuntu Server 24.04.5 LTS | 2 | 2 GB | 20 GB qcow2 (ичида LVM) | lab-isolated |

Тармоқ конфигурацияси: [`lab-isolated.xml`](lab-isolated.xml). Унда `<forward>` элементи йўқ,
шунинг учун VM'лар бир-бирини ва ҳостни кўради, лекин интернетга ҳам, уй тармоғига ҳам
чиқа олмайди. Буни текширдим: Ubuntu ўрнатувчиси тармоқ кўзгусисиз (mirror) давом этди,
`motd` эса `changelogs.ubuntu.com`га уланолмади.

## 2. Қуриш қадамлари (қисқача)

```bash
sudo apt update && sudo apt install libvirt-daemon-system libvirt-clients virt-manager
sudo usermod -aG libvirt "$USER"                      # -a: қўшиш, бошқа гуруҳлардан чиқармайди
sudo virsh net-define lab-isolated.xml && sudo virsh net-start lab-isolated && sudo virsh net-autostart lab-isolated
sha256sum -c SHA256SUMS --ignore-missing              # ISO яхлитлиги: OK
sudo virt-install --name ubuntu01 --osinfo ubuntu24.04 --memory 2048 --vcpus 2 \
  --disk path=/data/lab/disks/ubuntu01.qcow2,size=20,format=qcow2 \
  --cdrom /data/lab/iso/ubuntu-24.04.5-live-server-amd64.iso \
  --network network=lab-isolated --graphics spice --noautoconsole
```

## 3. Snapshot ва тиклаш машқи

| Қадам | Буйруқ | Натижа |
|---|---|---|
| Тоза snapshot (VM ўчиқ) | `sudo virsh snapshot-create-as ubuntu01 clean "Fresh install"` | `clean` яратилди |
| Бузилишни симуляция қилиш | `sudo useradd -m hacker` + `echo HACKED \| sudo tee /etc/motd` | орқа эшик фойдаланувчи (T1136.001) + defacement |
| Тиклаш | `sudo virsh snapshot-revert ubuntu01 clean && sudo virsh start ubuntu01` | **2 дақиқадан кам** |
| Исбот | `grep hacker /etc/passwd` | бўш: орқа эшик йўқолди |

**Сабоқ:** тиклаш бузилган ҳолатдаги логларни ҳам ўчириб юборди (`last -x` у boot'ни
кўрсатмади). Тиклаш далилларни йўқ қилади. Шунинг учун ҳақиқий инцидентда аввал далилни
сақлаш, кейин тиклаш, логларни эса ҳостдан ташқарига, SIEM'га юбориш керак. Бу 3-ҳафта (Wazuh).

## 4. SSH brute-force'ни аниқлаш

Ҳостдан 6 марта муваффақиятсиз SSH кириш қилдим (3 × мавжуд бўлмаган `hacker`,
3 × `labadmin`), кейин `ubuntu01` ичида текширдим.

| Текширув | Натижа |
|---|---|
| `grep "Failed password" /var/log/auth.log \| wc -l` | **5** қатор |
| `grep -c "message repeated" /var/log/auth.log` | 1: rsyslog иккита бир хил қаторни бирлаштирган |
| `journalctl -u ssh \| grep -c "Failed password"` | **6** та уриниш (ҳақиқий сон) |
| Манба IP | ҳаммаси `10.10.50.1` дан (битта манба → brute force, MITRE T1110) |

**Хулоса:** `wc -l` воқеаларни эмас, қаторларни санайди. Ҳар доим иккинчи лог манбаси
билан солиштириш керак.

## 5. Ўнта лог буйруғи

| # | Буйруқ | Нимани кўрсатади | SOC аналитик нега ишлатади |
|---|---|---|---|
| 1 | `journalctl -n 10 --no-pager` | охирги 10 та журнал ёзуви | ҳозиргина нима бўлганини тез кўриш |
| 2 | `journalctl -u ssh --no-pager` | битта хизмат (unit) ёзувлари | текширувда битта daemon'га эътибор қаратиш |
| 3 | `journalctl --since today -t sudo` | бугунги sudo ишлатилиши | ким root сифатида нима қилгани |
| 4 | `systemctl status <service> --no-pager` | хизмат ҳолати, дастур йўли, PID, охирги логлар | нотаниш ёки шубҳали хизматларни топиш (T1543) |
| 5 | `last -x \| head` | киришлар, reboot ва shutdown'лар | вақт чизиғи: ким кирди, қачон қайта ёқилди |
| 6 | `sudo lastb` | муваффақиятсиз киришлар | brute force'ни тез текшириш |
| 7 | `grep "Failed password" /var/log/auth.log` | нотўғри SSH пароллари | парол тахмин қилишнинг хом далили |
| 8 | `grep "Failed password" /var/log/auth.log \| wc -l` | муваффақиятсиз қаторлар сони | ҳужум ҳажмини ўлчаш |
| 9 | `grep "Failed password" /var/log/auth.log \| awk '{print $(NF-3)}' \| sort \| uniq -c` | ҳар бир IP'дан нечта уриниш | ҳужумчи IP'сини топиш |
| 10 | `grep -E "Invalid user\|Accepted" /var/log/auth.log` | тахмин қилинган логинлар ва муваффақиятли киришлар | «кўп Failed, кейин Accepted» = brute force муваффақиятли бўлган |

## 6. Нимани ўргандим

- Изоляцияланган тармоқ сегментациянинг энг оддий кўриниши: лаборатория VM'лари ҳостни
  кўради, лекин интернет ва уй тармоғига чиқа олмайди. Буни ўрнатувчи ва `motd` хатоларидан исботладим.
- Snapshot backup эмас. Иккаласи ҳам маълум бир вақтдаги нусха, лекин snapshot ўша диск
  файлининг ичида сақланади. Диск йўқолса ёки шифрланса, snapshot ҳам йўқолади.
- Snapshot'дан тиклаш тез (2 дақиқадан кам), лекин бузилган ҳолатнинг логларини ҳам ўчиради.
  Ҳақиқий инцидентда: аввал далилни сақлаш, кейин тиклаш ва логларни SIEM'га юбориш.
- «Inactive» ҳар доим «ўчиқ» дегани эмас: Ubuntu `sshd`'ни `ssh.socket` орқали эҳтиёж бўлганда ишга туширади.
- Битта лог манбасидаги рақамлар чалғитиши мумкин (`auth.log` 5 қатор, journald 6 воқеа),
  шунинг учун хулоса ёзишдан олдин ҳар доим иккинчи манба билан текшираман.

## 7. Дуч келган муаммолар

| Муаммо | Сабаб | Ечим |
|---|---|---|
| `apt install` → `404 Not Found` | пакетлар рўйхати эскирган (Debian 13.7 → 13.8) | `sudo apt update` |
| `virt-install` → `No module named 'gi'` | pyenv'нинг `python3`'и тизим Python'ини тўсиб қўйган | `sudo` билан ишга тушириш (тоза PATH) |
| `ssh` хизмати `inactive` | Ubuntu 24.04 sshd'ни `ssh.socket` орқали ёқади | `systemctl is-active ssh.socket` ни текшириш |
| `virbr50 DOWN` | ҳали VM уланмаган | нормал, VM ёқилганда `UP` бўлади |
