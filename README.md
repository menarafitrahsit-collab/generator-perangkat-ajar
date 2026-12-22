# Generator Perangkat Ajar

Aplikasi web Google Apps Script + Gemini untuk membuat perangkat ajar bagi semua guru:
RPP/modul ajar, soal dan kisi-kisi (pilihan ganda, pilihan ganda kompleks, uraian), LKPD, bahan ajar,
rubrik penilaian, dan media pembelajaran (slide, kuis Google Form, naskah video, dan lainnya).
Format mengikuti Pembelajaran Mendalam terintegrasi sintaks TERPADU JSIT dan strategi INTROFLEX.

## Fitur
- Konversi RPP/modul lama (.docx, .pdf, .txt, atau tautan Google Docs) ke format JSIT.
- Materi acuan opsional dan instruksi khusus untuk AI.
- Folder penyimpanan Drive terpisah untuk tiap guru, dengan pilihan subfolder per jenis dokumen.
- Riwayat dokumen dengan tombol Hapus (dipindahkan ke Sampah Drive).
- Tampilan responsif untuk HP.

## Tampilan
Tangkapan layar memakai data contoh.

| Beranda (desktop) | Soal & Kisi-kisi |
|---|---|
| ![Beranda desktop](docs/img/desktop-beranda.png) | ![Form soal](docs/img/desktop-soal.png) |

| Pengaturan penyimpanan | Beranda (HP) | Riwayat (HP) |
|---|---|---|
| ![Pengaturan](docs/img/desktop-pengaturan.png) | ![Beranda HP](docs/img/hp-beranda.png) | ![Riwayat HP](docs/img/hp-riwayat.png) |

Panduan untuk guru: [docs/PANDUAN-GURU.md](docs/PANDUAN-GURU.md).

## Situs GitHub Pages
Halaman depan situs ada di `docs/index.html`. Isinya penjelasan fitur, cara pakai, dan tombol **Buka Aplikasi** menuju web app Apps Script.

1. Buka `docs/index.html`, lalu isi `APP_URL` dengan tautan web app Anda (berakhiran `/exec`). `REPO_URL` boleh diisi alamat repo ini.
2. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pilih cabang **main** dan folder **/docs**, lalu **Save**.
3. Setelah sekitar 1 menit, situs tersedia di `https://NAMA_ANDA.github.io/generator-perangkat-ajar/`.

Aplikasi tetap berjalan di Apps Script. GitHub Pages hanya menjadi halaman depan, karena login Google guru tidak bisa dijalankan dari dalam halaman yang disematkan.

## Struktur
| Berkas | Isi |
|---|---|
| `src/Code.gs` | Alur utama, pemanggilan Gemini, pembaca dokumen, pembuat Google Docs |
| `src/Prompts.gs` | Semua prompt dan format dokumen (ubah di sini untuk menyesuaikan format sekolah) |
| `src/Media.gs` | Media pembelajaran (Slides, Form, naskah) |
| `src/Storage.gs` | Folder penyimpanan per pengguna, riwayat, hapus |
| `src/Index.html` | Antarmuka web |
| `docs/index.html` | Halaman depan situs GitHub Pages |
| `src/appsscript.example.json` | Contoh manifes (cakupan izin, layanan Drive v3, pengaturan web app) |

## Pemasangan
1. Buat proyek di [script.google.com](https://script.google.com), lalu salin semua berkas di `src/` (kecuali `appsscript.example.json`).
2. Di **Project Settings**, centang "Show appsscript.json", lalu samakan isinya dengan `appsscript.example.json`.
3. Di **Project Settings → Script Properties**, isi:
   - `GEMINI_API_KEY` (wajib): kunci dari [Google AI Studio](https://aistudio.google.com/).
   - `NAMA_SEKOLAH` (opsional): nama sekolah bawaan di formulir.
   - `GEMINI_MODEL` (opsional): mengunci satu model.
4. **Deploy → New deployment → Web app**. Pilih *Execute as: User accessing the web app*, supaya dokumen masuk ke Drive guru yang memakai, bukan ke Drive pemilik skrip.
5. Bagikan tautan web app ke guru. Setiap guru akan melihat layar izin Google saat pertama membuka.

Setelah mengubah kode, buat versi baru: **Deploy → Manage deployments → Edit → New version**.

## Keamanan
- Jangan menaruh kunci API di kode atau di repositori ini. Simpan hanya di Script Properties.
- Kuota Gemini dipakai bersama oleh semua guru.

## Lisensi
[MIT](LICENSE).

## Catatan
Hasil AI adalah draf. Guru perlu memeriksa isi, perhitungan, serta dalil sebelum dipakai.
