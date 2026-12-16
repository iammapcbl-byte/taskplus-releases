# Task+ (TaskPlus)

Aplikasi task untuk tim **Company**: daftar kerja bersama, task pribadi, widget di home screen Android, sinkron ke Google Calendar, dan modul Keuangan (Dompet Bulanan). Repo ini berisi **file APK Android** untuk setiap rilis. Kode sumber tidak disimpan di sini.

| | |
|---|---|
| Rilis terbaru | **v2.21** (13 Des 2026) |
| Unduh | [TaskPlus-Widget-v2.21.apk](https://github.com/iammapcbl-byte/taskplus-releases/releases/download/v2.21/TaskPlus-Widget-v2.21.apk) (±9 MB) |
| Semua rilis | [Releases](https://github.com/iammapcbl-byte/taskplus-releases/releases) |
| Versi web | https://toodofsp.web.app |
| Syarat Android | Android 8.0 (API 26) atau lebih baru |
| Package | `com.fsp.taskplus.widget` |

> Akses Task+ dibatasi untuk anggota Company. Akun baru harus **disetujui owner** sebelum bisa memakai aplikasi.

---

## Daftar isi

1. [Instalasi](#1-instalasi)
2. [Memperbarui aplikasi](#2-memperbarui-aplikasi)
3. [Daftar dan login](#3-daftar-dan-login)
4. [Mengenal halaman aplikasi](#4-mengenal-halaman-aplikasi)
5. [Membuat dan mengelola task](#5-membuat-dan-mengelola-task)
6. [Input suara, task berulang, dan pengingat](#6-input-suara-task-berulang-dan-pengingat)
7. [Saran AI di form task](#7-saran-ai-di-form-task)
8. [Widget home screen](#8-widget-home-screen)
9. [Google Calendar](#9-google-calendar)
10. [Keuangan (Dompet Bulanan)](#10-keuangan-dompet-bulanan)
11. [Bekerja offline](#11-bekerja-offline)
12. [Versi web, PWA, dan Windows](#12-versi-web-pwa-dan-windows)
13. [Riwayat rilis](#13-riwayat-rilis)
14. [Pertanyaan umum dan pemecahan masalah](#14-pertanyaan-umum-dan-pemecahan-masalah)

---

## 1. Instalasi

1. Di HP Android, buka halaman [Releases](https://github.com/iammapcbl-byte/taskplus-releases/releases) dan unduh file `TaskPlus-Widget-vX.XX.apk` pada rilis terbaru.
2. Buka file yang sudah diunduh. Jika Android menolak, izinkan **Instal dari sumber ini** untuk browser atau aplikasi File yang Anda pakai, lalu ulangi.
3. Ketuk **Instal**, tunggu selesai, lalu buka **Task+**.
4. Lanjut ke [Daftar dan login](#3-daftar-dan-login).

**Opsional: verifikasi file.** Bandingkan SHA-256 file yang diunduh dengan nilai di halaman rilis (GitHub menampilkannya di samping nama file). Untuk v2.21:

```
bad9602a0539d3ad513c279b6415d5ab7a9e0164e4f5b1935d0c6ba942f21208
```

Windows PowerShell: `Get-FileHash .\TaskPlus-Widget-v2.21.apk -Algorithm SHA256`

> APK ini dibagikan langsung (sideload), bukan lewat Play Store. Android dapat menampilkan peringatan standar untuk aplikasi di luar Play Store.

## 2. Memperbarui aplikasi

- **Dari dalam aplikasi** (sejak v2.13): aplikasi dapat memberi tahu dan memperbarui dirinya sendiri dari rilis di repo ini.
- **Manual:** unduh APK versi terbaru dan pasang **di atas** versi lama. **Jangan uninstall**; semua rilis memakai kunci tanda tangan yang sama sehingga data, login, dan widget tetap aman.
- Setelah update, buka aplikasi sekali. Jika widget tampak lama, ketuk tombol refresh pada widget.

## 3. Daftar dan login

**Akun baru**

1. Buka Task+ lalu ketuk **Buat akun baru**.
2. Isi **Nama lengkap**, **Username**, dan **Password** (minimal 6 karakter), lalu ketuk **Daftar & ajukan akses**.
3. Aplikasi menampilkan *Menunggu persetujuan admin*. Beri tahu owner agar membuka halaman **People** dan memilih **Setujui**. Halaman akan terbuka otomatis setelah disetujui.

**Login**

- Cukup ketik **username** (tanpa `@` dan tanpa domain). Alamat email lama yang lengkap masih bisa dipakai.
- Username: 3-64 karakter, huruf/angka, boleh memuat `.` `_` `-`.
- Login di aplikasi Android dan di browser **terpisah**; masuk di satu tempat tidak otomatis masuk di tempat lain.

**Keluar** (menu ⋮ → *Keluar*) menghapus data task dan isi widget dari HP. Login akun lain hanya menampilkan task akun tersebut.

## 4. Mengenal halaman aplikasi

Navigasi bawah (di tablet atau layar lebar: navigasi samping) berisi lima halaman:

| Halaman | Isi |
|---|---|
| **Today** | Task aktif yang ditugaskan ke Anda: yang jatuh tempo hari ini di atas, lalu urut tenggat. Ada bagian *Terlambat*. |
| **All Tasks** (*Tugas*) | Semua task Tim, ditambah task Pribadi yang Anda buat atau ditugaskan ke Anda. Tenggat terdekat dulu, tanpa tanggal di bawah. Ada pencarian. |
| **Completed** (*Selesai*) | Task selesai, yang terbaru di atas. Bisa **dibuka kembali**. Task tidak dihapus. |
| **People** (*Tim*) | Daftar anggota dan perannya. Owner bisa menyetujui/menolak pendaftar dan mengeluarkan anggota (dengan konfirmasi). |
| **Kalender** | Kalender bulanan dengan agenda tenggat pada tanggal terpilih. |

Menu **⋮** di pojok atas:

- **Google Calendar** – hubungkan atau lihat status akun Google.
- **Pasang widget** – pasang widget ke home screen.
- **Refresh data** – paksa ambil data terbaru.
- **Info sinkronisasi** – versi aplikasi dan waktu sinkron terakhir.
- **Keuangan (Dompet Bulanan)** – buka modul keuangan.
- **Keluar**.

> Semua tanggal dan jam memakai **WIB (Asia/Jakarta)**, apa pun zona waktu HP Anda.

## 5. Membuat dan mengelola task

Ketuk tombol tambah di aplikasi, atau **+ Tambah** di widget, untuk membuka form *Mau beresin apa?*.

| Kolom | Keterangan |
|---|---|
| **Judul task** | Wajib, maksimal 200 karakter. |
| **Siapa yang mengerjakan? (PIC)** | Pilih anggota aktif. Bawaan: diri sendiri. |
| **Akses task** | **Pribadi** (hanya pembuat dan PIC, **bawaan sejak v2.9**) atau **Tim** (semua anggota Company). Hanya pembuat yang bisa mengubahnya. |
| **Jadwalkan tugas** | Aktifkan untuk memilih tanggal (**Hari ini** / **Besok** / pilih tanggal) dan jam. Bawaan 10.00 WIB. Task terjadwal otomatis masuk Google Calendar. Tanpa jadwal = task tanpa tenggat. |
| **Catatan** | Opsional, maksimal 5.000 karakter. |

Ketuk **Simpan** untuk menyimpan, **Nanti** untuk menutup. Form baru juga mengingat draf Anda jika tertutup tidak sengaja (di versi web, draf dipulihkan per akun di tab yang sama).

**Menyelesaikan task:** ketuk tanda centang pada baris task (atau di widget). Task pindah ke *Completed*; ketuk **Buka kembali** untuk mengaktifkannya lagi.

**Mengedit:** ketuk task, ubah, lalu **Simpan**. Jika task sudah diubah orang lain di waktu yang sama, aplikasi meminta Anda membuka versi terbaru agar tidak menimpa perubahan.

**Tentang akses.** Task Pribadi tidak terlihat anggota lain, tetapi ini kontrol akses, bukan enkripsi ujung ke ujung. Jangan simpan rahasia sangat sensitif (misalnya password) di judul atau catatan.

## 6. Input suara, task berulang, dan pengingat

Fitur-fitur ini hadir bertahap sejak v2.13 (lihat [riwayat rilis](#13-riwayat-rilis)):

- **Input suara** (v2.15): ucapkan task, aplikasi mengubahnya menjadi task dengan **parser lokal** (judul dan waktu dikenali dari kalimat). Sejak v2.16, pengenalan suara dapat memakai **OpenAI** untuk hasil yang lebih akurat; sejak v2.17 layar merekam menampilkan **gelombang suara**.
- **Task berulang**: task dapat diulang secara berkala.
- **Pengingat per task**: tiap task bisa punya pengingat sendiri.
- **Notifikasi tenggat** (v2.13): pengingat saat tenggat mendekat.

> Mode OpenAI dan fitur AI lainnya memakai satu **API key OpenAI** yang sama. Input suara dengan parser lokal (v2.15) tidak bergantung pada layanan OpenAI.

## 7. Saran AI di form task

Sejak v2.18, form task dapat memberi **saran jadwal** dan **next action** untuk task yang sedang Anda tulis. Fitur ini memakai API key OpenAI yang sama dengan input suara. Saran hanya usulan; Anda tetap memutuskan apa yang disimpan.

## 8. Widget home screen

**Memasang:** ketuk lama area kosong di home screen → **Widget** → **Task+ Widget**, atau gunakan menu ⋮ → **Pasang widget**.

**Isi widget**

- Semua task terbuka yang PIC-nya akun Anda (termasuk Pribadi, mendatang, dan tanpa jadwal), diurutkan: **hari ini → terlambat → mendatang → tanpa jadwal**. Dalam tiap kelompok, tenggat terdekat dulu.
- Tiap baris menampilkan judul dan tanggal/jam WIB jika dijadwalkan.
- Jumlah baris menyesuaikan ukuran widget; ketuk judul atau tautan lainnya untuk membuka daftar lengkap.

**Tombol di widget**

| Tombol | Fungsi |
|---|---|
| ✓ | Tandai selesai. Task langsung hilang dari widget dan status berubah menjadi *Menyimpan selesai…*. Jika server menolak, widget kembali ke kondisi terbaru. |
| **+ Tambah** | Buka form task baru. |
| Refresh | Sinkron sekarang, tidak menunggu jadwal. |

**Ukuran:** tekan lama widget lalu tarik untuk resize, minimum sekitar 140×80 dp. Pada ukuran sangat kecil hanya header, tambah, refresh, dan status yang tampil. Jika launcher masih memakai batas ukuran lama, hapus widget lalu pasang ulang (tanpa uninstall aplikasi).

**Sinkronisasi widget**

- Saat aplikasi terbuka, widget ikut diperbarui seketika.
- Saat aplikasi tertutup, widget diperbarui sekitar **setiap 1 jam**, hanya saat layar menyala dan HP tidak terkunci. Android dapat menunda (mode hemat baterai, Doze, pembatasan pabrikan HP).
- Untuk data terbaru kapan saja, ketuk **refresh** di widget.

## 9. Google Calendar

Task yang dijadwalkan dapat dikirim ke **kalender utama** akun Google Anda.

**Menghubungkan**

1. Menu ⋮ → **Google Calendar**, lalu pilih akun Google.
2. Setujui izin kalender pada layar persetujuan Google.
3. Simpan task dengan **Jadwalkan tugas** aktif. Event dibuat otomatis: durasi 30 menit, dengan popup pengingat tepat saat mulai.

**Hal yang perlu diketahui**

- Hanya task **terjadwal** yang dikirim. Task tanpa jadwal tidak menyentuh Google Calendar.
- Jika izin dibatalkan atau Google gagal, **task tetap tersimpan**; gunakan **Coba sinkronkan lagi**.
- Mengubah jadwal memperbarui event yang sama. Menyelesaikan task atau mematikan jadwal **tidak menghapus** event lama; hapus lewat dialog kalender (*Hapus event Google*).
- Di versi web, dialog kalender juga mengatur pengingat (10 menit, 30 menit, 1 jam, atau 1 hari sebelumnya, popup atau email) dan pengulangan (harian atau mingguan, 2-365 kali). Perubahan seri berulang berlaku untuk seluruh rangkaian.
- Sinkronisasi satu arah: perubahan di Google Calendar tidak mengubah task.
- Token Google hanya disimpan di memori dan dihapus saat logout atau akses berubah.

> **Penting:** koneksi Google Calendar saat ini berstatus *Testing* di Google. Hanya akun Google yang didaftarkan sebagai penguji yang bisa menghubungkan kalender. Minta owner menambahkan akun Google Anda sebagai penguji jika muncul pesan akses ditolak.

## 10. Keuangan (Dompet Bulanan)

Sejak v2.21: modul pencatatan keuangan pribadi bulanan. Buka lewat menu ⋮ → **Keuangan (Dompet Bulanan)**.

- **Impor PDF** mutasi/rekening koran apa adanya setiap bulan.
- **Usulan kategori dengan AI** untuk tiap transaksi (memakai API key OpenAI yang sama dengan input suara); Anda dapat memeriksa dan mengubahnya.
- **Sinkron privat** ke akun Task+ Anda: data keuangan tidak dibagikan ke anggota lain.
- **Saldo tidak ditampilkan** di aplikasi.
- Hasil dapat disimpan sebagai file lewat pemilih file Android.
- Di versi web tersedia halaman **Keuangan** (hanya lihat).

## 11. Bekerja offline

- Sejak v2.13 aplikasi mendukung **task offline**. Pastikan HP kembali online agar perubahan tersinkron, lalu cek hasilnya di web atau widget.
- Data terakhir tetap tampil saat offline, lengkap dengan waktu sinkron terakhir.
- Perubahan yang butuh konfirmasi server (misalnya persetujuan anggota atau sinkron kalender) memerlukan internet.
- Setelah dibuka dari kondisi tertutup total, aplikasi tetap perlu internet sekali untuk memverifikasi keanggotaan.
- Jika akses Anda dicabut saat HP offline, perubahan baru diketahui setelah online kembali.

## 12. Versi web, PWA, dan Windows

**Web / PWA** - https://toodofsp.web.app

- Login dengan akun yang sama (sesi terpisah dari aplikasi Android).
- Di Chrome/Edge, pasang sebagai aplikasi lewat menu *Instal*. Layanan menyimpan aset statis saja; data tetap butuh internet. Saat ada pembaruan, muncul prompt.
- Pintasan: **Ctrl/⌘ + Enter** menyimpan form task.
- Perubahan dari perangkat lain tampil otomatis tanpa reload.

**Windows**

- Task+ berjalan sebagai jendela mini yang selalu di atas, di pojok kanan bawah, dan mengingat ukuran serta posisi terakhir (minimum 240×240 px).
- Edge-app: jalankan `Install-TaskPlus.cmd` dari paket Windows untuk membuat shortcut Desktop/Start Menu (termasuk *Tambah task*) dan startup.
- Koneksi Google Calendar di jendela embedded belum didukung; gunakan versi web di browser untuk itu.

## 13. Riwayat rilis

| Versi | Tanggal | Perubahan utama |
|---|---|---|
| **2.21** | 13 Des 2026 | Modul Keuangan (Dompet Bulanan): impor PDF, usulan kategori AI, sinkron privat, saldo tidak ditampilkan. Halaman Keuangan (hanya lihat) di web. |
| **2.18** | 10 Des 2026 | Saran AI di form task: jadwal dan next action. |
| **2.17** | 10 Des 2026 | Tampilan merekam baru (gelombang suara), input suara via OpenAI, task berulang, pengingat per task. |
| **2.16** | 10 Des 2026 | Input suara via OpenAI, parser lokal, task berulang, pengingat per task, task offline, update dari dalam app. |
| **2.15** | 10 Des 2026 | Input suara (parser lokal), task berulang, pengingat per task, task offline, update dari dalam app. |
| **2.13** | 10 Des 2026 | Task offline, notifikasi tenggat, update dari dalam app. |

Rilis sebelum 2.13 (v2.3 - v2.9) memperkenalkan, antara lain: login username, akses Tim/Pribadi, aplikasi native lima halaman, Google Calendar, widget yang dapat di-resize hingga 140×80 dp, widget berisi semua task, centang cepat di widget, dan akses Pribadi sebagai bawaan.

## 14. Pertanyaan umum dan pemecahan masalah

**Aplikasi tidak bisa dipasang / "App not installed".**
Pastikan izin *Instal dari sumber ini* aktif. Jika sebelumnya memasang APK dengan tanda tangan berbeda (bukan dari repo ini), uninstall dulu lalu pasang ulang; data tersimpan di akun, bukan di HP.

**Login gagal.**
Periksa username dan password, lalu pastikan HP online. Jika baru mendaftar, akun belum bisa dipakai sebelum owner menyetujui di halaman **People**.

**Muncul "Akses Company belum aktif".**
Akun Anda belum disetujui atau akses telah dicabut. Hubungi owner.

**Widget kosong atau tidak berubah.**
Buka aplikasi sekali, lalu ketuk refresh di widget. Cek Info sinkronisasi (menu ⋮) untuk waktu sinkron terakhir. Jika HP agresif menghemat baterai, izinkan Task+ berjalan di latar belakang tanpa pembatasan. Jika masih kosong, hapus widget lalu pasang ulang.

**Widget tidak bisa diperkecil.**
Hapus lalu pasang ulang widget agar launcher membaca ukuran minimum terbaru.

**Jam di task berbeda dengan jam HP.**
Task+ selalu memakai WIB. Jika zona waktu HP berbeda, jam di Task+ tetap WIB. Pastikan jam HP otomatis dari jaringan.

**Google Calendar menolak akun saya.**
Aplikasi masih berstatus *Testing* di Google; hanya penguji terdaftar yang bisa terhubung. Minta owner menambahkan akun Google Anda.

**Fitur AI/suara OpenAI tidak jalan.**
Fitur ini butuh API key OpenAI yang valid dan koneksi internet. Sebagai alternatif, gunakan input suara dengan parser lokal.

**Notifikasi tenggat tidak muncul.**
Izinkan notifikasi untuk Task+ di pengaturan Android, dan jangan batasi baterainya.

**Data saya aman?**
Akses diatur Firebase (Auth + Firestore Rules): hanya anggota Company yang bisa membaca task Tim, dan task Pribadi hanya untuk pembuat dan PIC. Data tidak dienkripsi ujung ke ujung, sehingga administrator proyek secara teknis dapat melihat isi task. Data Keuangan disinkronkan secara privat ke akun masing-masing.

---

Masalah atau saran? Hubungi owner Task+ atau buka [Issue](https://github.com/iammapcbl-byte/taskplus-releases/issues) di repo ini.
