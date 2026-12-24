# Log Analysis – Compromised WordPress — BTLO

> **Platform:** Blue Team Labs Online
> **Category:** Endpoint Forensics
> **Difficulty:** Medium
> **Status:** 🔄 In Progress
> **Date:** 2026-12-24
> **Time Spent:** ~0 jam

---

## 📌 Prolog

Salah satu website WordPress kena compromise, tapi penyebabnya belum jelas. Hipotesis utama: ada plugin yang vulnerable terhadap remote code execution (RCE), yang kasih attacker akses ke underlying OS dari server.

Tactics yang terlibat: Defense Impairment, Credential Access.
Tools yang dipakai: Grep, Sort, Uniq, Apache Log Analyzer.

---

## 🎯 Scenario

Website WordPress ini kena compromise lewat jalur yang masih belum dikonfirmasi. Dugaan awal mengarah ke salah satu plugin yang installed punya celah RCE, yang bisa dimanfaatin attacker buat dapetin akses ke level OS server. Tugasnya: telusuri log yang ada buat rekonstruksi gimana attacker masuk, tool apa yang dipakai, plugin mana yang jadi entry point, sampai ke web shell yang ditinggalkan.

---

## ❓ Questions

1. Identify the URI of the admin login panel that the attacker gained access to (include the token)
2. Can you find two tools the attacker used?
3. The attacker tried to exploit a vulnerability in 'Contact Form 7'. What CVE was the plugin vulnerable to? (Do some research!)
4. What plugin was exploited to get access?
5. What is the name of the PHP web shell file?
6. What was the HTTP response code provided when the web shell was accessed for the final time?

---

## 🔍 Answer & Walkthrough

> 🔄 *Belum diisi — akan dilengkapi setelah pengerjaan selesai.*

---

## 🚨 Key Findings / IOCs

> 🔄 *Belum diisi.*

| Tipe | Value | Keterangan |
|------|-------|------------|
| IP Address | `...` | ... |
| File Hash | `...` | ... |
| Domain | `...` | ... |

---

## 🗺️ MITRE ATT&CK Mapping

> 🔄 *Belum diisi.*

| Tactic | Technique | ID | Keterangan |
|--------|-----------|----|------------|
| ... | ... | ... | ... |

---

## 📋 Summary — Attacker Behavior & Todo

> 🔄 *Belum diisi — akan dilengkapi setelah analisis selesai.*

### Attacker Behavior

🔄 Belum diisi.

### Todo / Follow-up

- [ ] Temukan URI admin login panel yang berhasil diakses attacker (termasuk token)
- [ ] Identifikasi dua tools yang dipakai attacker
- [ ] Riset CVE yang relevan dengan vulnerability di plugin Contact Form 7
- [ ] Konfirmasi plugin mana yang jadi entry point exploitation
- [ ] Temukan nama file PHP web shell yang ditinggalkan
- [ ] Cek HTTP response code terakhir saat web shell diakses

---

## 📚 References

- 🔄 Belum diisi.

---

*Writeup ini dibuat sebagai bagian dari perjalanan belajar Blue Team / SOC Analyst.*
