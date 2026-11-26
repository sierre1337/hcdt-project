# Jaga Data, Jaga Amanah

**Media edukasi digital tentang perlindungan data pribadi dan privasi digital dalam perspektif Islam.**

Website ini merupakan bagian dari proyek pembelajaran Pendidikan Agama Islam (PAI) yang mengangkat kampanye:

> **JAGA DATA. JAGA AMANAH.**  
> Kenali informasi pribadi, lindungi akses digital, dan gunakan teknologi secara bertanggung jawab.

## Tentang Proyek

`Jaga Data, Jaga Amanah` adalah website edukasi satu halaman (*single-page website*) yang dirancang untuk meningkatkan kesadaran mahasiswa mengenai pentingnya menjaga data pribadi di ruang digital.

Materi menghubungkan kebiasaan keamanan digital dengan nilai amanah dan penghormatan terhadap privasi dalam Islam. Website dapat diakses melalui desktop maupun perangkat seluler dan digunakan sebagai tujuan QR Code pada poster edukasi kelompok.

## Fitur

- **Desain responsif** — tata letak menyesuaikan ukuran layar desktop, tablet, dan ponsel.
- **Navigasi mobile** — menu navigasi yang disesuaikan untuk perangkat berlayar kecil.
- **Reading progress** — indikator kemajuan saat pengunjung menggulir halaman.
- **Checklist interaktif** — pengunjung dapat menandai empat pemeriksaan keamanan digital dan melihat progresnya.
- **Kuis singkat** — skenario interaktif tentang permintaan kode OTP, dilengkapi umpan balik jawaban.
- **Aksesibilitas dasar** — label kontrol, status yang diumumkan ke teknologi bantu, tautan lewati navigasi, dan dukungan preferensi reduced motion.
- **Referensi eksternal** — tautan ke sumber literasi digital dan regulasi perlindungan data pribadi.

## Materi Edukasi

1. **Mengenali data pribadi**  
   Identitas dan dokumen, informasi akun dan kode rahasia, serta lokasi dan kebiasaan digital.

2. **Perlindungan data dalam perspektif Islam**  
   - QS. An-Nisa' [4]: 58 — menunaikan amanah.
   - QS. Al-Hujurat [49]: 12 — menghindari tajassus dan menghormati privasi.

3. **Lima kebiasaan keamanan digital**  
   - Membuat password yang kuat dan unik.
   - Merahasiakan OTP, PIN, dan kode pemulihan.
   - Mengaktifkan autentikasi dua faktor (2FA).
   - Memeriksa pengirim dan alamat tautan sebelum mengeklik.
   - Membagikan data seperlunya kepada pihak yang jelas dan tepercaya.

4. **Checklist keamanan digital**  
   Pemeriksaan singkat sebelum mengeklik tautan, mengirim dokumen, atau mengunggah informasi.

5. **Kuis interaktif**  
   Latihan mengenali respons yang aman ketika seseorang meminta kode OTP.

6. **Sumber bacaan**  
   Materi lanjutan dari Komdigi, Siberkreasi, dan basis data peraturan BPK.

## Teknologi

- HTML5 untuk struktur halaman.
- CSS3 untuk desain, tata letak, animasi, dan responsivitas.
- Vanilla JavaScript untuk interaksi halaman.
- Tidak menggunakan framework, library eksternal, database, maupun backend.
- Tidak memerlukan proses instalasi dependency atau build.

## Struktur Repository

```text
jaga-data-amanah/
├── index.html
└── README.md
```

`index.html` merupakan halaman utama website dan `README.md` berisi dokumentasi proyek.

## Menjalankan Secara Lokal

1. Clone atau unduh repository ini.
2. Buka folder proyek.
3. Buka file `index.html` menggunakan browser modern.

Website dapat dijalankan langsung tanpa server lokal karena seluruh struktur, styling, dan script berada dalam satu file HTML.

## Deployment dengan GitHub Pages

1. Buat repository GitHub dan unggah `index.html` serta `README.md` ke direktori utama (*root*).
2. Buka **Settings → Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/(root)`.
5. Klik **Save** dan tunggu proses deployment selesai.
6. Setelah aktif, website dapat diakses melalui alamat:

   `https://USERNAME.github.io/NAMA-REPOSITORY/`

Ganti `USERNAME` dan `NAMA-REPOSITORY` sesuai repository yang digunakan.

## Penggunaan QR Code

Setelah website berhasil dipublikasikan:

1. Salin URL publik GitHub Pages.
2. Buat QR Code menggunakan URL tersebut.
3. Pindai QR Code menggunakan beberapa perangkat seluler.
4. Pastikan halaman dapat dibuka, navigasi berfungsi, checklist dan kuis interaktif berjalan, serta tautan referensi dapat diakses.
5. Gunakan QR Code yang telah diuji pada poster edukasi.

**Penting:** gunakan URL publik website, bukan alamat file lokal seperti `file:///.../index.html`.

## Referensi

- [Komdigi — Kenali Pencurian Data Pribadi](https://jdih.komdigi.go.id/infografis/view/21)
- [Siberkreasi — Modul Literasi Digital](https://gnld.siberkreasi.id/modul/)
- [Komdigi — Lindungi Data Pribadimu, Jaga Privasimu](https://bpt.komdigi.go.id/Publikasi/detail/lindungi-data-pribadimu-jaga-privasimu)
- [UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)

Tautan eksternal disediakan untuk membantu pembaca mempelajari materi lebih lanjut. Ketersediaan dan isi halaman eksternal mengikuti pengelola masing-masing situs.

## Tim Pengembang

- Alfin Cahya Putra Wibowo
- Ahmad Nur Ihsan
- Muhammad Gunawan

**Universitas Pamulang**  
Program Studi Teknik Informatika — S-1  
Proyek Pendidikan Agama Islam (PAI)

## Batasan Penggunaan

Website ini merupakan media edukasi dan pengantar literasi digital. Kontennya tidak dimaksudkan sebagai nasihat hukum, konsultasi keamanan siber profesional, atau pengganti kebijakan keamanan dari penyedia layanan digital.

## Lisensi

Repository ini belum menetapkan lisensi perangkat lunak. Hak penggunaan, modifikasi, dan distribusi ulang mengikuti ketentuan pemilik proyek sampai file lisensi resmi ditambahkan.
