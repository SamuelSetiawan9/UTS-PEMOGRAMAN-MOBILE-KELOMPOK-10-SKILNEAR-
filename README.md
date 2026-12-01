# SkillNear — Temukan & Tawarkan Jasa di Sekitarmu

Aplikasi mobile **Flutter & Dart + Firebase** untuk UTS Pemrograman Mobile II.
Satu akun bisa menjadi **Pelanggan** (cari & pesan jasa) sekaligus **Penyedia Jasa** (tawarkan keahlian & kelola pesanan).
Tampilan mengikuti desain Figma "SkillNear UI" (navy `#0B2545`, teal `#13A89E`).

## Setup Firebase (sekali saja)
1. Buka https://console.firebase.google.com → **Add project** (mis. `skillnear`).
2. **Authentication → Sign-in method → Email/Password → Enable.**
3. **Firestore Database → Create database** (lokasi `asia-southeast2` Jakarta atau terdekat).
4. **Firestore → Rules** → tempel isi file `firestore.rules` → **Publish**.
5. Di terminal (folder proyek):
```bash
flutter create .                                   # membuat folder android/ ios/
python3 tools/setup_android.py                     # nama app, izin internet+lokasi, minSdk 23
dart pub global activate flutterfire_cli
flutterfire configure                              # pilih project, centang Android (dan iOS bila perlu)
flutter pub get
flutter run
```
`flutterfire configure` menimpa `lib/firebase_options.dart` dan menambah `google-services.json` otomatis.
Jika Firebase belum dikonfigurasi, aplikasi menampilkan layar "Firebase belum siap".

### Mengisi data contoh
Firestore awalnya kosong. Login, buka **Profil → Pengaturan → "Isi data jasa contoh ke Firestore"** (tampil pada mode debug).
Setelah itu hapus `|| request.resource.data.isSample == true` di `firestore.rules`, lalu publish ulang.

### Cara mencoba dua sisi
1. Daftar **Akun A** (peran: Mencari jasa) dan **Akun B** (peran: Menawarkan jasa; lewati verifikasi).
2. Di Akun B: mode Penyedia → **Jasaku → +** → tambah jasa.
3. Di Akun A: cari jasa Akun B → pesan → bayar → lihat di **Pesanan**.
4. Di Akun B: **Pesanan → Terima** (alamat lengkap baru terlihat setelah ini) → chat → **Tandai Selesai**.
5. Di Akun A: **Beri Ulasan** → rating jasa ikut diperbarui. Verifikasi disetujui admin lewat Firebase Console (ubah `users/{uid}.verification` jadi `Terverifikasi`).

## Struktur folder
```
lib/
├── main.dart, app.dart, firebase_options.dart
├── core/        theme, routes (named routes), utils (format, validasi)
├── models/      app_user, service_item(+Review), booking(+status), chat_message, notification_item, category
│                (semua punya fromMap/toMap untuk Firestore)
├── data/        dummy_data.dart (kategori + data jasa contoh)
├── providers/   STATE MANAGEMENT + akses Firebase
│   ├── auth_provider          FirebaseAuth + profil users/{uid}, mode Pelanggan/Penyedia
│   ├── catalog_provider       services (real-time), cari/urut/filter, tambah jasa, ulasan (transaksi), laporan
│   ├── booking_provider       bookings (2 stream: sebagai pelanggan & penyedia), status, alamat privat, penghasilan
│   ├── chat_provider          chats/{bookingId}/messages (real-time)
│   ├── notification_provider  notifications (real-time)
│   └── nav_provider
├── widgets/     komponen UI reusable
└── screens/     auth/ customer/ provider/ common/
test/            utils_test, models_test, providers_test, widget_test (memakai fake_cloud_firestore & firebase_auth_mocks)
firestore.rules  aturan keamanan Firestore
```

## Struktur database Firestore
| Koleksi | Isi | Aturan akses ringkas |
|---|---|---|
| `users/{uid}` | name, email, phone, isCustomer, isProvider, verification | baca: login; tulis: pemilik (verifikasi final hanya admin) |
| `services/{id}` | ownerId, title, providerName, category, about, price, unit, rating, reviewCount, distanceKm, active | baca: login; ubah: pemilik (orang lain hanya rating/reviewCount) |
| `services/{id}/reviews/{id}` | author, authorId, rating, text, createdAt | baca: login; tulis: penulis |
| `bookings/{id}` | customerId, providerId, ringkasan jasa, date, time, area, note, paymentMethod, status, paid, reviewed | hanya pelanggan & penyedia terkait |
| `bookings/{id}/private/address` | address | pelanggan selalu; **penyedia hanya setelah status diterima/selesai** |
| `chats/{bookingId}/messages/{id}` | senderId, text, createdAt | hanya pelanggan & penyedia pesanan itu |
| `notifications/{id}` | userId, title, body, icon, unread, createdAt | hanya pemilik |
| `reports/{id}` | reporterId, targetUserId, serviceId, reason, story, block | hanya bisa dibuat |

## Fitur
Splash (auto-login) · Onboarding · Login/Register (Firebase Auth) · Verifikasi penyedia · Beranda · Cari/urut/kategori · Detail jasa + ulasan real-time · Booking (validasi) · Pembayaran (tunai / simulasi) · Pesanan + batalkan · Chat real-time · Ulasan · Lapor & blokir · Dashboard penyedia, Jasaku, Kelola pesanan, Penghasilan · Notifikasi real-time · Profil, toggle mode, pengaturan.

## Konsep yang diterapkan
Dart (OOP, null safety, async/await, Stream, enum, extension, records, switch expression) · UI Flutter (Material 3, widget reusable, ListView/GridView/PageView/TabBar/NavigationBar/StreamBuilder) · Named routes + argumen · State management **Provider** (`ChangeNotifier`, `ProxyProvider`) · Form validation · Firebase Auth & Cloud Firestore (real-time) · Pengujian otomatis.

## Pengujian
`flutter test` — mencakup validasi form, pencarian/urutan/filter, tambah jasa, ulasan (rating rata-rata), alur pesanan sampai selesai (penghasilan & notifikasi), privasi alamat, serta alur UI form → pembayaran → pesanan terkirim.

## Catatan & pengembangan lanjutan
- Pembayaran non-tunai masih **simulasi** (belum payment gateway). Unggah foto (KTP, selfie, portofolio) masih tampilan saja → lanjutkan dengan `firebase_storage` + `image_picker`.
- Notifikasi dibuat dari aplikasi; untuk produksi pindahkan ke Cloud Functions + FCM (push).
- Jarak jasa berupa data contoh; lanjutkan dengan GPS (`geolocator`) dan peta.

## Nama & ikon aplikasi
1. Setelah `flutter create .`, buka `android/app/src/main/AndroidManifest.xml` dan ubah `android:label="skillnear"` menjadi `android:label="SkillNear"`.
2. Jalankan `flutter pub get` lalu `dart run flutter_launcher_icons` untuk membuat ikon launcher dari `assets/images/icon.png`.
3. Jalankan ulang `flutter run` (instal ulang aplikasi agar ikon baru tampil).

## Foto kategori (tampil di kartu jasa, hero detail, dan galeri portofolio)
Unduh foto lalu simpan di `assets/images/categories/` dengan nama **persis** berikut (format `.jpg`):

| File | Isi foto yang cocok | Kata kunci pencarian |
|---|---|---|
| `home.jpg` | tukang / teknisi AC / listrik | "air conditioner technician", "handyman" |
| `photography.jpg` | fotografer dengan kamera | "photographer camera" |
| `creative.jpg` | desainer di depan laptop | "graphic designer laptop" |
| `education.jpg` | guru privat dan murid | "private tutor student" |
| `automotive.jpg` | montir motor/mobil | "motorcycle mechanic" |
| `cleaning.jpg` | layanan bersih-bersih rumah | "home cleaning service" |

Opsional untuk galeri portofolio: `home_2.jpg`, `home_3.jpg`, `photography_2.jpg`, dst.
Sumber foto gratis: unsplash.com dan pexels.com (cek lisensi tiap foto sebelum dipakai).
Saran ukuran: rasio 4:3 atau persegi, lebar ~800 px, < 300 KB. Jalankan ulang `flutter run` (restart penuh) setelah menambah foto.
Jika foto belum ada, aplikasi menampilkan latar hijau dengan ikon kategori (tidak error).

## Tampilan & animasi
- Warna latar: putih kehijauan `#F2FBFA` (lebih terang), kartu putih, aksen teal `#13A89E`, teks navy `#0B2545`.
- Font **Inter** disertakan di `assets/fonts/` (tanpa koneksi internet).
- Logo baru (pin lokasi + kunci inggris + kilau): `assets/images/logo.svg` (sumber), `logo.png`, `icon.png`, `icon_foreground.png`.
- Splash beranimasi, transisi antar halaman (memudar + geser), dan kartu daftar yang muncul perlahan.


## Pembaruan: fitur tambahan
- **Unggah foto (gratis, tanpa Firebase Storage):** foto jasa, KTP, dan selfie diambil dengan `image_picker`, dikecilkan (lebar 640-800 px, kualitas 55-60%), lalu disimpan sebagai base64 di Firestore (batas dokumen 1 MB). Foto identitas disimpan privat di `users/{uid}/private/verification`.
- **GPS & jarak nyata:** `geolocator`. Penyedia menekan "Gunakan lokasiku" saat tambah/edit jasa; pelanggan melihat jarak nyata dari lokasinya. Jasa tanpa koordinat memakai jarak cadangan.
- **Edit jasa**, **filter harga & jarak** (halaman Cari), **lupa & ubah kata sandi** (email reset Firebase), **ubah profil**, **daftar pengguna diblokir** (jasa mereka disembunyikan), **Pusat bantuan / Syarat / Privasi alamat**, dan **grafik penghasilan 4 minggu** dari data asli.
- iOS: tambahkan `NSLocationWhenInUseUsageDescription`, `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription` di `ios/Runner/Info.plist`.

## Belum ada
Payment gateway asli, notifikasi push (FCM), login Google, dan panel admin (verifikasi masih manual lewat Firebase Console).
