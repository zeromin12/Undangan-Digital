# Studio Undangan Digital — Enan Digital

Website undangan pernikahan digital interaktif lengkap dengan **Live Template Customizer**, **5 preset tema mewah**, **generator link tamu & pesan WhatsApp**, **amplop digital**, **musik ambient**, serta **dashboard RSVP & buku ucapan**. Siap langsung di-import ke GitHub dan di-deploy gratis lewat **GitHub Pages** atau **Vercel**.

## Fitur Utama
- **5 Preset Tema & Kustom Warna**: Botanical Sage, Midnight Royal, Warm Terracotta, Blush Romantic, dan Minimalist Noir — lengkap dengan color picker (warna utama, aksen, latar) & pilihan pasangan font.
- **Sampul Interaktif Personalisasi (`?to=Nama+Tamu`)**: Menampilkan nama tamu otomatis dari parameter URL.
- **Kustomisasi Konten & Foto Live**: Ubah nama mempelai, orang tua, kutipan, tanggal countdown, lokasi Google Maps, rekening amplop digital, hingga upload foto prewedding lokal langsung dari browser.
- **Toggle Bagian**: Tampilkan atau sembunyikan Kisah Cinta, Galeri, Amplop Digital, dan RSVP sesuai kebutuhan.
- **Generator Link & Pesan WhatsApp**: Tempel banyak nama tamu sekaligus untuk membuat link `?to=` dan pesan siap kirim.
- **Musik Ambient Built-in**: Melodi piano lembut berbasis Web Audio API (tanpa perlu file MP3 eksternal).
- **Dashboard RSVP & Buku Ucapan**: Statistik kehadiran real-time, grafik Chart.js, pencarian/filter ucapan, penyimpanan `localStorage`, dan **Export CSV**.
- **Backup & Restore JSON**: Export dan import konfigurasi template ke file `undangan-config.json`.

## Struktur Folder
```
undangan-digital-github/
├── index.html          # Aplikasi utama (HTML + Tailwind + JS)
├── assets/
│   ├── hero.jpg        # Foto sampul & hero
│   ├── rings.jpg       # Foto galeri 1 (cincin)
│   └── reception.jpg   # Foto galeri 2 (resepsi)
├── README.md
├── LICENSE
└── .gitignore
```

## Cara Import ke GitHub & Deploy

### 1. Upload ke Repository GitHub
1. Buat repository baru di GitHub (contoh: `undangan-digital`).
2. Upload seluruh isi folder ini (`index.html`, folder `assets/`, `README.md`, `LICENSE`, `.gitignore`), atau push menggunakan Git:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Studio Undangan Digital"
   git branch -M main
   git remote add origin https://github.com/USERNAME/undangan-digital.git
   git push -u origin main
   ```

### 2. Deploy Gratis di GitHub Pages
1. Buka repository di GitHub → **Settings** → **Pages**.
2. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu ±1 menit, website siap diakses di `https://USERNAME.github.io/undangan-digital/`.

### 3. Deploy di Vercel (Alternatif)
1. Login ke [Vercel](https://vercel.com), klik **Add New → Project**.
2. Import repository `undangan-digital`.
3. Tidak perlu build command — langsung klik **Deploy**.

## Cara Mengganti Foto Default
Cukup ganti file gambar di dalam folder `assets/` dengan nama yang sama (`hero.jpg`, `rings.jpg`, `reception.jpg`), atau upload langsung dari tab **Kustomisasi → Hadiah & Foto** di dalam aplikasi.

## Catatan Penyimpanan Data
Data kustomisasi dan RSVP disimpan di `localStorage` browser masing-masing perangkat (static frontend). Untuk penggunaan produksi multi-perangkat, Anda dapat menghubungkan form RSVP ke backend seperti **Firebase Realtime Database**, **Supabase**, atau **Google Apps Script + Google Sheets**.

## Lisensi
MIT License — bebas digunakan, dimodifikasi, dan dikembangkan kembali.
