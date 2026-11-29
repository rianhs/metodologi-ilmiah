# Metodologi Ilmiah

Situs mata kuliah Metodologi Ilmiah (23C03112802), Program Studi Kedokteran Hewan, Fakultas Kedokteran, Universitas Hasanuddin.

Alamat situs: https://rianhs.github.io/metodologi-ilmiah/

## Tentang mata kuliah

| Komponen | Keterangan |
|---|---|
| Bobot | 2 sks |
| Semester | IV (genap) |
| Sifat | Wajib |
| Prasyarat | Biostatistika |
| Koordinator | drh. Rian Hari Suharto, M.Sc. |

Mahasiswa belajar menelaah karya ilmiah secara sistematis, menyusun proposal riset, lalu mengomunikasikannya melalui poster dan presentasi lisan. Perkuliahan memakai pembelajaran berbasis kasus dan berbasis proyek.

## Isi situs

| Halaman | Fungsi |
|---|---|
| [`index.html`](index.html) | Portal mata kuliah: informasi umum, tim pengajar, dan tautan perangkat pembelajaran |
| [`rps.html`](rps.html) | Rencana Pembelajaran Semester (RPS) |
| [`rps-baku.html`](rps-baku.html) | RPS format baku untuk cetak PDF |
| [`sap.html`](sap.html) | Satuan Acara Perkuliahan (SAP) pekan 1 sampai 16 |
| [`lembar-kerja.html`](lembar-kerja.html) | Lembar kerja dan penilaian diri Tugas 1 sampai 5 |
| [`rtm-poster.html`](rtm-poster.html) | Rencana Tugas Mahasiswa (RTM) Tugas 6: poster artikel ilmiah |
| [`rtm-proposal.html`](rtm-proposal.html) | RTM Tugas 7: naskah dan presentasi proposal |
| [`rubrik-poster.html`](rubrik-poster.html) | Rubrik penilaian poster artikel ilmiah dan rekap nilai |
| [`rubrik-proposal.html`](rubrik-proposal.html) | Rubrik penilaian naskah dan presentasi proposal riset |
| [`rubrik.css`](rubrik.css) | Desain bersama kedua rubrik (layar dan cetak) |
| [`rubrik.js`](rubrik.js) | Fungsi bersama kedua rubrik (nilai, simpan, rekap, ekspor) |

## Alur tugas

| Tugas | Judul | Pekan | Penilaian |
|---|---|---|---|
| 1 | Calon topik riset | 3–5 | Formatif |
| 2 | Topik final dan kesenjangan riset | 6 | Formatif |
| 3 | Draf pendahuluan proposal | 7 | Formatif |
| 4 | Draf metode proposal | 8–10 | Formatif |
| 5 | Rencana penyajian data | 11–12 | Formatif |
| 6 | Poster artikel ilmiah | 13–14 | Sumatif (10%) |
| 7 | Naskah dan presentasi proposal | 15–16 | Sumatif (70%) |

Sisa bobot nilai berasal dari kuis di LMS Sikola.

## Petunjuk untuk mahasiswa

1. Buka lembar kerja dan isi Tugas 1 sampai 5 secara bertahap.
2. Unduh file simpanan (`.json`) setiap selesai bekerja. Isian tersimpan di peramban dan dapat hilang jika data peramban dihapus.
3. Muat file simpanan tersebut saat berganti perangkat.
4. Gunakan fitur ekspor ke Word untuk melanjutkan penulisan naskah.

## Pemeliharaan

Halaman berupa file HTML tanpa proses *build*; kedua halaman RPS berbagi `rps-data.js`. Font dan ikon dimuat dari layanan daring (Google Fonts dan unpkg).

- Data portal berada di objek `MI` dalam `index.html`.
- Data RPS berada di objek `RPS` dalam `rps-data.js`, dipakai oleh `rps.html` dan `rps-baku.html`. Setelah mengubahnya, salin seluruh blok `const RPS` ke `sap.html`.
- Data khusus SAP berada di objek `SAP` dalam `sap.html`.
- Kedua RTM memuat salinan objek `RPS`. Ketentuan tugas dan salinan indikator rubrik berada di objek `RTM`.
- Perubahan jadwal, judul tugas, atau tim pengajar perlu disamakan di semua halaman terkait.
- Foto dosen disimpan di `img/dosen/` dengan rasio 4:5.
- Tambahkan `?periksa` di akhir alamat SAP untuk memeriksa total menit pembelajaran.

Untuk melihat situs di komputer, unduh repositori lalu buka `index.html` di peramban.

## Penyusun

drh. Rian Hari Suharto, M.Sc.  
Program Studi Kedokteran Hewan, Fakultas Kedokteran, Universitas Hasanuddin

## Lisensi

- Kode program (HTML, CSS, dan JavaScript) berlisensi MIT. Lihat file [`LICENSE`](LICENSE).
- Materi pembelajaran (teks, rubrik, dan lembar kerja) berlisensi [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.id).
- Logo Universitas Hasanuddin, foto dosen, rumusan visi, misi, profil lulusan, dan CPL dari dokumen kurikulum program studi berada di luar kedua lisensi tersebut.
