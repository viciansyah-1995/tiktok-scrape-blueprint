# TikTok Scrape Blueprint

Blueprint sederhana untuk menjelaskan konsep teknis dan bisnis awal dari **MeowTrack**.

## Isi repo
- `notes-meowtrack-pnl.md` → estimasi OPEX, CAPEX, dan simulasi P&L
- `technical-scheme-meowtrack.md` → penjelasan skema teknis dengan bahasa sederhana
- `flowchart-meowtrack.mmd` → flowchart teknis MeowTrack dalam format Mermaid

## Flowchart teknis

```mermaid
flowchart TD
    A[User buka TikTok Web] --> B[Plugin Chrome MeowTrack aktif]
    B --> C[Ambil konteks halaman dan data penting]
    C --> D[Kirim data ke Backend]
    D --> E[Backend proses request]
    E --> F[Simpan ke Database]
    F --> G[Olah data jadi insight]
    G --> H[Kirim hasil ke Plugin]
    H --> I[Tampilkan insight di TikTok Web]

    F --> J[Histori performa creator]
    F --> K[Compare beberapa creator]
    F --> L[Watchlist dan alert]
```

## Ringkasan singkat
MeowTrack adalah plugin Chrome yang membantu mengambil data dari TikTok web, mengirimkannya ke backend, menyimpan ke database, lalu menampilkan insight kembali langsung di halaman TikTok.

Tujuannya adalah membuat workflow analisis creator jadi lebih cepat, lebih rapi, dan lebih mudah dipahami.
