# blue-team-lab

Personal SOC / Blue Team lab for cybersecurity monitoring, attack simulation, and incident response practice.

---

> 📺 **Channel YouTube:** [Very Research — @veryresearch](https://www.youtube.com/@veryresearch) · 💻 **GitHub:** [veryacademy057-del](https://github.com/veryacademy057-del)

## 📖 Tentang

Lab SOC/Blue Team pribadi: menyiapkan jaringan lab (Ubuntu Server, Kali Linux, Metasploitable 2), membangun Active Directory domain controller, lalu mengirim log Windows ke Splunk dengan Sysmon dan Universal Forwarder.

## 📚 Daftar Modul

| # | Modul | Isi | Video |
|:-:|-------|-----|:-----:|
| 1 | [Ubuntu Server — Static IP untuk SIEM](./ubuntu-server-network/) | Konfigurasi IP statis Ubuntu Server 22.04 untuk SOC Lab. | [▶️ Tonton](https://youtu.be/08Sz69p3bFg) |
| 2 | [Kali Linux — IP Static](./kali-linux/) | Konfigurasi IP statis Kali Linux (attacker) 10.200.200.10. | [▶️ Tonton](https://youtu.be/3DQyQVyRMII) |
| 3 | [Metasploitable 2 — IP Static](./metasploitable/) | Konfigurasi IP statis Metasploitable 2 sebagai target rentan. | [▶️ Tonton](https://youtu.be/3DQyQVyRMII) |
| 4 | [Active Directory Domain Controller](./active-directory/) | AD DS di Windows Server + join Windows 10 ke domain soclabs.local. | [▶️ Tonton](https://youtu.be/MsW7DhdrsP4) |
| 5 | [Windows Log Monitoring — Splunk + Sysmon](./windows-log-monitoring-splunk/) | Splunk Universal Forwarder + Sysmon mengirim log Windows ke Splunk Server. | — |

## 🚀 Cara Mengikuti Lab

1. Ikuti modul sesuai urutan pada tabel di atas.
2. Tiap modul punya README sendiri berisi konsep, langkah praktik, verifikasi, dan troubleshooting bila ada.
3. Video YouTube di kolom terakhir adalah penjelasan langkah demi langkah untuk modul tersebut.
4. Jalankan praktik di lingkungan yang sah: VM lab sendiri atau platform latihan seperti TryHackMe.

## 🧰 Prasyarat

- VirtualBox
- Ubuntu Server 22.04 LTS
- Kali Linux (attacker) dan Metasploitable 2 (target)
- Windows Server (2012/2016) + Windows 10 Pro
- Splunk + Sysmon + Universal Forwarder

## 🗂️ Struktur Repo

```text
blue-team-lab/
├── ubuntu-server-network/
├── kali-linux/
├── metasploitable/
├── active-directory/
├── windows-log-monitoring-splunk/
├── LICENSE
└── README.md
```

## 📌 Catatan

- Video pembuka seri (tanpa folder modul): "Membangun Personal SOC Lab: Topologi Jaringan & Setup Virtual Machine" — https://youtu.be/7S4C7bxT_Jw
- Modul Kali Linux dan Metasploitable memakai video yang sama karena satu video membahas konfigurasi keduanya sekaligus.
- Semua praktik dijalankan di VM sendiri (VirtualBox) dalam jaringan host-only.

## 🔗 Tautan

- ▶️ YouTube: https://www.youtube.com/@veryresearch
- 💻 GitHub: https://github.com/veryacademy057-del

## 📝 Lisensi

MIT — lihat [LICENSE](./LICENSE).
