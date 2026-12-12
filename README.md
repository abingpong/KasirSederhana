# KasirSederhana

[English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

### Overview

**KasirSederhana** is a lightweight cross-platform Point of Sale (POS) application for **Warkop Suyitno**, built with **Expo**, **React Native**, and **Cloud Firestore**. It runs on **Android**, **iOS**, and **Web** with real-time product catalog synchronization.

**Live Web App:** https://warkopsuyitno.vercel.app/

### Key Features

- **Cashier Mode:**
  - Categorized product catalog rendered via `SectionList` with auto-colored item avatars.
  - Real-time search by item name or category, plus sorting (**A–Z**, **Lowest Price**, or **Newest**).
  - Interactive order cart: tap to add items, adjust quantities (`+` / `-`), clear cart, and view itemized totals inside the checkout modal.
- **Admin Mode:**
  - Switch views using the **Admin Mode** button in the header.
  - Full catalog CRUD: add new items, edit existing items, or delete items with a confirmation dialog.
  - Real-time sync across all connected devices via Firestore `onSnapshot`.

### Tech Stack & Firestore Schema

- **Framework:** Expo (`~54.0.33`), React Native (`0.81.5`), React (`19.1.0`), React Native Web
- **Database:** Firebase SDK (`^12.8.0`) — Cloud Firestore
- **UI & Typography:** `@expo-google-fonts/inter`, `LayoutAnimation`

```text
├── App.js          # Cashier Mode, Admin Mode, cart state & Firestore sync logic
├── index.js        # Expo root entry point
├── app.json        # Expo configuration (app name, icons, Android package, EAS projectId)
├── eas.json        # EAS Build profiles (development, preview, production)
├── package.json    # Dependencies and Expo scripts
└── assets/         # App icons and splash screen
```

Firestore collection **`barang`** document fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | Item or menu name |
| `price` | `number` | Unit price in IDR |
| `category` | `string` | Category used for grouping in `SectionList` |
| `createdAt` | `Date` / `Timestamp` | Creation timestamp (used by the *Newest* sort) |

### Local Setup & EAS Build

1. Install dependencies:
   ```sh
   npm ci
   ```
2. Create a Firebase project, enable **Cloud Firestore**, and register a Web App.
3. Create `.env.local` in the repository root:
   ```dotenv
   EXPO_PUBLIC_FIREBASE_API_KEY=
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
   EXPO_PUBLIC_FIREBASE_APP_ID=
   ```
4. Run locally or build Android via EAS:
   ```sh
   npm run web       # Open web version in browser
   npm run android   # Run on Android device/emulator
   npm run ios       # Run on iOS simulator
   npx eas-cli build --platform android --profile preview
   ```

---

## Bahasa Indonesia

### Gambaran Umum

Aplikasi kasir (Point of Sale ringan) untuk **Warkop Suyitno** yang dibangun dengan **Expo**, **React Native**, dan **Cloud Firestore**. Aplikasi berjalan lintas platform di **Android**, **iOS**, dan **Web** dengan sinkronisasi katalog barang secara real-time.

**Versi Web:** https://warkopsuyitno.vercel.app/

### Fitur Utama

- **Mode Kasir:**
  - **Katalog Terkelompok:** Menampilkan daftar menu/barang yang dikelompokkan per kategori menggunakan `SectionList` dengan inisial avatar berwarna otomatis.
  - **Pencarian & Pengurutan:** Cari barang berdasarkan nama atau kategori, serta urutkan daftar (**A–Z**, **Harga Termurah**, atau **Terbaru**).
  - **Keranjang Pesanan:** Tambah item dengan satu ketukan, ubah jumlah (`+` / `-`), kosongkan keranjang, dan buka modal rincian pesanan untuk melihat total item serta total harga.
- **Mode Admin:**
  - Beralih tampilan melalui tombol **Admin Mode** di bagian header.
  - **Kelola Katalog (CRUD):** Tambah barang baru, edit data barang yang dipilih, atau hapus barang dari database dengan dialog konfirmasi.
  - **Sinkronisasi Real-Time:** Setiap perubahan langsung tersimpan dan disinkronkan secara otomatis ke seluruh perangkat yang terhubung melalui listener `onSnapshot` Firestore.

### Menjalankan Secara Lokal

1. Pastikan **Node.js** dan **npm** sudah terinstal, lalu jalankan `npm ci` di folder repositori.
2. Buat proyek Firebase, aktifkan **Cloud Firestore**, dan daftarkan aplikasi web di dalamnya.
3. Isi file `.env.local` dengan konfigurasi Firebase Web SDK Anda (lihat daftar variabel pada bagian [English](#local-setup--eas-build) di atas).
4. Jalankan `npm run web` untuk membuka versi browser, `npm run android` untuk Android, atau `npm run ios` untuk iOS.

> **Catatan Keamanan:** Untuk pengujian lokal maupun produksi, pastikan aturan akses (`Firestore Security Rules`) pada database Firebase Anda sudah disesuaikan agar tidak terbuka sembarangan.
