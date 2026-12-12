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

## 6. Aktifkan layanan dan terbitkan rules
1. Di Firebase Console, buka Authentication > Get started > Sign-in method > Email/Password, aktifkan lalu Save.
2. Buka Firestore Database > Create database. Setelah database dibuat, buka tab Rules, tempel isi `firestore.rules`, lalu Publish.
3. Buka Storage > Get started. Setelah bucket dibuat, buka Rules, tempel isi `storage.rules`, lalu Publish.
4. Di Authentication > Settings > Authorized domains, pastikan domain tempat website akan dibuka ditambahkan (misalnya domain GitHub Pages jika nanti dipakai).

## 7. Login pertama
1. Authentication > Users > Add user: buat email dan password admin.
2. Buka Firestore Data, buat koleksi `staff`.
3. Buat dokumen dengan Document ID sama persis dengan UID admin dari Authentication > Users.
4. Tambahkan field `role` bertipe string bernilai `admin`, dan field `name` bertipe string.
5. Untuk ustaz/ustazah, buat akun di Authentication lalu admin menambahkan dokumen `staff/{UID}` dengan `role` bernilai `ustaz`.

## Status integrasi
Kode `index.html` sekarang sudah menggunakan Firebase Authentication untuk login email/password, Firestore untuk membaca/menyimpan data santri, setoran dan profil, serta Firebase Storage untuk foto. Data publik dapat dibaca tanpa login; formulir pengelolaan hanya tampil untuk akun yang memiliki dokumen staf dengan role `admin` atau `ustaz`.

**Belum siap operasional sampai pengelola membuat layanan Firestore dan Storage, menerbitkan rules, membuat akun admin dan dokumen role, menambahkan domain resmi ke Authorized domains, lalu menguji login, input, tampilan publik, dan foto.** Jangan masukkan data santri sebenarnya sebelum seluruh pengujian berhasil.


## 8. Akun wali santri (portal pribadi)
1. Admin membuat akun wali melalui Firebase Console > Authentication > Users > Add user.
2. Salin UID akun wali dari daftar Users.
3. Di Firestore buat dokumen pada koleksi `parents` dengan Document ID sama persis dengan UID tersebut, field `role` bertipe string bernilai `wali`, dan field `name` bertipe string.
4. Saat admin menambahkan data santri di website, isi kolom **UID akun wali** dengan UID tadi. Satu akun wali dapat dihubungkan ke lebih dari satu santri dengan memakai UID yang sama.
5. Setiap setoran baru otomatis membawa UID wali dari data santri. Wali hanya dapat membaca dokumen santri dan setoran yang memiliki `parentUid` sama dengan UID login.
6. Uji dengan dua akun wali berbeda. Pastikan akun pertama tidak bisa membaca santri atau laporan milik akun kedua.

## 9. Keamanan dan batasan saat ini
- `firestore.rules` telah diubah agar data santri dan setoran tidak bisa dibaca publik. Profil pengasuh/pembimbing tetap dapat dibaca publik.
- Admin mengelola data santri dan akun; pembina dapat memasukkan setoran; wali hanya membaca data anak yang ditautkan.
- Akun wali dan dokumen `parents/{UID}` harus dibuat manual oleh admin di Firebase Console pada tahap ini.
- Data setoran lama yang belum memiliki field `parentUid` tidak akan terlihat pada portal wali. Admin perlu mengisi field tersebut pada setiap dokumen lama yang sesuai sebelum wali memakai portal.
- Form foto belum terhubung ke Firebase Storage; jangan mengandalkan unggah foto dari formulir sampai integrasi tersebut diselesaikan.
- Pengujian keamanan langsung ke proyek Firebase dan deployment hosting belum dapat dilakukan dari perubahan kode GitHub saja.
