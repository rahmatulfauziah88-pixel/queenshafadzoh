# Menyiapkan Firebase untuk QUEENSHAFADZOH

Panduan ini diperlukan sebelum website digunakan dengan data santri sebenarnya.

## 1. Siapkan proyek Firebase
1. Buka https://console.firebase.google.com/ dan pilih/buat proyek milik pengelola.
2. Tambahkan aplikasi Web (ikon </>) dan salin konfigurasi web.
3. Aktifkan Authentication → Sign-in method → Email/Password.
4. Buat Firestore Database.

Konfigurasi Firebase web saat ini tertulis di `index.html`. Pastikan nilainya benar-benar berasal dari proyek Firebase yang akan dipakai. Jangan pernah memasukkan service-account JSON, private key, atau password ke GitHub.

## 2. Terbitkan Firestore Rules
1. Buka Firebase Console → Firestore Database → Rules.
2. Salin seluruh isi file `firestore.rules` dari repository ini.
3. Tekan **Publish**.
4. Jika Rules tidak diterbitkan, akses laporan dapat gagal atau data bisa tidak terlindungi sesuai rancangan.

Aturan yang disediakan:
- `students`: direktori dapat dibaca publik; hanya admin dapat menulis.
- `profiles`: profil dapat dibaca publik; hanya admin dapat menulis.
- `hifz` dan `attendance`: hanya staf berwenang dapat membaca/menulis.
- `staff`: staf dapat membaca dokumennya sendiri; admin mengelola peran.
- `guardianPortals/{token}`: tautan wali menggunakan token acak; dokumen portal dapat diambil melalui token tersebut.
- `guardianPortals/{token}/reports`: laporan anak dapat dibaca oleh pemegang tautan wali; hanya staf yang dapat menulis.

**Penting:** tautan wali adalah kunci akses. Siapa pun yang menerima atau meneruskan tautan tersebut dapat melihat laporan anak terkait. Kirim secara pribadi kepada wali yang benar, jangan bagikan ke grup publik, dan uji dengan data dummy dahulu.

## 3. Buat akun admin dan pembina
1. Buka Authentication → Users → Add user untuk membuat akun admin dengan email dan password.
2. Salin UID akun tersebut.
3. Di Firestore, buat koleksi `staff`, lalu dokumen dengan Document ID sama persis dengan UID tadi.
4. Tambahkan field `role` bertipe string bernilai `admin`.
5. Buat akun pembina melalui Authentication, lalu buat dokumen `staff/{UID}` dengan field `role` bernilai `ustaz`.

Jangan menyediakan pendaftaran staf secara publik. Peran staf diberikan manual oleh admin.

## 4. Cara kerja website
- Admin masuk melalui tombol Login staf.
- Admin menambahkan data santri. Website membuat token acak dan menampilkan tautan wali pribadi setelah data tersimpan.
- Admin mengirim tautan itu secara pribadi kepada wali santri yang sesuai.
- Pembina masuk menggunakan akun staf, lalu mengisi setoran hafalan atau kehadiran.
- Data setoran disimpan di koleksi `hifz`; kehadiran disimpan di `attendance`.
- Salinan laporan juga disimpan pada subkoleksi `guardianPortals/{token}/reports` agar wali dapat melihat laporan anaknya tanpa login.
- Wali membuka tautan pribadi untuk melihat laporan hafalan dan kehadiran.

## 5. Struktur data utama
- `staff/{uid}`: role admin/ustaz.
- `students/{id}`: nama, jenis kelamin, kelas/halaqah, pembimbing, dan token wali.
- `hifz/{id}`: studentId, nama santri, tanggal, jenis setoran, surah, ayat, nilai, catatan.
- `attendance/{id}`: studentId, nama santri, tanggal, majlis, status kehadiran, catatan.
- `profiles/{id}`: nama dan jabatan pengasuh/pembimbing.
- `guardianPortals/{token}`: tautan portal pribadi untuk satu santri.
- `guardianPortals/{token}/reports/{id}`: salinan laporan yang dapat dilihat wali terkait.

## 6. Uji sebelum operasional
Gunakan satu santri dan akun dummy terlebih dahulu:
1. Uji login admin dan pembina.
2. Tambahkan satu santri dan salin tautan wali yang dibuat.
3. Masukkan satu setoran hafalan dan satu catatan kehadiran.
4. Buka tautan wali di browser lain tanpa login. Pastikan hanya laporan anak tersebut yang muncul.
5. Coba akses koleksi laporan utama tanpa login; seharusnya ditolak.
6. Pastikan tautan wali tidak dapat ditebak atau dibagikan kepada pihak lain.

## 7. Batasan yang masih perlu diselesaikan
- GitHub Pages harus diaktifkan terpisah di repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.
- Perubahan file `firestore.rules` di GitHub tidak otomatis mengubah aturan di Firebase Console; salin dan Publish secara manual.
- Pengaturan Firebase dan deployment live belum diverifikasi dari sini.
- Form foto santri belum menyelesaikan unggah file ke Firebase Storage. Jangan mengandalkan unggah foto sebelum fitur itu diuji.
- Direktori nama santri bersifat publik. Pastikan ada persetujuan yang sesuai sebelum memasukkan atau menampilkan data santri sebenarnya.
