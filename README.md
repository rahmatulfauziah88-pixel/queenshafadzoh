# Queenshafadzoh — PP Nurul Wafa Queen

Portal informasi dan pemantauan tahfidz Al-Qur'an PP Nurul Wafa Queen.

## Fitur yang tersedia di kode
- Dashboard dan direktori santri dengan pencarian.
- Login staf menggunakan Firebase Authentication.
- Admin dapat menambah data santri; setiap santri memperoleh tautan wali pribadi.
- Pembina/staf dapat mencatat setoran ziyadah dan murajaah.
- Pembina/staf dapat mencatat kehadiran majlis Maghrib dan Jam 9 Malam dengan status Hadir, Izin, Sakit, atau Alpa.
- Wali dapat melihat laporan hafalan dan kehadiran melalui tautan pribadi tanpa login.
- Profil pengasuh dan pembimbing.
- Tampilan responsif untuk HP dan komputer.

## Identitas
- PP Nurul Wafa Queen
- Pengasuh: KH. Mahfudz Sibawaihi dan Neng Hajjah Sofiatun Amaliyah
- Pembimbing Tahfidz: Neng Rahma
- Alamat: Desa Demung, Kecamatan Besuki, Kabupaten Situbondo, Jawa Timur

## Persiapan wajib sebelum digunakan
1. Pastikan konfigurasi Firebase pada `index.html` menunjuk ke proyek Firebase milik pengelola.
2. Aktifkan Firebase Authentication metode Email/Password dan buat Firestore Database.
3. Salin `firestore.rules` ke Firebase Console → Firestore Database → Rules, lalu tekan **Publish**.
4. Buat akun admin di Authentication. Di Firestore, buat dokumen `staff/{UID}` dengan field `role: "admin"`.
5. Buat akun pembina dan dokumen `staff/{UID}` dengan field `role: "ustaz"`.
6. Uji login, input data, tautan wali, laporan hafalan, dan kehadiran menggunakan data uji terlebih dahulu.

## Privasi
- Direktori santri dan profil dapat dibaca publik. Jangan menampilkan nama/foto santri tanpa persetujuan yang sesuai.
- Koleksi laporan utama `hifz` dan `attendance` hanya dapat dibaca/ditulis staf melalui rules.
- Laporan di `guardianPortals/{token}/reports` dapat dibaca siapa pun yang memegang tautan wali. Tautan itu adalah kunci akses pribadi: kirim hanya kepada wali yang tepat dan jangan unggah ke grup publik.
- Jangan simpan alamat rumah, nomor telepon, atau data pribadi sensitif di website.

## Catatan status
- Perubahan kode di GitHub tidak otomatis menerbitkan Firestore Rules. Rules harus dipublikasikan dari Firebase Console.
- GitHub Pages juga harus diaktifkan melalui Settings → Pages → Deploy from a branch → `main` → `/(root)`.
- Status website online, konfigurasi Firebase, dan izin akses belum dapat diverifikasi hanya dari commit GitHub.
- Form foto belum terhubung ke proses unggah Firebase Storage. Gunakan foto setelah fitur unggah diuji dan diaktifkan.

