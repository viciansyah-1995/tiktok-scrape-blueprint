# MeowTrack — Skema Teknis Sederhana

Dokumen ini dibuat dengan bahasa yang lebih mudah dipahami, supaya orang non-teknis juga bisa mengerti cara kerja dasar MeowTrack.

## MeowTrack itu apa?
MeowTrack adalah tools berbentuk plugin Chrome yang membantu mengambil data performa dari TikTok web, lalu menampilkan data itu kembali dalam bentuk yang lebih rapi dan lebih berguna.

Contoh data yang bisa dilihat:
- views
- likes
- comments
- engagement rate
- perbandingan antar creator
- sinyal performa konten atau akun

## Cara kerja singkat
Secara sederhana, alurnya seperti ini:

1. User membuka TikTok web
2. Plugin MeowTrack aktif di halaman itu
3. Plugin membantu mengambil data yang dibutuhkan
4. Data dikirim ke server
5. Server menyimpan data ke database
6. Data diolah agar lebih mudah dibaca
7. Hasilnya ditampilkan lagi ke user di tampilan TikTok web

Jadi, user tidak perlu pindah-pindah tools. Mereka tetap melihat TikTok web, tapi dengan tambahan insight dari MeowTrack.

## Analogi gampang
Bayangkan TikTok web itu seperti toko biasa.
MeowTrack itu seperti kacamata khusus yang membuat angka-angka penting jadi lebih jelas.

Tanpa MeowTrack:
- user lihat konten satu per satu
- hitung manual
- bandingkan creator secara manual
- butuh waktu lebih lama

Dengan MeowTrack:
- data penting muncul lebih cepat
- perbandingan creator lebih mudah
- keputusan bisa diambil lebih cepat

## Komponen utama

### 1) Plugin Chrome
Bagian ini berjalan di browser user.

Tugas utamanya:
- membaca konteks halaman TikTok web
- mengambil data yang diperlukan
- mengirim data ke backend
- menampilkan hasil analisis kembali di tampilan web

### 2) Logic scraper / collector
Bagian ini adalah logika pengambilan data.

Di MeowTrack, ini dibangun dengan Python dan library dari Digitlab.

Tugasnya:
- mengambil data dari sumber yang dibutuhkan
- merapikan data mentah
- memastikan data bisa dipakai untuk analisis

### 3) Backend / server
Bagian ini menerima data dari plugin atau proses pengambilan data.

Tugasnya:
- menerima request
- memproses data
- mengatur alur simpan dan ambil data
- menghubungkan plugin dengan database

### 4) Database
Database adalah tempat penyimpanan data.

Contoh data yang disimpan:
- informasi akun creator
- statistik performa
- histori data
- hasil perhitungan tertentu

Dengan database, data tidak hilang dan bisa dipakai lagi untuk:
- compare creator
- monitoring
- alert
- reporting

### 5) UI layer / tampilan insight
Ini adalah bagian yang dilihat user.

Tugasnya:
- menampilkan data dengan cara yang lebih mudah dibaca
- memberi insight tambahan di atas tampilan TikTok web
- membantu user mengambil keputusan lebih cepat

## Alur data end-to-end
Berikut gambaran paling sederhana:

**TikTok Web → Plugin Chrome → Backend → Database → Hasil analisis → Tampil lagi di browser**

Kalau ditulis lebih detail:
1. User membuka halaman TikTok tertentu
2. Plugin mendeteksi halaman dan konteks data
3. Data penting diambil
4. Data dikirim ke backend
5. Backend menyimpan dan mengolah data
6. Hasil olahan dikirim kembali
7. Plugin menampilkan insight di halaman yang sedang dibuka

## Kenapa model ini menarik?
Karena user tidak perlu belajar dashboard rumit dari nol.

Keunggulannya:
- tetap di TikTok web
- insight datang langsung di tempat kerja mereka
- workflow terasa natural
- lebih cepat dipakai tim KOL, brand, atau agency

## Contoh manfaat bisnis
Untuk user non-teknis, yang penting bukan “bagaimana coding-nya”, tapi “apa manfaatnya”.

Contoh manfaat:
- lebih cepat pilih creator
- lebih mudah bandingkan beberapa akun
- mengurangi kerja manual
- membantu tim membuat shortlist
- membantu monitoring performa creator dari waktu ke waktu

## Fitur yang bisa dikembangkan lebih lanjut
Beberapa pengembangan yang masuk akal:
- compare beberapa creator sekaligus
- alert jika performa creator naik atau turun
- watchlist creator
- histori performa
- export report
- ranking creator berdasarkan metrik tertentu

## Risiko teknis yang perlu dipahami
Meski konsepnya menarik, ada beberapa risiko:

### 1) Perubahan dari TikTok
Kalau struktur halaman berubah, sistem pengambilan data mungkin perlu disesuaikan.

### 2) Limitasi scraping
Pengambilan data tidak selalu stabil selamanya. Bisa ada rate limit, perubahan mekanisme, atau kebutuhan proxy.

### 3) Maintenance
Produk seperti ini biasanya butuh perawatan rutin agar tetap berjalan lancar.

## Kesimpulan sederhana
MeowTrack bekerja sebagai lapisan tambahan di atas TikTok web.

Ia membantu user:
- mengambil data
- menyimpan data
- mengolah data
- menampilkan insight langsung di workflow yang sudah familiar

Dengan pendekatan ini, MeowTrack punya nilai yang mudah dijelaskan ke orang awam:
**bukan sekadar mengambil data, tapi membantu orang mengambil keputusan lebih cepat dan lebih rapi.**
