# Queenshafadzoh — PP Nurul Wafa Queen

Portal awal monitoring tahfidz Al-Qur'an dengan tema navy blue dan putih.

## Isi versi awal
- Dashboard ringkas
- Direktori santri dengan foto, pencarian, kelas/halaqah, dan pembimbing
- Input setoran ziyadah dan murajaah
- Profil pengasuh dan pembimbing yang dapat ditambah dengan foto
- Rekap setoran dan cetak melalui dialog Print / Save as PDF
- Tampilan responsif untuk HP dan komputer

## Identitas awal
- Pengasuh: KH. Mahfudz Sibawaihi
- Pengasuh: Neng Hajjah Sofiatun Amaliyah
- Pembimbing Tahfidz: Neng Rahma

## Cara melihat
Buka `index.html` di browser, atau aktifkan GitHub Pages melalui Settings → Pages → Deploy from a branch → main → /(root).

## Status integrasi Firebase
- Firebase Authentication: login email/password sudah terhubung di kode.
- Firestore: baca publik dan penyimpanan data santri, setoran, serta profil sudah dihubungkan.
- Firebase Storage: unggah foto sudah dihubungkan (maksimal 5 MB).
- UI: tombol pengelolaan hanya ditampilkan untuk akun yang memiliki dokumen staf dengan role admin/ustaz.
- Konfigurasi web Firebase sudah dimasukkan ke aplikasi.

**Belum operasional:** pemilik proyek masih harus mengaktifkan Authentication, membuat Firestore dan Storage, menerbitkan rules dari file `firestore.rules` dan `storage.rules`, membuat akun admin serta dokumen `staff/{UID}`, dan menambahkan domain hosting ke Authorized domains. Ikuti `FIREBASE_SETUP.md`.

Jangan masukkan data santri sebenarnya sebelum seluruh konfigurasi dan pengujian selesai. Direktori dan laporan dapat dibaca publik sesuai rancangan; pastikan persetujuan wali santri untuk nama, foto, dan laporan sudah diperoleh. Jangan masukkan data pribadi sensitif.


## Fondasi Firebase (tahap persiapan)
Repositori sekarang juga memuat:
- `firebase-config.js.example`: contoh konfigurasi aplikasi web Firebase.
- `firestore.rules`: aturan baca publik dan tulis terbatas untuk staf.
- `storage.rules`: aturan foto publik dengan unggahan terbatas untuk staf.
- `FIREBASE_SETUP.md`: panduan membuat proyek, menerapkan rules, dan menyiapkan admin pertama.

**Catatan:** penambahan file ini belum berarti Firebase sudah aktif. Antarmuka `index.html` masih menggunakan localStorage dan belum memakai login/database Firebase. Integrasi kode dan pengujian tetap diperlukan sebelum operasional.
