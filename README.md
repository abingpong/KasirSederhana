# KasirSederhana

[English](#english) | [Bahasa Indonesia](#bahasa-indonesia)

## English

KasirSederhana is a point of sale app I built for Warkop Suyitno using Expo, React Native, and Cloud Firestore. It runs on Android, iOS, and the web, keeping the product catalog synced live across devices.

Web version: https://warkopsuyitno.vercel.app/

### How it works

In Cashier mode, items appear grouped by category inside a `SectionList` with color coded initials. You can search by item name or category, sort by A to Z, lowest price, or newest, tap items to add them to the order cart, adjust quantities, clear the cart, and check the itemized bill inside the modal.

Switching on Admin mode from the header opens catalog management. You can add new items, edit prices or categories, or delete items with a confirmation prompt, and Firestore `onSnapshot` pushes changes straight to every open client.

### Stack and Firestore schema

Built with Expo (`~54.0.33`), React Native (`0.81.5`), React (`19.1.0`), React Native Web, Firebase SDK (`^12.8.0`), and `@expo-google-fonts/inter`.

```text
├── App.js          # Cashier UI, Admin UI, order cart, and Firestore sync
├── index.js        # Expo root registration
├── app.json        # App metadata, icons, Android package, EAS project ID
├── eas.json        # EAS build profiles (development, preview, production)
├── package.json
└── assets/
```

The Firestore collection `barang` stores documents with these fields:

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `name` | `string` | Product or menu name |
| `price` | `number` | Price in IDR |
| `category` | `string` | Group title for `SectionList` |
| `createdAt` | `Date` / `Timestamp` | Creation timestamp used for newest sort |

### Running locally

Install dependencies with `npm ci`, enable Cloud Firestore in a Firebase project with a Web App registered, then create `.env.local` in the project root:

```dotenv
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
```

Start the app or trigger an Android build:

```sh
npm run web
npm run android
npm run ios
npx eas-cli build --platform android --profile preview
```

---

## Bahasa Indonesia

KasirSederhana adalah aplikasi kasir untuk Warkop Suyitno yang dibuat memakai Expo, React Native, dan Cloud Firestore. Aplikasi ini bisa dijalankan di Android, iOS, dan browser dengan sinkronisasi katalog barang secara langsung.

Versi web: https://warkopsuyitno.vercel.app/

### Fitur utama

Pada mode kasir, daftar menu atau barang dikelompokkan per kategori memakai `SectionList` dengan inisial avatar berwarna. Pengguna bisa mencari barang menurut nama atau kategori, mengurutkan daftar (A sampai Z, harga termurah, atau terbaru), menambahkan barang ke keranjang dengan satu ketukan, mengubah jumlah item, mengosongkan pesanan, dan melihat rincian total belanja di modal keranjang.

Tombol Admin Mode di header memindahkan tampilan ke pengelolaan katalog. Admin bisa menambah barang baru, mengubah nama, harga, atau kategori, dan menghapus item dengan dialog konfirmasi. Semua perubahan langsung disinkronkan ke perangkat lain lewat listener `onSnapshot` Firestore.

### Menjalankan secara lokal

1. Pastikan Node.js dan npm sudah terpasang, lalu jalankan `npm ci` dari folder repositori.
2. Buat proyek Firebase, aktifkan Cloud Firestore, dan daftarkan aplikasi web di proyek tersebut.
3. Buat file `.env.local` berisi enam variabel `EXPO_PUBLIC_FIREBASE_*` seperti pada contoh di bagian English di atas.
4. Jalankan `npm run web` untuk membuka di browser, `npm run android` untuk perangkat atau emulator Android, atau `npm run ios` untuk simulator iOS.

Untuk pengujian maupun pemakaian produksi, pastikan Firestore Security Rules pada proyek Firebase Anda sudah diatur agar akses tulis ke koleksi `barang` tidak terbuka bebas.
