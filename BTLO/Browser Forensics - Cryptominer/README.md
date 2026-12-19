# Browser Forensics - Cryptominer — BTLO

> **Platform:** Blue Team Labs Online
> **Category:** Digital Forensics / Browser Forensics
> **Difficulty:** Easy
> **Status:** ✅ Completed
> **Date:** 2026-12-19
> **Time Spent:** ~1 jam

---

## 📌 Prolog

SOC dapet alert soal traffic yang berkaitan dengan crypto mining dari PC yang baru aja join ke network. Tim incident response langsung gerak dan nemuin kalau traffic-nya berasal dari browser application. Setelah semua data browser dikumpulin pakai FTK Imager, tugasnya adalah pakai file `.ad1` itu buat investigasi aktivitas crypto mining-nya.

---

## 🎯 Scenario

SOC dapet alert soal traffic yang berkaitan dengan crypto mining dari PC yang baru aja join ke network. Tim incident response langsung gerak dan nemuin kalau traffic-nya berasal dari browser application. Setelah semua data browser dikumpulin pakai FTK Imager, tugasnya adalah pakai file `.ad1` itu buat investigasi aktivitas crypto mining-nya.

---

## ❓ Questions

1. How many browser-profiles are present in Google Chrome?
2. What is the name of the browser theme installed on Google Chrome?
3. Identify the Extension ID and Extension Name of the cryptominer
4. What is the description text of this extension?
5. What is the name of the specific javascript web miner used in the browser extension?
6. How many hashes is the crypto miner calculating per second?
7. What is the public key associated with this mining activity?
8. What is the URL of the official Twitter page of the javascript web miner?

---

## 🔍 Answer & Walkthrough

File `.ad1` dibuka di FTK Imager lewat **File → Add Evidence Item → Image File**, lalu di-browse ke struktur folder profile Chrome: `Users/[user]/AppData/Local/Google/Chrome/User Data/`.

### 1. How many browser-profiles are present in Google Chrome?

Di dalam folder `User Data`, ada 2 folder profile: `Default` dan `Profile 1`.

![Browser profile folders](./assets/user.png)

**Jawaban:** `2`

---

### 2. What is the name of the browser theme installed on Google Chrome?

Theme di Chrome juga tersimpan sebagai extension di folder `Extensions/` profile `Default`. Dibanding buka satu-satu lewat `Preferences`, langsung cari ke folder `_locales/en/messages.json` extension yang berfungsi sebagai theme — dipilih locale `en` karena isinya cuma translasi per bahasa, bukan konten yang beda. Field `appName.message` di situ nunjukin nama theme-nya.

![messages.json theme name](./assets/name%20of%20theme.png)

**Jawaban:** `Earth in Space`

---

### 3. Identify the Extension ID and Extension Name of the cryptominer

Masih di folder `Extensions/` profile `Default`, buka `manifest.json` tiap folder extension satu per satu sampai ketemu yang mencurigakan. Folder dengan ID `egnfmleidkolminhjlkaomjefheafbbb` punya field `name` yang jelas-jelas nunjukin fungsi mining.

![manifest.json cryptominer extension](./assets/manifest%20of%20crypto.png)

**Jawaban:** Extension ID `egnfmleidkolminhjlkaomjefheafbbb`, Extension Name `DFP Cryptocurrency Miner`

---

### 4. What is the description text of this extension?

Masih dari `manifest.json` extension yang sama, field `description` (lihat screenshot di soal #3).

**Jawaban:** `Allows staff members to mine cryptocurrency in the background of their web browser`

---

### 5. What is the name of the specific javascript web miner used in the browser extension?

`manifest.json` nunjukin `background.js` sebagai background script extension. Setelah di-export dan dibuka, isinya nge-load `<script src="https://crypto-loot.com/lib/miner.min.js">` dan inisialisasi object `CryptoLoot.Anonymous(...)`.

![background.js miner script](./assets/bacground%20js.png)

**Jawaban:** `crypto-loot`

---

### 6. How many hashes is the crypto miner calculating per second?

Masih di `background.js`, ada `setInterval` tiap 1000ms (1 detik) yang manggil `miner.getHashesPerSecond(20)` buat update stats hashrate (lihat screenshot di soal #5).

**Jawaban:** `20`

---

### 7. What is the public key associated with this mining activity?

Parameter pertama di constructor `CryptoLoot.Anonymous('b23efb4650150d5bc5b2de6f05267272cada06d985a0', {...})` adalah site/public key yang dipakai buat mining session (lihat screenshot di soal #5).

**Jawaban:** `b23efb4650150d5bc5b2de6f05267272cada06d985a0`

---

### 8. What is the URL of the official Twitter page of the javascript web miner?

Verifikasi domain `crypto-loot.com` lewat urlscan.io, ketemu referensi social media resmi di footer situsnya, mengarah ke akun Twitter/X `@CryptoLootMiner`.

![crypto-loot.com homepage](./assets/url%20crypto%20loot.png)

![urlscan.io source crypto-loot.com](./assets/url-scan.png)

![Crypto Loot official Twitter/X account](./assets/twitter%20account.png)

**Jawaban:** `twitter.com/CryptoLootMiner`

---

## 🚨 Key Findings / IOCs

| Tipe | Value | Keterangan |
|------|-------|------------|
| Extension ID | `egnfmleidkolminhjlkaomjefheafbbb` | Extension Chrome "DFP Cryptocurrency Miner" yang jadi sumber mining |
| Domain | `crypto-loot.com` | Host javascript web miner library (`miner.min.js`) |
| Site/Public Key | `b23efb4650150d5bc5b2de6f05267272cada06d985a0` | Identifier mining session, terhubung ke akun Crypto-Loot attacker |
| Social Reference | `twitter.com/CryptoLootMiner` | Akun resmi project Crypto-Loot |

---

## 🗺️ MITRE ATT&CK Mapping

| Tactic | Technique | ID | Keterangan |
|--------|-----------|----|------------|
| Impact | Resource Hijacking | T1496 | CPU korban dipakai buat mining cryptocurrency tanpa izin, lewat javascript miner di background browser |
| Persistence | Browser Extensions | T1176 | Extension "DFP Cryptocurrency Miner" terinstall di Chrome, jalan terus tiap browser dibuka |

---

## 📋 Summary — Attacker Behavior & Todo

### Attacker Behavior

Extension Chrome bernama "DFP Cryptocurrency Miner" terinstall di profile `Default`, menyamar sebagai tool legal ("allows staff members to mine cryptocurrency") padahal diam-diam nge-load javascript miner dari `crypto-loot.com` (library `miner.min.js`) begitu browser dibuka. Miner jalan di background dengan 3 threads (throttle 0.2) dan ngirim hasil mining ke site/public key attacker di Crypto-Loot — ini yang kedetect SOC sebagai traffic mencurigakan ke luar network.

### Todo / Follow-up

- [ ] Cek apakah extension yang sama juga ke-install di `Profile 1`
- [ ] Analisis network traffic (kalau tersedia pcap) buat konfirmasi koneksi ke `crypto-loot.com`
- [ ] Riset lebih lanjut soal project Crypto-Loot (sejarah, status shutdown, dampak penyalahgunaan)

---

## 📚 References

- [Crypto-Loot GitHub (self-hosted library)](https://github.com/Crypto-Loot/cryptoloot)
- [crypto-loot.com](https://crypto-loot.com)

---

*Writeup ini dibuat sebagai bagian dari perjalanan belajar Blue Team / SOC Analyst.*
