# MeowTrack — Estimasi OPEX, CAPEX, dan Simulasi P&L

## Gambaran produk
MeowTrack adalah tools/plugin Chrome untuk membantu analisis performa akun atau konten TikTok. Data ditarik melalui workflow scraping yang dibangun dengan Python dan library dari Digitlab, lalu disimpan ke database dan ditampilkan kembali pada tampilan TikTok web.

## Estimasi CAPEX (sekali keluar)

### Skenario lean
- Development awal: Rp0 (jika dikerjakan sendiri)
- Domain / branding / basic setup: Rp100.000–Rp300.000
- UI polishing / asset / logo (opsional): Rp0–Rp1.000.000
- Legal / basic docs (opsional): Rp0–Rp1.000.000+

### Ringkasan CAPEX
- Lean: sekitar **Rp100.000–Rp500.000**
- Jika ditambah polish dan kebutuhan non-teknis: **Rp1.000.000–Rp2.500.000+**

## Estimasi OPEX bulanan

### 1) Server / VPS
- Kecil: Rp150.000–Rp400.000
- Mulai ramai (scraping + DB): Rp400.000–Rp1.200.000

### 2) Database
- Awal bisa gabung di server yang sama: Rp0 tambahan
- Managed DB terpisah: Rp0–Rp500.000

### 3) Proxy / IP rotation / anti-bot
> Ini berpotensi jadi komponen biaya terbesar.
- Usage kecil: Rp200.000–Rp1.000.000
- Usage tinggi: Rp1.000.000–Rp3.000.000+

### 4) Storage / backup / logs
- Rp50.000–Rp200.000

### 5) Monitoring / misc
- Rp0–Rp200.000

### 6) Maintenance time
- Biaya tersembunyi untuk bug fixing, adaptasi jika TikTok berubah, dan support user
- Nilainya tergantung intensitas perubahan platform dan jumlah user

## Ringkasan OPEX
- Lean banget: **Rp400.000–Rp1.200.000 / bulan**
- Realistis awal: **Rp1.000.000–Rp3.000.000 / bulan**
- Saat scale: **Rp3.000.000+ / bulan**

## Asumsi pricing
- Harga langganan: **Rp3.000.000 / brand / bulan**

## Simulasi P&L sederhana

### Skenario 1 — 3 brand
- Revenue: 3 × Rp3.000.000 = **Rp9.000.000**
- OPEX asumsi: **Rp1.500.000 / bulan**
- Laba kotor: **Rp7.500.000 / bulan**

### Skenario 2 — 5 brand
- Revenue: 5 × Rp3.000.000 = **Rp15.000.000**
- OPEX asumsi: **Rp2.000.000–Rp3.000.000 / bulan**
- Laba kotor: **Rp12.000.000–Rp13.000.000 / bulan**

### Skenario 3 — 10 brand
- Revenue: 10 × Rp3.000.000 = **Rp30.000.000**
- OPEX asumsi: **Rp4.000.000–Rp6.000.000 / bulan**
- Laba kotor: **Rp24.000.000–Rp26.000.000 / bulan**

## Skenario konservatif
Jika memakai asumsi OPEX yang lebih hati-hati:
- 3 brand → OPEX Rp2.000.000 → profit **Rp7.000.000**
- 5 brand → OPEX Rp3.000.000 → profit **Rp12.000.000**
- 10 brand → OPEX Rp6.000.000 → profit **Rp24.000.000**

## Insight utama
- Di **3 brand** saja model ini sudah terlihat sehat secara angka
- Di **5 brand** mulai terasa menarik sebagai bisnis kecil
- Di **10 brand** sudah cukup serius, selama churn rendah dan maintenance masih terkendali

## Catatan penting
Perhitungan ini belum memasukkan:
- biaya akuisisi customer
- biaya support intensif
- biaya waktu founder
- risiko teknis akibat perubahan struktur TikTok
- risiko legal/policy terkait scraping

Jadi, angka profit di atas sebaiknya dianggap sebagai **simulasi awal**, bukan proyeksi final.

## Kesimpulan singkat
Secara unit economics awal, MeowTrack tampak menarik jika:
- pricing bisa bertahan di Rp3 juta per brand per bulan
- kebutuhan user rutin dan jelas
- churn rendah
- biaya proxy, maintenance, dan support tetap terkontrol
