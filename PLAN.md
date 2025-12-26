# Rencana Pengembangan MVP Landing Page "videobelajar"

## Ringkasan Proyek
Membuat MVP landing page untuk aplikasi "videobelajar" yang terdiri dari 3 halaman utama: Login, Register, dan Beranda. Website ini harus responsif (Desktop & Mobile) dan dibangun menggunakan **HTML, CSS, dan JS Vanilla**.

## Struktur Halaman

### 1. Halaman Login (`login.html`)
*   **Elemen:**
    *   Logo **videobelajar**.
    *   Form input: Email dan Password.
    *   Link: "Lupa Password".
    *   Tombol: Masuk, Daftar, Masuk dengan Google.

### 2. Halaman Register (`register.html`)
*   **Elemen:**
    *   Logo **videobelajar**.
    *   Form input: Nama, Email, Nomor HP, Kata Sandi, Konfirmasi Kata Sandi.
    *   Link: "Lupa Password".
    *   Tombol: Masuk, Daftar, SSO Google.

### 3. Halaman Beranda (`index.html`)
*   **Header:**
    *   Logo **videobelajar**.
    *   Avatar profil user.
*   **Main Content (3 Section):**
    *   **Hero Section:** Banner penjelasan kumpulan video belajar.
    *   **Course Section:**
        *   Menu Kategori: Semua Kelas, Pemasaran, Desain, Pengembangan Diri, Bisnis.
        *   Grid/List Card Course (Video pembelajaran unggulan).
    *   **Newsletter Section:** Form submit email untuk berlangganan newsletter.
*   **Footer:**
    *   Informasi perusahaan.
    *   Tautan kategori video.
    *   Copyright.
    *   Tautan sosial media.

## Struktur Folder & File
```
/
├── index.html          # Halaman Beranda
├── login.html          # Halaman Login
├── register.html       # Halaman Register
├── css/
│   ├── style.css       # Style utama (Layout, Typography, Colors)
│   └── responsive.css  # Media Queries untuk Mobile/Desktop
├── js/
│   └── script.js       # Logika interaksi (jika diperlukan)
└── assets/
    └── images/         # Logo, Banner, Avatar, Icons (Placeholder)
```

## Tahapan Pengerjaan
1.  **Persiapan:** Membuat struktur folder dan file dasar.
2.  **Login Page:** Membuat struktur HTML dan styling dasar.
3.  **Register Page:** Membuat struktur HTML dan styling dasar.
4.  **Beranda:** Membuat struktur HTML (Header, Hero, Course List, Newsletter, Footer).
5.  **Styling & Responsivitas:** Memastikan tampilan rapi di Desktop dan Mobile.
6.  **Finishing:** Pengecekan ulang sesuai instruksi.
