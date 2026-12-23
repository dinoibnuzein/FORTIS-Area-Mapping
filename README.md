# FORTIS · Area Mapping CCU

Dashboard Streamlit untuk supervisor Customer Care Unit di Buduran, Sidoarjo.
Proyek magang ini memakai data operasional yang diberikan pengguna dan belum menjadi aplikasi resmi PT Japfa Comfeed Indonesia Tbk.

## Pakai proyek yang sudah terpasang

1. Jika masih ada data kerja di browser, unduh cadangan CSV sebelum menutup aplikasi.
2. Hentikan Streamlit dengan **Ctrl+C**. Simpan salinan kode lama, lalu ganti `app.py` di folder utama proyek FORTIS. Pertahankan folder `assets` dan `.streamlit`.
3. Di terminal proyek, jalankan perintah berikut.

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Paket Python tetap sama. Jika belum ada folder lingkungan virtual atau PowerShell tidak menemukan Python di dalamnya, ikuti langkah pemasangan dari awal.

## Pasang dari awal di Windows

Ekstrak ZIP, lalu buka folder **FORTIS_Pixel** di VS Code. Buka **Terminal → New Terminal** dan pastikan `app.py` dan `requirements.txt` terlihat saat menjalankan `Get-ChildItem`.

Jika Python 3.13 sudah terpasang, jalankan setiap perintah berikut secara berurutan.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Python 3.12 juga bisa digunakan. Ganti `-3.13` dengan `-3.12` pada perintah pertama.
Pemasangan pustaka memerlukan koneksi internet. Setelah terpasang, jalankan perintah terakhir saja untuk membuka aplikasi.

Buka [localhost:8501](http://localhost:8501) jika browser tidak terbuka otomatis. Jika port tersebut sedang digunakan, tambahkan `--server.port 8502` pada akhir perintah Streamlit lalu buka [localhost:8502](http://localhost:8502).

## Menu dashboard

| Menu | Kegunaan |
|---|---|
| Ringkasan | Lihat jumlah stable, penetrasi, lima klaster terbesar, order dan dua target bulanan. |
| Peta klaster | Pilih skema rute dan klik kotak wilayah atau pakai daftar wilayah. Salin briefing WhatsApp dari panel detail. Skema bawaan bisa digunakan secara lokal tanpa internet. Aktifkan OpenStreetMap untuk melihat peta daring. |
| Gap wilayah | Urutkan dan saring klaster berdasarkan ring. Buka catatan klaster, isi temuan dan tekan **Simpan catatan**. Perubahan otomatis tampil pada detail peta. |
| Kuadran volume | Tambah atau edit stable, tetapkan satu PIC dan isi order serta potensi tiap varian. Ubah ambang potensi untuk melihat kuadran keputusan. |
| Tim & target | Bandingkan skema wilayah, susun pasangan kunjungan dan tentukan pembagian target sesuai kapasitas waktu kerja atau FTE. |
| Katalog produk | Lihat kemasan asli, edit harga, masukkan nutrisi dan pilih produk pembanding untuk tiap varian. |

Di layar kecil, sentuh tombol panah ganda di kiri atas untuk membuka atau menutup menu. Tabel lebar dapat digeser ke samping.

## Simpan pekerjaan

- Tekan tombol **Simpan** pada formulir sebelum berpindah halaman. Data kerja disimpan di sesi browser dan bisa hilang jika tab dimuat ulang, ditutup atau server dimulai ulang.
- Pilih **Ekspor data → Cadangan CSV** untuk menyimpan seluruh data sesi. Gunakan **Pulihkan data → Terapkan CSV** untuk memuat cadangan setelah membuka kembali aplikasi. Mengimpor cadangan akan menggantikan data sesi aktif.
- Pilih **Ekspor data → Laporan Excel** untuk membaca lima lembar laporan. Hanya format CSV cadangan FORTIS yang dapat diimpor kembali.
- Sakelar simulasi harga, nutrisi dan prospek berada di panel kiri. Keduanya mati saat pertama dibuka. Data contoh hanya memengaruhi tampilan sehingga tidak mengubah order atau isi ekspor.

## Cara membaca data

- Papan CCU mencakup 151 stable di 10 klaster, dengan 48 aktif dan 103 belum aktif. Data individual yang dimasukkan tidak mengubah angka agregat. Untuk mengganti rekap, sesuaikan `AREA_DATA` setelah angka baru diverifikasi.
- Data awal Pandesa sebesar 80 sak atau 2 ton per bulan terdiri dari 10 sak F100 dan 70 sak F102. Wilayah dan PIC masih perlu dikonfirmasi. Order yang sudah dicatat hanya mencakup sebagian akun.
- Setiap sak berbobot 25 kg. Target fokus adalah 280 sak atau 7 ton, target lama 300 sak atau 7,5 ton, dan target penuh 600 sak atau 15 ton. Selisih 320 sak antara target fokus dan penuh dihitung dari dua target tersebut.
- Usulan skema searah mencakup 21 stable James dan 18 stable tim tele-saring, termasuk 6 stable Jombang–Mojokerto yang sebelumnya ditangani James. Indeks ring merupakan ukuran beban relatif. Nilainya tidak menyatakan kilometer.
- Peta menampilkan titik representatif wilayah dan garis koridor. Gunakan informasi rute aktual sebelum berangkat. Keputusan kunjungan, ambang potensi dan persentase FTE perlu dikonfirmasi oleh supervisor.
- Harga kompetitor mengacu pada catatan papan 6 Desember 2026. Klaim disalin secara ringkas dari bagian kemasan yang terbaca. Verifikasi harga dan kandungan nutrisi terhadap catatan internal sebelum mengambil keputusan.

## Berkas dan sumber visual

- `app.py` memuat kode Streamlit, ilustrasi kuda bergaya 16-bit, font Jersey 10 dan Silkscreen, ikon Pixelarticons serta garis besar peta skematis. Lisensi font dan ikon dicantumkan di akhir kode.
- `assets/fortis_bags.jpg` adalah foto kemasan asli dari proyek. Jika tidak tersedia, unggah foto tiga produk dengan susunan yang sama dari menu Katalog produk.
- `.streamlit/config.toml` menetapkan tema terang dan batas unggahan 20 MB. `requirements.txt` berisi versi pustaka untuk menjalankan aplikasi.
- Skema wilayah menggunakan geometri Natural Earth Admin 1 skala 1:10m yang disederhanakan melalui QGIS. Peta daring menggunakan OpenStreetMap melalui Folium.

Untuk penerapan di server, gunakan `app.py` sebagai berkas utama dan pertahankan struktur folder. Batasi akses ke data operasional hanya bagi pihak berwenang.
