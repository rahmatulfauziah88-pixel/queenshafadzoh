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

## PENTING — status penyimpanan dan keamanan
Versi ini adalah **prototipe antarmuka tahap awal**. Data disimpan di localStorage browser/perangkat yang digunakan. Artinya:
- Data tidak otomatis tersinkron ke HP wali santri atau perangkat ustaz lain.
- Upload foto hanya tersimpan di browser tersebut.
- Belum ada autentikasi admin/ustaz yang aman.
- Karena itu, jangan masukkan data pribadi atau data santri sebenarnya dan jangan publikasikan sebagai sistem operasional dulu.

Sebelum dipakai sungguhan, langkah berikutnya adalah menghubungkan Firebase Authentication, Firestore, dan Firebase Storage; membuat aturan keamanan agar hanya akun admin/ustaz dapat menulis data; serta membuat halaman publik hanya-baca untuk santri dan laporan. Kredensial Firebase harus berasal dari pemilik proyek dan tidak boleh ditebak atau ditanam sebagai rahasia di kode.
