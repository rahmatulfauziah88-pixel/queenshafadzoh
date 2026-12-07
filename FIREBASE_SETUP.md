# Menyiapkan Firebase untuk QUEENSHAFADZOH

Website belum tersambung ke Firebase sampai konfigurasi proyek milik pengelola dimasukkan dan aplikasi diperbarui. Jangan masukkan data santri asli sebelum tahap ini selesai dan diuji.

## 1. Buat proyek Firebase
1. Buka https://console.firebase.google.com/ dan buat proyek bernama QUEENSHAFADZOH.
2. Tambahkan aplikasi Web (ikon </>) dan salin konfigurasi web.
3. Aktifkan Authentication > Sign-in method > Email/Password.
4. Buat Firestore Database dan pilih lokasi yang sesuai.
5. Aktifkan Storage.

## 2. Konfigurasi web
1. Salin `firebase-config.js.example` menjadi `firebase-config.js`.
2. Ganti seluruh nilai ISI_* dengan konfigurasi aplikasi Web dari Firebase Console.
3. Jangan pernah memasukkan service-account JSON, private key, atau password ke repositori GitHub.
4. Pastikan file `firebase-config.js` tidak dibagikan jika repositori nantinya dibuat privat untuk konfigurasi internal.

Firebase web apiKey bukan password admin, tetapi tetap jangan membagikan kredensial server atau service account.

## 3. Terapkan aturan keamanan
1. Salin isi `firestore.rules` ke Firebase Console > Firestore Database > Rules, lalu Publish.
2. Salin isi `storage.rules` ke Firebase Console > Storage > Rules, lalu Publish.
3. Aturan ini membuat data santri, laporan hafalan, dan profil bisa dibaca publik, tetapi penambahan/perubahan/penghapusan hanya untuk akun dengan dokumen peran staf.
4. Buat akun admin melalui Authentication > Users > Add user.
5. Catat UID akun admin tersebut, lalu di Firestore buat koleksi `staff`, dokumen dengan ID persis UID tadi, dan field:
   - `role` (string): `admin`
   - `name` (string): nama admin
6. Buat akun ustaz/ustazah melalui Authentication, lalu admin menambahkan dokumen `staff/{UID}` dengan `role: "ustaz"`.

Jangan membuat fitur pendaftaran admin terbuka di website. Peran staf hanya boleh diberikan oleh admin melalui jalur tepercaya.

## 4. Struktur koleksi
- `staff/{uid}`: role admin/ustaz dan nama staf.
- `students/{id}`: nama, gender, group, teacher, photoUrl.
- `hifz/{id}`: studentId, student, date, kind, surah, start, end, score, note.
- `profiles/{id}`: name, role, photoUrl.

## 5. Privasi santri
Aturan di atas sengaja mengikuti kebutuhan direktori publik. Sebelum mengaktifkannya, pastikan pesantren memiliki persetujuan wali santri untuk menampilkan nama lengkap, foto, dan laporan hafalan. Jangan menyimpan alamat rumah, nomor telepon, tanggal lahir, atau informasi pribadi lain di koleksi publik.

## Status
Ini adalah fondasi konfigurasi dan aturan keamanan. Antarmuka saat ini masih prototipe berbasis penyimpanan browser; file aturan ini belum otomatis menghubungkan formulir ke Firebase. Integrasi aplikasi, login, unggah foto, sinkronisasi, dan pengujian lintas akun/perangkat harus diselesaikan sebelum dipakai operasional.
