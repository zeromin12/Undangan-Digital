# Studio Undangan Digital — Enan Digital

Website undangan pernikahan digital interaktif dengan **pemisahan bersih** antara:
- **`index.html`** → Halaman hasil undangan **khusus tamu** (tanpa navbar admin, ringan, full-screen, responsif mobile).
- **`admin.html`** → **Panel Admin & Editor** terpisah untuk kustomisasi tema, background adat/modern, musik pernikahan, data mempelai/acara, generator link WhatsApp, dan dashboard RSVP.

Siap langsung di-import ke GitHub dan di-deploy gratis lewat **GitHub Pages** atau **Vercel**.

## Struktur Folder
```
undangan-digital-github/
├── index.html          # Halaman publik undangan (link untuk tamu: ?to=Nama+Tamu)
├── admin.html          # Panel Admin & Editor terpisah
├── assets/
│   ├── hero.jpg        # Foto sampul & hero
│   ├── rings.jpg       # Foto galeri 1 (cincin)
│   ├── reception.jpg   # Foto galeri 2 (resepsi)
│   ├── bg-jawa.jpg     # Motif Adat Jawa (Batik Kawung Emas)
│   ├── bg-songket.jpg  # Motif Adat Songket Nusantara
│   └── bg-marble.jpg   # Motif Modern Marble & Gold
├── README.md
├── LICENSE
└── .gitignore
```

## Cara Penggunaan
1. **Atur Undangan di `admin.html`**
   - Buka `https://domain-anda/admin.html`
   - Pilih **7 Preset Tema** (termasuk **Keraton Sogan** & **Songket Marun**), **Background Adat/Modern**, **Musik Pernikahan** (5 preset built-in atau upload MP3 lokal), serta edit data mempelai, acara, hadiah, dan foto.
   - Gunakan tab **Share Link** untuk membuat pesan WhatsApp massal yang otomatis mengarah ke `index.html?to=Nama+Tamu`.
   - Pantau kehadiran & export CSV di tab **RSVP & Tamu**.
2. **Bagikan `index.html` ke Tamu**
   - Contoh: `https://USERNAME.github.io/undangan-digital/?to=Budi+Santoso`
   - Tamu hanya melihat undangan yang bersih tanpa panel admin.

## Cara Import ke GitHub & Deploy Gratis
1. Buat repository baru di GitHub (contoh: `undangan-digital`).
2. Upload seluruh file dan folder di dalam `undangan-digital-github/`.
3. Masuk ke **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `root`) → Save**.
4. Akses undangan tamu di `https://USERNAME.github.io/undangan-digital/` dan panel admin di `https://USERNAME.github.io/undangan-digital/admin.html`.

## Catatan Penyimpanan Data
Kustomisasi dan data RSVP tersinkronisasi otomatis antar `admin.html` dan `index.html` di browser yang sama melalui `localStorage` (bisa langsung di-backup lewat **Export JSON**). Untuk produksi multi-perangkat, Anda dapat menghubungkan penyimpanan ke **Firebase Realtime Database**, **Supabase**, atau **Google Apps Script + Google Sheets**.

## Lisensi
MIT License — bebas digunakan dan dikembangkan kembali.
