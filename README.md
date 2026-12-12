# KasirSederhana

Aplikasi kasir (Point of Sale ringan) untuk **Warkop Suyitno** yang dibangun dengan **Expo**, **React Native**, dan **Cloud Firestore**. Aplikasi berjalan lintas platform di **Android**, **iOS**, dan **Web** dengan sinkronisasi katalog barang secara real-time.

**Versi Web:** https://warkopsuyitno.vercel.app/

---

## Fitur Utama

### Mode Kasir
- **Katalog Terkelompok:** Menampilkan daftar menu/barang yang dikelompokkan per kategori menggunakan `SectionList` dengan inisial avatar berwarna otomatis.
- **Pencarian & Pengurutan:** Cari barang berdasarkan nama atau kategori, serta urutkan daftar (**A–Z**, **Harga Termurah**, atau **Terbaru**).
- **Keranjang Pesanan:** Tambah item dengan satu ketukan, ubah jumlah (`+` / `-`), kosongkan keranjang, dan buka modal rincian pesanan untuk melihat total item serta total harga.

### Mode Admin
- Beralih tampilan melalui tombol **Admin Mode** di bagian header.
- **Kelola Katalog (CRUD):** Tambah barang baru, edit data barang yang dipilih, atau hapus barang dari database dengan dialog konfirmasi.
- **Sinkronisasi Real-Time:** Setiap perubahan langsung tersimpan dan disinkronkan secara otomatis ke seluruh perangkat yang terhubung melalui listener `onSnapshot` Firestore.

---

## Teknologi

- **Framework:** Expo (`~54.0.33`), React Native (`0.81.5`), React (`19.1.0`), React Native Web
- **Database:** Firebase SDK (`^12.8.0`) — Cloud Firestore
- **Tipografi & UI:** `@expo-google-fonts/inter`, `LayoutAnimation`

---

## Struktur Proyek & Skema Firestore

```text
├── App.js          # Seluruh logika UI Mode Kasir, Mode Admin, keranjang & koneksi Firestore
├── index.js        # Entry point registrasi root Expo
├── app.json        # Konfigurasi aplikasi Expo (nama, ikon, Android package, EAS projectId)
├── eas.json        # Profil build EAS (development, preview, production)
├── package.json    # Dependensi dan skrip Expo
└── assets/         # Ikon aplikasi dan splash screen
```

Koleksi Cloud Firestore yang digunakan adalah **`barang`** dengan struktur dokumen:

| Field | Tipe | Keterangan |
| :--- | :--- | :--- |
| `name` | `string` | Nama barang atau menu |
| `price` | `number` | Harga satuan dalam Rupiah |
| `category` | `string` | Kategori barang untuk pengelompokan di `SectionList` |
| `createdAt` | `Date` / `Timestamp` | Waktu pembuatan data (dipakai untuk pengurutan *Terbaru*) |

---

## Menjalankan Secara Lokal

1. Pastikan **Node.js** dan **npm** sudah terinstal, lalu pasang dependensi:
   ```sh
   npm ci
   ```
2. Buat proyek Firebase (atau gunakan proyek pengembangan) dan aktifkan **Cloud Firestore** serta daftarkan aplikasi web di dalamnya.
3. Buat file `.env.local` di root repositori berisi konfigurasi Firebase Web SDK Anda:
   ```dotenv
   EXPO_PUBLIC_FIREBASE_API_KEY=
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
   EXPO_PUBLIC_FIREBASE_APP_ID=
   ```
4. Jalankan aplikasi:
   ```sh
   npm run web       # Buka versi web di browser
   npm run android   # Jalankan di perangkat / emulator Android
   npm run ios       # Jalankan di simulator iOS
   ```

> **Catatan Keamanan:** Untuk pengujian lokal maupun produksi, pastikan aturan akses (`Firestore Security Rules`) pada database Firebase Anda sudah disesuaikan agar tidak terbuka sembarangan.

---

## Build Android (EAS)

Konfigurasi `eas.json` menyediakan tiga profil build (`development`, `preview` dengan distribusi internal, dan `production` dengan `autoIncrement`):

```sh
npx eas-cli build --platform android --profile preview
```
