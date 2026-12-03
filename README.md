# UAS Teori PBO II — Politeknik Negeri Medan

Halaman ujian daring untuk UAS Teori Pemrograman Berorientasi Objek II (PLMKB301), Prodi D-4 TRPL, Semester A T.A. 2026/2027.

- 60 menit, 15 pilihan ganda (skor 40) dan 5 esai (skor 60)
- Teks soal tidak dapat disalin; jawaban esai tidak dapat ditempel
- Jawaban tersimpan di Google Sheet melalui Google Apps Script
- Kunci jawaban **tidak** ada di repositori ini; penilaian pilihan ganda dilakukan di Apps Script

## Isi repositori

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh halaman ujian (HTML, CSS, JavaScript dalam satu berkas) |
| `assets/logo-polmed.png` | Logo Politeknik Negeri Medan |

> Berkas `Code.gs` dan `Kunci_dan_Rubrik_UAS_PBO2.docx` **jangan** diunggah ke repositori ini.

## Langkah pemasangan

### 1. Siapkan Google Sheet
1. Buat Google Sheet baru, misalnya `UAS PBO2 Sem A 2026`.
2. Buka **Ekstensi → Apps Script**, hapus isi bawaan, tempel isi `Code.gs`.
3. Pilih fungsi `siapkanSheet` lalu **Jalankan**. Izinkan akses saat diminta. Terbentuk sheet `Pengaturan`, `Daftar Peserta`, `Log Mulai`, dan `Jawaban UAS`.
4. Periksa sheet `Pengaturan`: setiap kelas punya **kode akses sendiri** dan jendela waktu mulai (Buka–Tutup). Perubahan di sheet ini langsung berlaku tanpa penerapan ulang.
5. **Terapkan → Penerapan baru → Aplikasi web**
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
6. Salin URL yang berakhiran `/exec`.

### 2. Sambungkan halaman
Buka `index.html`, cari baris berikut, lalu tempel URL tadi:

```js
SCRIPT_URL: "",
```

Selama `SCRIPT_URL` kosong, halaman berjalan dalam **mode pratinjau** (pita kuning di atas, tidak ada data terkirim).

### 3. Terbitkan di GitHub Pages
1. Buat repositori, misalnya `uas-pbo2`, lalu unggah `index.html` dan folder `assets`.
2. **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.
3. Alamat ujian: `https://<akun>.github.io/uas-pbo2/`

### 4. Uji coba sebelum hari ujian
Ubah sementara kolom Buka–Tutup satu kelas di sheet `Pengaturan` agar mencakup waktu sekarang, kerjakan satu kali memakai NIM uji, periksa baris di `Jawaban UAS`, lalu hapus baris uji pada kedua sheet dan kembalikan jadwal. Setiap perubahan `Code.gs` perlu **Terapkan → Kelola penerapan → Edit → Versi baru** agar berlaku.

## Cara kerja singkat

| Hal | Perilaku |
|---|---|
| Kode akses | Satu kode per kelas, hanya berlaku dalam jendela waktu kelas itu. NIM harus ada di `Daftar Peserta` dan cocok dengan kelasnya. |
| Waktu | Batas waktu dicatat server saat peserta menekan Mulai. Memuat ulang halaman tidak mengembalikan waktu. |
| Pengacakan | Urutan soal pilihan ganda dan urutan opsi diacak per NIM. |
| Anti-salin | Seleksi teks, klik kanan, Ctrl+C/X/A/P/S/U, dan cetak dinonaktifkan pada soal. |
| Anti-tempel | Paste, drag-drop, dan teks yang masuk sekaligus lebih dari 40 karakter ditolak pada kolom esai. |
| Pelanggaran | Pindah tab, meninggalkan jendela, keluar layar penuh, mencoba menyalin/menempel, dan PrintScreen dicatat beserta jamnya. |
| Tanda air | Nama dan NIM peserta tampil samar di seluruh layar untuk melacak tangkapan layar yang beredar. |
| Pengiriman | Otomatis saat waktu habis. Satu NIM hanya dapat mengirim satu kali; gagal kirim dicoba ulang dan jawaban tetap tersimpan di perangkat. |
| Penilaian | PG dinilai otomatis. Dosen mengisi kolom `Nilai E1`–`Nilai E5`; Total Esai dan Nilai Akhir terhitung dengan rumus. |

Proteksi di peramban bersifat pencegah, bukan jaminan mutlak: peserta yang membuka kode sumber atau memotret layar dengan ponsel lain tetap tidak dapat dicegah sepenuhnya. Pengawasan ruang tetap diperlukan.
