# Log Analysis – Compromised WordPress — BTLO

> **Platform:** Blue Team Labs Online
> **Category:** Endpoint Forensics
> **Difficulty:** Medium
> **Status:** ✅ Completed
> **Date:** 2026-12-24
> **Time Spent:** ~2 jam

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

Sebelum ke jawaban per soal, kronologi dari `access.log`-nya kurang lebih gini: admin sah (`172.21.0.1`) login dan install beberapa plugin pada **12 Jan 2021**. Dua hari kemudian, **14 Jan 2021**, muncul 7 IP berbeda dalam window waktu yang sangat singkat (jam 05:42 - 06:30) — polanya khas recon + brute force + exploitation attempt yang keliatan kayak satu actor yang gonta-ganti IP tiap kali kena block/rate-limit.

### 1. Identify the URI of the admin login panel that the attacker gained access to (include the token)

`grep` keyword "login" di `access.log` nunjukin site ini udah pakai fitur **Hide Backend** dari plugin iThemes Security (`better-wp-security`) — default `/wp-login.php` diproteksi pakai query param token, jadi akses sah harus nyertain `?itsec-hb-token=adminlogin`. Token ini juga yang dipakai admin sah buat login normal, dan belakangan jadi target brute force attacker dari beberapa IP berbeda.

**Proof (login attempt attacker):**
```
110.29.54.120 - - [14/Jan/2021:06:15:40 +0000] "POST /wp-login.php?itsec-hb-token=adminlogin HTTP/1.1" 403 3303 "-" "Mozilla/5.0 (X11; U; Linux i686; en-US; rv:1.9.0.6) Gecko/2009020410 Fedora/3.0.6-1.fc10 Firefox/3.0.10"
```

![Admin login URI dengan itsec-hb-token](./assets/01-admin-login-uri-token.png)

**Jawaban:** `/wp-login.php?itsec-hb-token=adminlogin`

---

### 2. Can you find two tools the attacker used?

Nyari user-agent yang keliatan "tool-like" pakai:
```bash
grep -E "nikto|gobuster|sqlmap|acunetix|wpscan" access.log
```
Ketemu 2 scanner/exploitation tool: **WPScan** (dari IP `119.241.22.121`) dan **sqlmap** (dari IP `168.22.54.119`).

**Proof:**
```
119.241.22.121 - - [14/Jan/2021:06:01:41 +0000] "GET / HTTP/1.1" 403 3160 "http://172.21.0.3/" "WPScan v3.8.10 (https://wpscan.org/)"
168.22.54.119 - - [14/Jan/2021:06:12:53 +0000] "POST /wp-login.php HTTP/1.1" 302 243 "-" "sqlmap/1.4.11#stable (http://sqlmap.org)"
```

![Dua tools attacker: WPScan & sqlmap](./assets/02-attacker-tools-sqlmap-wpscan.png)

**Jawaban:** `sqlmap`, `WPScan`

---

### 3. The attacker tried to exploit a vulnerability in 'Contact Form 7'. What CVE was the plugin vulnerable to?

Admin sah ternyata install & aktivasi plugin **Contact Form 7** di 12 Jan (sehari sebelum serangan), versi yang kebaca dari asset query string-nya `?ver=5.3.1`. Di 14 Jan, lima dari tujuh IP mencurigakan sempat ngintip plugin ini (`readme.txt`, static asset, direktori `uploads/`) dalam window waktu yang sama — khas automated recon.

**Proof (plugin activation by admin):**
```
172.21.0.1 - - [12/Jan/2021:15:57:07 +0000] "GET /wp-admin/plugins.php?action=activate&plugin=contact-form-7%2Fwp-contact-form-7.php&plugin_status=all&paged=1&s&_wpnonce=215b93b94d HTTP/1.1" 302 523
172.21.0.1 - - [12/Jan/2021:16:05:23 +0000] "GET /wp-content/plugins/contact-form-7/admin/css/styles.css?ver=5.3.1 HTTP/1.1" 200 2227
```

![Log aktivasi plugin Contact Form 7 oleh admin](./assets/03-contact-form-7-activation-log.png)

Nyari CVE yang cocok sama versi 5.3.1 di NVD, ketemu **CVE-2020-35489** — *"The contact-form-7 (aka Contact Form 7) plugin before 5.3.2 for WordPress allows Unrestricted File Upload and remote code execution because a filename may contain special characters."* Versi yang terinstall (5.3.1) persis masuk range vulnerable (`before 5.3.2`).

![Pencarian CVE-2020-35489](./assets/04-cve-2020-35489-search.png)
![Detail CVE-2020-35489 di NVD](./assets/07-cve-2020-35489-detail.png)

**Jawaban:** `CVE-2020-35489`

---

### 4. What plugin was exploited to get access?

Attacker emang nyoba exploit Contact Form 7 dulu — upload `fr34k.png` & `test.png` ke `/wp-content/plugins/contact-form-7/uploads/` — tapi hasilnya **404** semua, exploitation attempt-nya gagal (kemungkinan path upload-nya salah tebak, atau fitur upload CF7 di konfigurasi ini nggak ke-trigger).

```
103.69.55.212 - - [14/Jan/2021:06:21:08 +0000] "GET /wp-content/plugins/contact-form-7/uploads/fr34k.png HTTP/1.1" 404 29045
103.69.55.212 - - [14/Jan/2021:06:21:08 +0000] "GET /wp-content/plugins/contact-form-7/uploads/test.png HTTP/1.1" 404 29045
```

Attacker pivot ke plugin lain yang juga diinstall admin di tanggal yang sama: **Simple File List**. IP `119.241.22.121` (user-agent `python-requests`, scripted) berhasil naruh `fr34k.png` di direktori `uploads/simple-file-list/` dengan response **200**:
```
119.241.22.121 - - [14/Jan/2021:06:26:53 +0000] "GET /wp-content/uploads/simple-file-list/fr34k.png HTTP/1.1" 200 84690 "-" "python-requests/2.24.0"
```

Beberapa detik kemudian, IP lain (`103.69.55.212`) langsung bisa akses `fr34k.php` di folder yang sama — berarti file-nya berhasil **di-rename dari `.png` ke `.php`** lewat fitur rename yang dipunya plugin ini.

![Interaksi web shell fr34k.php](./assets/05-webshell-fr34k-php-access.png)

Versi plugin yang kebaca dari asset (`?ver=5`) dicocokin ke riset: **Simple File List ≤ 4.2.2** punya celah **CVE-2020-36847** — *"...vulnerable to Remote Code Execution in versions up to, and including, 4.2.2 via the rename function which can be used to rename uploaded PHP code with a png extension to use a php extension."* Ini persis pola yang kejadian di log: upload disamarin pakai extension `.png`, lalu di-rename jadi `.php` buat dapetin code execution.

![Riset plugin Simple File List](./assets/06-simple-file-list-plugin-search.png)
![Detail CVE-2020-36847 di NVD](./assets/08-cve-2020-36847-detail.png)

**Jawaban:** `Simple-File-List 4.2.2`

---

### 5. What is the name of the PHP web shell file?

Masih dari evidence di soal 4 — file yang awalnya diupload sebagai `fr34k.png`, setelah di-rename jadi `.php`, langsung dipakai attacker buat eksekusi command berulang kali (kombinasi GET & POST request ke file yang sama selama beberapa menit).

**Jawaban:** `fr34k.php`

---

### 6. What was the HTTP response code provided when the web shell was accessed for the final time?

Akses terakhir ke `fr34k.php` dari IP `103.69.55.212` dapat response **404** — artinya file web shell-nya udah nggak bisa diakses lagi pas request ini masuk. Catatan: `access.log` cuma nyatet request/response HTTP, nggak ada entry soal aksi delete/rename di filesystem, jadi penyebab pasti kenapa file-nya hilang (dihapus admin, auto-cleanup security plugin, atau attacker sendiri yang self-delete) belum bisa dipastikan cuma dari log ini.

**Proof:**
```
103.69.55.212 - - [14/Jan/2021:06:30:05 +0000] "GET /wp-content/uploads/simple-file-list/fr34k.php HTTP/1.1" 404 488 "-" "Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 6.1; Trident/4.0; SLCC2; .NET CLR 2.0.50727; .NET CLR 3.5.30729; .NET CLR 3.0.30729; Media Center PC 6.0; Tablet PC 2.0)"
```

**Jawaban:** `404`

---

## 🚨 Key Findings / IOCs

| Tipe | Value | Keterangan |
|------|-------|------------|
| URI | `/wp-login.php?itsec-hb-token=adminlogin` | Custom login path (iThemes Security Hide Backend), jadi target brute force |
| IP Address | `119.241.22.121` | Scan path admin login + WPScan + upload payload `fr34k.png` via Simple File List (python-requests) |
| IP Address | `103.69.55.212` | Akses & interaksi web shell `fr34k.php` berulang kali |
| IP Address | `168.22.54.119` | sqlmap + SQLi/XSS payload injection ke param `wp-login.php` + brute force (45 attempt) |
| IP Address | `110.29.54.120` | Brute force `wp-login.php` paling agresif (32 attempt) |
| IP Address | `197.13.28.35` | Brute force `wp-login.php` (13 attempt) |
| IP Address | `156.32.113.25`, `103.212.94.19` | Probe plugin page (Contact Form 7 / Loginizer), tanpa login attempt — recon only |
| File | `fr34k.png` → `fr34k.php` | Web shell, diupload sebagai image lalu di-rename via bug Simple File List |
| Plugin (probed, gagal) | Contact Form 7 5.3.1 | CVE-2020-35489 — upload attempt 404, exploitation gagal |
| Plugin (berhasil dieksploitasi) | Simple File List ≤ 4.2.2 | CVE-2020-36847 — rename function abuse jadi entry point |

---

## 🗺️ MITRE ATT&CK Mapping

| Tactic | Technique | ID | Keterangan |
|--------|-----------|----|------------|
| Reconnaissance | Active Scanning | T1595 | Scanning common admin login path, plugin directory, dan uploads directory pakai WPScan/sqlmap sebelum exploitation |
| Credential Access | Brute Force | T1110 | Percobaan login berulang ke custom URI dari 4 IP berbeda (32, 45, 65, 13 attempt) — stay di parent technique karena payload POST body nggak kebaca di access log, jadi pola spesifiknya (password guessing/spraying) belum bisa dipastikan |
| Persistence | Server Software Component: Web Shell | T1505.003 | Upload `fr34k.png` lewat celah Simple File List, lalu di-rename jadi `fr34k.php` buat dapetin persistent code execution |

---

## 📋 Summary — Attacker Behavior & Todo

### Attacker Behavior

**12 Jan 2021** — Admin sah (`172.21.0.1`) login normal ke `/wp-login.php?itsec-hb-token=adminlogin`, install & aktivasi beberapa plugin (Akismet, Loginizer, Simple File List, Contact Form 7, WordPress SEO, Better WP Security/iThemes), sempat gagal aktivasi `best-woocommerce-feed` (500 error), hapus satu post, aktivasi theme Kadence, lalu logout.

**14 Jan 2021 (2 hari kemudian)** — Dalam window ~50 menit (05:42–06:30), 7 IP berbeda muncul dengan pola recon → brute force → exploitation:
- `119.241.22.121` scan puluhan common admin-login path (semua 404), jalanin **WPScan**, brute force custom login URI (~65 attempt, di-block 403 setelah beberapa kali), lalu berhasil upload `fr34k.png` lewat plugin **Simple File List** pakai script (`python-requests`).
- `168.22.54.119` jalanin **sqlmap**, nyoba SQLi/XSS payload di parameter `wp-login.php`, dan ikut brute force (45 attempt).
- `110.29.54.120` brute force paling intensif ke login URI yang sama (32 attempt, awalnya dapat beberapa response 200 sebelum akhirnya di-rate-limit jadi 403).
- `197.13.28.35` brute force juga (13 attempt).
- `156.32.113.25` & `103.212.94.19` cuma probe halaman plugin (Contact Form 7, Loginizer) tanpa percobaan login — kemungkinan recon pasif.
- Attacker sempat nyoba exploit **Contact Form 7** (CVE-2020-35489) duluan — upload ke direktori uploads plugin tersebut, tapi semua attempt dapat **404** (gagal).
- Exploitation berhasil lewat **Simple File List** (CVE-2020-36847): file `fr34k.png` diupload, lalu di-rename server-side jadi `fr34k.php` memanfaatkan bug rename function plugin ini. Web shell diakses berkali-kali (GET/POST campur) dari IP berbeda (`103.69.55.212`) selama ±3 menit, sampai akhirnya akses terakhir dapat **404** — `access.log` cuma nyatet request/response-nya, nggak ada event delete/rename tercatat, jadi penyebab file-nya hilang belum bisa dipastikan dari log ini aja.

Seluruh aktivitas 7 IP ini muncul di window waktu yang sama (05:42–06:30, kurang dari 1 jam), dan polanya konsisten: begitu satu IP kena **403** (abis brute force/scan kedeteksi WAF atau rate-limit), IP lain langsung lanjutin pola serangan yang sama (scan → brute force → exploitation attempt) dalam hitungan menit. Pola switch-IP-persis-setelah-403 ini kuat nunjukin ini **satu actor** yang gonta-ganti IP (kemungkinan proxy/VPN rotation) tiap kali kena block, bukan beberapa actor independen yang kebetulan nyerang bareng di waktu yang sama.

### Todo / Follow-up

- [x] Temukan URI admin login panel yang berhasil diakses attacker (termasuk token)
- [x] Identifikasi dua tools yang dipakai attacker
- [x] Riset CVE yang relevan dengan vulnerability di plugin Contact Form 7
- [x] Konfirmasi plugin mana yang jadi entry point exploitation
- [x] Temukan nama file PHP web shell yang ditinggalkan
- [x] Cek HTTP response code terakhir saat web shell diakses

### Keterbatasan Data

Dua hal ini sengaja nggak dimasukin sebagai Todo di atas, karena `access.log` doang nggak cukup buat jawabnya — butuh artifact lain (PCAP, WAF log, atau filesystem audit log) yang nggak tersedia di scope lab ini:

- Isi command yang dieksekusi lewat web shell `fr34k.php` — `access.log` cuma nyatet request/response HTTP, nggak nangkep POST body.
- Siapa/apa yang ngehapus `fr34k.php` sebelum akses terakhir attacker — nggak ada event delete/rename di `access.log`, cuma kebaca dari munculnya 404.

---

## 📚 References

- [CVE-2020-35489 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-35489)
- [CVE-2020-36847 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-36847)

---

*Writeup ini dibuat sebagai bagian dari perjalanan belajar Blue Team / SOC Analyst.*
