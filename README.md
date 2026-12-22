# Kedai Batatua 1928 — Website Profil & Dashboard Admin

Website statis untuk **Kedai Batatua 1928** yang berisi halaman profil kedai untuk pelanggan (beranda, menu, reservasi) sekaligus dashboard admin untuk mengelola konten (statistik, menu, galeri, dan profil).

Dibuat menggunakan HTML, Tailwind CSS (via CDN), Font Awesome, Chart.js, dan JavaScript vanilla — tanpa framework maupun backend, sehingga bisa langsung dibuka di browser.

## ✨ Fitur

### Halaman Pelanggan
- **Login (`index.html`)** — halaman login awal sebelum masuk ke beranda.
- **Beranda (`Homepage.html`)** — hero, tentang kedai, produk unggulan, galeri, dan informasi lokasi.
- **Menu (`menu.html`)** — daftar menu dengan pencarian dan filter kategori.
- **Menu + Cart (`add-cart-coba-coba.html`)** — versi eksperimen halaman menu dengan fitur keranjang.
- **Reservasi (`contact.html`)** — form reservasi (nama, WhatsApp, tanggal, waktu, jumlah tamu) dengan tampilan konfirmasi.

### Halaman Admin
- **Login Admin (`Login-for-admin.html`)** — halaman login (mode demo).
- **Dashboard (`dashboard-utama.html`)** — ringkasan statistik kedai dengan grafik.
- **Kelola Menu (`dashboard-menu.html`)** — tambah, edit, cari, dan hapus menu.
- **Kelola Galeri (`dashboard-galeri.html`)** — tambah, edit, hapus foto galeri, dan lightbox.
- **Kelola Profil (`dashboard-admin.html`)** — ubah profil/admin kedai.

> **Catatan:** Login admin masih berupa simulasi — username minimal 3 karakter dan password minimal 6 karakter akan diterima. Data menu dan galeri disimpan di memori halaman (belum terhubung database), jadi perubahan akan hilang saat halaman di-refresh.

## 🗂️ Struktur Folder

```
PJBL-Batatua-1928/
├── index.html               # Halaman login
├── Homepage.html            # Halaman utama pelanggan
├── add-cart-coba-coba.html  # Eksperimen menu + cart
├── menu.html                # Daftar menu pelanggan
├── contact.html             # Halaman reservasi
├── Login-for-admin.html     # Login admin (demo)
├── dashboard-utama.html     # Dashboard statistik admin
├── dashboard-menu.html      # Kelola menu
├── dashboard-galeri.html    # Kelola galeri
├── dashboard-admin.html     # Kelola profil admin
└── Assets/                  # Gambar, logo, dan aset visual
```

## 🧰 Teknologi

- HTML5 & CSS3
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Font Awesome](https://fontawesome.com/) (CDN)
- [Chart.js](https://www.chartjs.org/) (CDN)
- JavaScript (vanilla)

> Karena Tailwind, Font Awesome, dan Chart.js dimuat lewat CDN, dibutuhkan koneksi internet saat membuka halaman.

## 🚀 Cara Clone

```bash
git clone https://github.com/rawidya/PJBL-Batatua-1928.git
cd PJBL-Batatua-1928
```

## ▶️ Cara Menjalankan

Tidak diperlukan instalasi atau build. Pilih salah satu cara berikut:

**1. Langsung buka di browser**

Buka file `Homepage.html` (klik dua kali, atau `start Homepage.html` di Windows).

**2. Jalankan server lokal (disarankan)**

```bash
# Python 3
python -m http.server 8000

# atau jika memakai Node.js
npx serve .
```

Lalu buka `http://localhost:8000/Homepage.html` di browser.

## 📄 Lisensi

Proyek ini dibuat untuk keperluan tugas PJBL. Silakan hubungi pemilik repo untuk informasi penggunaan lebih lanjut.
