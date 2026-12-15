# Sprint Review — Sprint [01]

- **Tim** · Four Titude
- **Periode sprint** · 2-12-2026 sampai 14-12-2026
- **Tanggal review** · 15-12-2026
- **Peserta** · |Tazkiya PO| Erin SM | Arif dan Faris DT |
- **Sprint Goal** · [Berhasil digunakan admin untuk melihat rekap data, mengelola promo, menambah promo, mengelola diskon, menambah diskon, menghapus diskon, dan bisa digunakan penyewa untuk menyewa alat berat dan melihat diskon]
- **Hasil Sprint Goal** · [Tercapai]

## Hasil yang ditinjau

| PBI | Skenario atau hasil yang ditinjau | Status | Bukti |
| --- | --- | --- | --- |
| US10001 | 1. Admin dapat mengakses menu Rekap Data untuk melihat halaman Rekap Data Penyewaan. 2. Admin dapat memfilter laporan dengan memilih Jenis Periode (per minggu, per bulan, atau per tahun) serta menentukan waktu spesifik (misalnya bulan dan tahun), lalu menekan tombol Tampilkan Rekap. 3. Sistem menampilkan tabel Rincian Transaksi Penyewaan sesuai periode yang dipilih. 4. Admin dapat mencetak laporan rekap data melalui tombol Cetak Rekap. | Done | <img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/78a2774e-9f7c-46f6-9927-4f235f40e43d" />
| 
| US10002 | 1. Admin dapat mengakses menu Informasi dan memilih tab Promo Alat Berat. 2. Sistem menampilkan tabel Daftar Promo Alat Berat. 3. Data promo ditampilkan secara rapi dan informatif sesuai data terbaru yang tersimpan di dalam sistem. | Done | Demo aplikasi & Pull Request / commit GitHub|
| US10003 | 1. Admin dapat menekan tombol + Tambah Promo pada halaman Kelola Halaman Informasi. 2. Admin dapat mengisikan form data promo. 3. Sistem memvalidasi input yang dimasukkan serta menampilkan pesan kesalahan jika data tidak valid atau kosong. 4. Admin dapat menyimpan data promo melalui tombol Simpan Promo atau membatalkannya melalui tombol Batal. 5. Setelah disimpan, sistem menghitung Harga Promo secara otomatis berdasarkan Harga Normal dan Diskon, lalu menampilkan data promo baru tersebut ke dalam tabel Daftar Promo Alat Berat. | Done | Demo aplikasi & hasil uji input data| 
| US10012 | 1. Admin dapat mengakses menu Informasi dan memilih tab diskon lama sewa. 2. Sistem menampilkan tabel Daftar diskon lama sewa. 3. Data diskon ditampilkan secara rapi dan informatif sesuai data terbaru yang tersimpan di dalam sistem. | Done | Demo aplikasi & Pull Request / commit GitHub| 
| US10013 | 1. Admin dapat menekan tombol + Tambah diskon pada halaman Kelola Halaman Informasi. 2. Admin dapat mengisikan form data diskon. 3. Sistem memvalidasi input yang dimasukkan serta menampilkan pesan kesalahan jika data tidak valid atau kosong. 4. Admin dapat menyimpan data diskon melalui tombol Simpan diskon atau membatalkannya melalui tombol Batal. 5. Setelah disimpan, sistem akan menampilkan data diskon yan dibuat tadi | Done | Demo aplikasi & hasil uji input data| 
| US10014 |1. Admin dapat mengakses menu Informasi dan memilih tab Diskon Lama Sewa. 2. Sistem menampilkan tabel Paket Diskon Lama Sewa beserta tombol hapus (ikon tempat sampah) pada kolom Aksi di setiap baris. 3. Admin dapat menekan tombol hapus pada baris paket diskon yang ingin dihapus. 4. Sistem menampilkan dialog konfirmasi penghapusan untuk mencegah penghapusan data secara tidak sengaja. 5. Setelah dikonfirmasi, paket diskon tersebut terhapus dari database dan langsung hilang dari tabel Paket Diskon Lama Sewa serta halaman informasi penyewa. | Done | Demo aplikasi & hasil uji hapus data |
| US20003 |1. Penyewa dapat memilih unit alat berat yang berstatus Tersedia  dan menekan tombol Sewa Sekarang untuk membuka Formulir Penyewaan Alat Berat. 2. Sistem menampilkan informasi Unit Alat Berat Dipilih beserta Tarif Sewa per hari. 3. Penyewa dapat mengisi kolom wajib meliputi Nama Lengkap / Perusahaan, Nomor Telepon / HP, Tanggal Mulai Sewa, Durasi Sewa (Hari), Alamat Lokasi Proyek, serta kolom Catatan Tambahan (Opsional). 4. Sistem menghitung dan memperbarui Estimasi Total Biaya Sewa secara otomatis berdasarkan tarif sewa dan durasi hari yang dimasukkan. 5. Sistem memvalidasi seluruh kolom wajib (termasuk format angka pada nomor telepon dan durasi minimal 1 hari) sebelum mengirimkan pesanan. 6. Penyewa dapat mengirim pengajuan melalui tombol Kirim Pesanan Sewa (atau membatalkannya melalui tombol Batal. | Done | Demo aplikasi & hasil pengujian end-to-end |
| US20002 |1. Penyewa dapat melihat bagian Diskon Lama Sewa pada halaman utama sistem. 2. Sistem menampilkan daftar kartu paket diskon berdasarkan durasi sewa. 3. Data paket diskon yang ditampilkan sesuai dengan pengaturan paket diskon lama sewa yang dikelola oleh Admin.| Done | Demo aplikasi & dokumentasi UI design |


## Masukan dan keputusan backlog

| Masukan | Pemberi masukan | Keputusan | PBI tindak lanjut | Penanggung jawab |
| --- | --- | --- | --- | --- |
| [Masukan spesifik] | [Nama/peran] | [Tambah, ubah, prioritaskan ulang, atau bahas kembali] | [ID PBI] | [Nama] |
