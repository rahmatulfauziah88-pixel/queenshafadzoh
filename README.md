# Queenshafadzoh — PP Nurul Wafa Queen

Portal monitoring tahfidz Al-Qur'an PP Nurul Wafa Queen. Alamat resmi: Desa Demung, Kecamatan Besuki, Kabupaten Situbondo, Jawa Timur.

## Isi versi awal
- Dashboard ringkas
- Direktori santri dengan foto, pencarian, kelas/halaqah, dan pembimbing
- Input setoran ziyadah dan murajaah
- Profil pengasuh dan pembimbing yang dapat ditambah dengan foto
- Rekap setoran dan cetak melalui dialog Print / Save as PDF
- Tampilan responsif untuk HP dan komputer

## Identitas awal
- Alamat: Desa Demung, Kecamatan Besuki, Kabupaten Situbondo, Jawa Timur
- Pengasuh: KH. Mahfudz Sibawaihi
- Pengasuh: Neng Hajjah Sofiatun Amaliyah
- Pembimbing Tahfidz: Neng Rahma

## Cara melihat
Buka `index.html` di browser, atau aktifkan GitHub Pages melalui Settings → Pages → Deploy from a branch → main → /(root).

## Status integrasi Firebase
- Kode saat ini memuat Firebase Authentication dan Firestore untuk akun staf, data santri, setoran, serta profil.
- Konfigurasi Firebase web telah tertanam di `index.html`.
- Form unggah foto belum selesai diintegrasikan dengan Firebase Storage.
- Akses wali santri dan pembatasan laporan per anak belum tersedia.

**Belum siap operasional:** akses wali santri belum dibangun, integrasi unggah foto belum selesai, dan Firebase perlu diuji langsung di Console. Jangan gunakan data santri sebenarnya sampai kontrol akses wali dan aturan keamanan selesai diuji.

Jangan masukkan data santri sebenarnya sebelum seluruh konfigurasi dan pengujian selesai. Data santri dan laporan hafalan tidak boleh dibuka untuk umum. Sebelum dipakai, batasi akses laporan hanya untuk staf berwenang dan wali yang terhubung dengan anaknya. Jangan masukkan data pribadi sensitif.


## Fondasi Firebase (tahap persiapan)
Repositori sekarang juga memuat:
- `firebase-config.js.example`: contoh konfigurasi aplikasi web Firebase.
- `firestore.rules`: aturan baca publik dan tulis terbatas untuk staf.
- `storage.rules`: aturan foto publik dengan unggahan terbatas untuk staf.
- `FIREBASE_SETUP.md`: panduan membuat proyek, menerapkan rules, dan menyiapkan admin pertama.

**Catatan:** penambahan file ini belum berarti Firebase sudah aktif. Antarmuka `index.html` masih menggunakan localStorage dan belum memakai login/database Firebase. Integrasi kode dan pengujian tetap diperlukan sebelum operasional.
