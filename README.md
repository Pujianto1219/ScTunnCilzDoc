<div align="center">

# AcilShop | Tunneling Script

### SSH • VMess • VLESS • Trojan • OpenVPN — satu script, semua protokol

[![Ubuntu](https://img.shields.io/badge/Ubuntu-20.04%20%7C%2022.04%20%7C%2024.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Debian](https://img.shields.io/badge/Debian-11%20%7C%2012-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org)
[![Xray](https://img.shields.io/badge/Xray-Core-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/XTLS/Xray-core)
[![Cloudflare](https://img.shields.io/badge/Installer-Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://install.acilshop.my.id)
[![License](https://img.shields.io/badge/Lisensi-Per%20IP%20VPS-0284c7?style=for-the-badge)](https://install.acilshop.my.id)

**Development by AcilOffcial** ·
[Website](https://www.acilshop.my.id) ·
[Installer](https://install.acilshop.my.id) ·
[API Documentation](https://install.acilshop.my.id/api-doc) ·
[Telegram](https://t.me/AcilOffcial)

</div>

---

## Tampilan Script

<table>
<tr>
<td align="center"><img src="docs/dashboard.svg" width="360" alt="Dashboard AcilShop Tunneling Script"><br><b>Dashboard Server</b></td>
<td align="center"><img src="docs/menu.svg" width="360" alt="Menu AcilShop Tunneling Script"><br><b>Menu Utama</b></td>
</tr>
</table>

---

## Fitur

| Kategori | Isi |
|---|---|
| **Protokol** | SSH WebSocket, VMess, VLESS, Trojan, OpenVPN (TCP/UDP/WS-SSL), SlowDNS, UDP Custom, BadVPN |
| **Manajemen Akun** | Buat, trial, perpanjang, hapus, cek login — semua dari menu |
| **Limit** | Limit IP dan limit kuota per akun untuk SSH, VMess, VLESS, Trojan |
| **Backup & Restore** | Backup satu pesan ke Telegram lengkap dengan File ID, restore cukup tempel File ID — aman walau VPS di-rebuild |
| **Update** | Update menu otomatis dari server installer, tanpa instal ulang |
| **API** | REST API `acil-api` untuk bot Telegram dan panel — [dokumentasi](https://install.acilshop.my.id/api-doc) |
| **Lisensi** | Installer berlisensi per IP VPS, dilayani dari Cloudflare |

---

## Instalasi

> **Syarat:** VPS Ubuntu/Debian, akses root, dan IP VPS sudah didaftarkan lisensinya.
> Belum punya lisensi? Hubungi admin di [Telegram @AcilOffcial](https://t.me/AcilOffcial)
> atau WhatsApp **0877339947799**.

### 1. Install Biasa

```bash
apt install wget curl jq xz-utils -y && if [[ -z $(cat /etc/resolv.conf | grep "8.8.8.8") ]]; then echo "nameserver 8.8.8.8" >> /etc/resolv.conf; echo "nameserver 8.8.4.4" >> /etc/resolv.conf; fi && wget -q https://install.acilshop.my.id/script/setup-main && chmod +x setup-main && ./setup-main
```

### 2. Install Menggunakan Screen *(disarankan)*

Instalasi tetap berjalan di dalam screen walau koneksi SSH terputus.
Kembali ke prosesnya kapan saja dengan `screen -r acilshop`.

```bash
apt install screen wget curl jq xz-utils -y && if [[ -z $(cat /etc/resolv.conf | grep "8.8.8.8") ]]; then echo "nameserver 8.8.8.8" >> /etc/resolv.conf; echo "nameserver 8.8.4.4" >> /etc/resolv.conf; fi && wget -q https://install.acilshop.my.id/script/setup-main && chmod +x setup-main && screen -S acilshop ./setup-main
```

### 3. Update Manual

Untuk VPS yang sudah terinstal — memperbarui menu ke versi terbaru
tanpa instal ulang. Menu lama dicadangkan otomatis.

```bash
wget -q https://install.acilshop.my.id/files/update.sh && chmod +x update.sh && ./update.sh
```

Setelah instalasi selesai, ketik `menu` untuk membuka menu utama.

---

## Dokumentasi & Tautan

| | |
|---|---|
| 🌐 Website resmi | [www.acilshop.my.id](https://www.acilshop.my.id) |
| 📦 Server installer | [install.acilshop.my.id](https://install.acilshop.my.id) |
| 📖 API Documentation | [install.acilshop.my.id/api-doc](https://install.acilshop.my.id/api-doc) |
| 🤖 Bot VPN API | [github.com/Pujianto1219/bot-vpn-api](https://github.com/Pujianto1219/bot-vpn-api) |

## Kontak Admin

- **Telegram:** [@AcilOffcial](https://t.me/AcilOffcial)
- **WhatsApp:** [0877339947799](https://wa.me/62877339947799)
- **Website:** [www.acilshop.my.id](https://www.acilshop.my.id)

---

<div align="center">

**AcilShop | Tunneling Script** — Development by **AcilOffcial**

</div>
