# SiMahasiswa - Aplikasi Informasi Akademik Mahasiswa

> **Tugas UAS Pemrograman Berbasis Platform Mobile (PBPM)**
> Dibuat menggunakan **React Native + Expo (Expo Router)**

---

# 👨‍🎓 Informasi Mahasiswa

| Keterangan    | Data                                 |
| ------------- | ------------------------------------ |
| Nama          | Anastasia Suru                       |
| NPM           | 240403010017                         |
| Program Studi | Teknik Informatika                   |
| Fakultas      | Fakultas Sains dan Teknologi         |
| Universitas   | Universitas PGRI Kanjuruhan Malang   |
| Mata Kuliah   | Pemrograman Berbasis Platform Mobile |

---

# 📱 Halaman Aplikasi

Aplikasi terdiri dari **7 halaman**, yaitu:

| No | Halaman           | Deskripsi                                           |
| -- | ----------------- | --------------------------------------------------- |
| 1  | Splash Screen     | Halaman pembuka aplikasi dengan logo dan animasi    |
| 2  | Login             | Halaman autentikasi menggunakan NPM dan Password    |
| 3  | Home              | Dashboard utama berisi menu, jadwal, dan pengumuman |
| 4  | Jadwal Kuliah     | Menampilkan jadwal kuliah mahasiswa                 |
| 5  | Nilai Akademik    | Menampilkan daftar nilai dan IPK                    |
| 6  | Profil            | Menampilkan data mahasiswa dan pengaturan aplikasi  |
| 7  | Detail Pengumuman | Menampilkan detail informasi pengumuman             |

---

# 🚀 Cara Menjalankan Aplikasi

## 1. Clone Repository

```bash
git clone https://github.com/ansysuru/pbpm-app.git
cd pbpm-simahasiswa
```

## 2. Install Dependency

```bash
npm install
```

## 3. Jalankan Aplikasi

```bash
npx expo start
```

Kemudian:

* Tekan **a** untuk Android Emulator.
* Scan QR Code menggunakan aplikasi **Expo Go** pada Android.

---

# 🔑 Login Demo

Gunakan akun berikut:

**NPM**

```
240403010017
```

**Password**

```
220105
```

---

# 🏗️ Build APK dengan EAS

Login ke Expo:

```bash
eas login
```

Build APK:

```bash
eas build --platform android --profile preview
```

atau

```bash
eas build --platform android --profile production
```

---

# 📂 Struktur Project

```
pbpm-simahasiswa
│
├── app
│   ├── index.tsx
│   ├── login.tsx
│   ├── _layout.tsx
│   ├── detail
│   │   └── [id].tsx
│   └── (tabs)
│       ├── home.tsx
│       ├── jadwal.tsx
│       ├── nilai.tsx
│       ├── profil.tsx
│       └── _layout.tsx
│
├── assets
├── constants
│   ├── Colors.ts
│   └── Data.ts
├── app.json
├── eas.json
├── package.json
└── README.md
```

---

# 🛠️ Teknologi yang Digunakan

* React Native
* Expo
* Expo Router
* TypeScript
* EAS Build

---

# ✨ Fitur Aplikasi

* Splash Screen
* Login Mahasiswa
* Dashboard Informasi Akademik
* Jadwal Kuliah
* Nilai Akademik
* Profil Mahasiswa
* Detail Pengumuman
* Logout

---

# 🔗 Link

**GitHub**

```
https://github.com/ansysuru/pbpm-app
```

**APK Appetize**

```
https://appetize.io/app/b_y3vipooi2yimfcdyfiuwpnllpa```

**Video Demo**

```
https://youtu.be/7L5n9SPv6rM?si=4dxGIN5XhOJTDhPs
```

---

# 👩‍💻 Dibuat Oleh

**Anastasia Suru**

NPM **240403010017**

Program Studi **Teknik Informatika**

Universitas **PGRI Kanjuruhan Malang**

Tahun **2026**
