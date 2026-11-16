# KasirSederhana

Aplikasi kasir untuk Warkop Suyitno, dibangun dengan Expo, React Native, dan Cloud Firestore. Aplikasi dapat dijalankan di Android dan web.

## Fitur

- **Tampilan kasir** untuk mencari barang berdasarkan nama atau kategori, menyusun pesanan, mengubah jumlah item, dan melihat total.
- **Tampilan admin** untuk menambah, mengubah, dan menghapus barang beserta harga dan kategorinya.
- **Sinkronisasi katalog** secara real time melalui koleksi `barang` di Cloud Firestore.

## Menjalankan secara lokal

1. Instal Node.js dan npm, lalu jalankan `npm ci` dari folder repositori.
2. Buat aplikasi web di proyek Firebase pengembangan dan aktifkan Cloud Firestore.
3. Buat file `.env.local` di folder repositori dan isi nilai dari konfigurasi aplikasi web Firebase milikmu.

   ```dotenv
   EXPO_PUBLIC_FIREBASE_API_KEY=
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
   EXPO_PUBLIC_FIREBASE_APP_ID=
   ```

4. Jalankan `npm run web` untuk membuka aplikasi di browser atau `npm run android` untuk menggunakan perangkat atau emulator Android.

Tombol **Admin Mode** mengubah tampilan di aplikasi. Untuk pengujian akses Firestore, gunakan database pengembangan dengan aturan akses yang sesuai.

[Versi web](https://warkopsuyitno.vercel.app/)
