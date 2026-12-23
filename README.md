<div align="center">

<img src="./nexcode.svg" alt="NexCode Liquid Glass Logo" width="84" height="84" />

# NexCode

**Agentic IDE & Dynamic Island lintas platform — ringan, mandiri, dan siap pakai.**

[![Rilis Terbaru](https://img.shields.io/github/v/release/snzynx/nexcode-releases?label=Release&color=0ea5e9&style=flat-square)](https://github.com/snzynx/nexcode-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20Android-181b21?style=flat-square)](https://github.com/snzynx/nexcode-releases/releases/latest)
[![Website](https://img.shields.io/badge/Web-code.nexsnzy.com-111827?style=flat-square)](https://code.nexsnzy.com/)
[![Source](https://img.shields.io/badge/Source-Private-334155?style=flat-square)](#arsitektur-rilis--keamanan)

[Website & Showcase](https://code.nexsnzy.com/) · [Unduh Rilis Terbaru](https://github.com/snzynx/nexcode-releases/releases/latest) · [Semua Versi](https://github.com/snzynx/nexcode-releases/releases) · [Checksum SHA-256](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/SHA256SUMS.txt)

</div>

---

Repositori publik resmi ini khusus mendistribusikan **biner rilis siap pakai**, manifest **auto-update**, serta halaman showcase **[code.nexsnzy.com](https://code.nexsnzy.com/)** untuk **NexCode**. Kode sumber utama tetap disimpan terpisah secara privat.

<p align="center">
  <img src="./screenshots/hero-workspace.png" alt="Tampilan utama NexCode Workspace" width="100%" />
</p>

## Unduhan Terbaru (`v0.7.1`)

| Platform | Paket | Ukuran | Tautan |
| :--- | :--- | ---: | :--- |
| **Arch Linux** (`x86_64`) | `nexcode-0.7.1-1-x86_64.pkg.tar.zst` | 3.2 MB | [Unduh Paket Arch](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/nexcode-0.7.1-1-x86_64.pkg.tar.zst) |
| **Linux Portable** (`x86_64`) | `nexcode-0.7.1-linux-x86_64.tar.gz` | 3.2 MB | [Unduh Portable](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/nexcode-0.7.1-linux-x86_64.tar.gz) |
| **Windows** (`x64`) | `nexcode-0.7.1-win-x64.zip` | 3.6 MB | [Unduh Windows ZIP](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/nexcode-0.7.1-win-x64.zip) |
| **Android** (`11+`) | `nexcode-0.7.1-android.apk` | 48.4 MB | [Unduh APK](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/nexcode-0.7.1-android.apk) |
| **Integritas** | `SHA256SUMS.txt` | 5.7 KB | [Unduh Checksum](https://github.com/snzynx/nexcode-releases/releases/download/v0.7.1/SHA256SUMS.txt) |

Untuk selalu mengambil versi terbaru (termasuk setelah pembaruan berikutnya), kunjungi [releases/latest](https://github.com/snzynx/nexcode-releases/releases/latest).

## Panduan Instalasi

### Arch Linux (`.pkg.tar.zst`)

```bash
sudo pacman -U nexcode-0.7.1-1-x86_64.pkg.tar.zst
```

Setelah terpasang, jalankan `nexcode` dari terminal atau menu aplikasi desktop Anda.

### Linux Portable (`.tar.gz`)

```bash
tar -xzf nexcode-0.7.1-linux-x86_64.tar.gz
cd nexcode-0.7.1-linux-x86_64
./nexcode
```

### Windows x64 (`.zip`)

**Kebutuhan:** Windows 10/11 (64-bit), [Node.js 20+](https://nodejs.org/), dan Microsoft Edge (bawaan Windows) atau Google Chrome.

1. Ekstrak `nexcode-0.7.1-win-x64.zip` ke folder pilihan (mis. `C:\Tools\NexCode`).
2. Jalankan **`NexCode.exe`** langsung untuk membuka jendela desktop tanpa popup CMD (atau `NexCode.cmd "C:\path\ke\proyek"`).
3. *(Opsional)* Untuk membuat shortcut Desktop & Start Menu, klik kanan **`Install-NexCode.ps1`** → *Run with PowerShell*:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\Install-NexCode.ps1
   ```
   - Runtime disimpan di `%LOCALAPPDATA%\NexCode\app`
   - Data pengguna disimpan terpisah di `%LOCALAPPDATA%\NexCode\data` agar aman saat pembaruan atau reset data.

### Android (`.apk`)

**Kebutuhan:** Android 11+.

1. Unduh dan pasang `nexcode-0.7.1-android.apk` (izinkan *Install unknown apps* bila diminta).
2. NexCode Android **berjalan mandiri** sebagai IDE lengkap tanpa harus terhubung ke PC.
3. *(Opsional)* Buka **Setelan → Notch Island** untuk:
   - Mengaktifkan izin *Display over other apps* agar **Dynamic Island / Notch** melayang di atas aplikasi lain.
   - Memindai QR Code dari NexCode PC (Wi-Fi / LAN yang sama) untuk menyetujui *diff*, chat cepat, kontrol agent, Git commit, dan media dari Notch.

## Sorotan Fitur

- **Multi-Platform IDE Mandiri:** Antarmuka, Code Editor (syntax theme terkurasi & file tree), Terminal terintegrasi, dan Preview berjalan penuh di Linux, Windows, maupun Android.
- **Multi-Provider AI & OAuth Browser:** Hubungkan provider API maupun login OAuth langsung lewat browser eksternal dengan callback otomatis kembali ke aplikasi, lengkap dengan Model Combo dan pemantauan anggaran sesi.
- **Dynamic Island / Notch Kustom Lintas OS:** Gaya **Docked Notch** (dengan *concave ears*) maupun **Floating Island**, tampilan tertutup yang bisa diatur (Maskot / Jam / Agent / Musik / Minimal), slider ukuran & posisi real-time, auto-tutup dengan garis progres, auto-buka saat ada *diff* atau error, dan pratinjau langsung di Setelan.
- **Liquid-Glass Music Player & Auto-Detect Lirik:** Mendukung berbagai player lintas OS (Linux MPRIS2: `.desktop`, Flatpak, Snap, AppImage, biner `PATH` seperti Spotify, YouTube Music/Pear, Liner, Cider, VLC, mpv, SoundCloud, TIDAL, Deezer, Firefox/Chrome/Brave/Zen; serta Windows SMTC) dengan deteksi lirik otomatis bertahap (`.lrc` lokal → LRCLIB → `lyrics.ovh`).
- **Lirik Sinkron Karaoke:** Highlight per kata mengikuti satu *playback clock* yang monotonik — telemetri basi ditolak sehingga highlight tidak pernah mundur atau melompat, plus kontrol **±50 ms** untuk menyelaraskan lirik dengan iringan musik.
- **Plugins, MCP & Skills:** Dukungan ekstensi, server MCP, skill kustom & auto-learning, serta kartu visualizer real-time (cuaca, jam, penjadwal cron).
- **Auto-Update Terintegrasi:** Aplikasi secara otomatis memeriksa rilis terbaru dari `snzynx/nexcode-releases` di seluruh platform (Linux, Windows, Android).

## Tangkapan Layar

| Dynamic Island & Kustomisasi | Editor Kode & Tema |
| :---: | :---: |
| <img src="./screenshots/dynamic-island-settings.png" alt="Pengaturan Dynamic Island" width="100%" /> | <img src="./screenshots/code-editor-themes.png" alt="Code Editor dan tema sintaks" width="100%" /> |
| **Multi-Provider & OAuth Hub** | **Plugins, MCP & Skills** |
| <img src="./screenshots/providers-hub.jpg" alt="Hub Provider AI dan OAuth" width="100%" /> | <img src="./screenshots/plugins-mcp-skills.png" alt="Plugins, MCP, dan Skills" width="100%" /> |
| **Konteks & Anggaran Sesi** | **Terminal & Wallpaper** |
| <img src="./screenshots/context-and-usage.png" alt="Inspektor konteks dan anggaran" width="100%" /> | <img src="./screenshots/terminal-and-wallpapers.jpg" alt="Terminal dan wallpaper" width="100%" /> |

## Verifikasi Integritas (`SHA256SUMS.txt`)

**Linux / macOS:**

```bash
sha256sum -c SHA256SUMS.txt
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\nexcode-0.7.1-win-x64.zip -Algorithm SHA256
```

Checksum resmi `v0.7.1`:

```text
bf386dad614f0b98dcc42501bbac1c166452d5c165fb6d405cfcd44c91ab4a7b  nexcode-0.7.1-1-x86_64.pkg.tar.zst
ce0efa049104da63e18da58eb21cb7e6c5b13d775b5209f960eef37c9076b2ca  nexcode-0.7.1-linux-x86_64.tar.gz
72c6cd20b8a920e340bfefec9a4c9abd162f5c9ed649d8cff2f4d818869564d2  nexcode-0.7.1-win-x64.zip
d543ef097041c73cb604f7dcd8a4acd501f5911352e4a05ff2498c4f98c8032e  nexcode-0.7.1-android.apk
```

## Ringkasan Perubahan Terbaru

### `v0.7.1`

**Keamanan**

- Guard API lokal: permintaan dengan `Host` non-loopback (DNS rebinding) dan mutasi lintas-situs (`Origin` / `Sec-Fetch-Site`) kini ditolak, tanpa mengganggu klien native.
- Resolusi path kini *separator-aware* — `/api/preview` dan `/api/preview-files/*` tidak lagi bisa keluar dari direktori workspace.
- Pemeriksaan berkas art musik memakai containment yang benar (sebelumnya rentan prefiks direktori seperti `/tmp-evil`).

**Performa & Stabilitas**

- Payload `/api/sessions` dibatasi dan riwayat sesi lama dimuat *lazy* saat dibuka — memori renderer tidak lagi membengkak saat start.
- Siaran SSE agent tidak lagi mengirim ulang seluruh jawaban; hanya delta teks yang dikirim.
- Browser headless untuk `web_browse` dibatasi konkurensi dan dihentikan segera, plus cache DOM.
- Riwayat run dan cache aset/undo di Android dibatasi berbasis byte untuk menekan penggunaan heap.

**Perbaikan Bug**

- Jawaban agent yang terpotong kini dipulihkan dan diberi peringatan eksplisit alih-alih berakhir diam-diam.
- Highlight lirik tidak lagi maju-mundur atau terskip: satu clock bersama, telemetri basi ditolak, dan kontrol penyelarasan ±50 ms.
- Kartu diff di Notch diperbesar dan chip file didesain ulang sebagai pill yang terbaca (tidak lagi terpotong).
- Tray pemilih player musik tidak lagi memotong label "App Terpasang" dan kontrolnya diperbesar untuk layar sentuh.

**Fitur Baru**

- Anotasi komentar pada gambar dan endpoint `/api/files/raw` untuk pratinjau berkas.
- Penjadwalan **AI task** (cron) yang menjalankan prompt dengan tools & web search lalu mengirim jawabannya ke chat.
- Banner preview link 1200×630 berlogo NexCode dengan metadata Open Graph/Twitter lengkap.

### `v0.6.0`

- Redesign dan unslop UI Android (`antislop-ui` & `antislop-layoutmobile`): menghapus jarak kosong ganda di bagian bawah layar (`~150px` → `4px` di atas floating dock), auto-hide dock saat keyboard aktif, serta sinkronisasi warna status bar & navigation bar mengikuti tema Dark/Light.
- Input area (composer) mobile dirapikan dengan tombol kirim `36×36px` yang selalu terlihat dan sejajar penuh dengan lebar dock.
- Dynamic Island / Notch Android kini sepenuhnya dapat dikustomisasi secara real-time dari **Setelan → Notch Island** lengkap dengan *Live Hardware Preview* (Docked Notch dengan *concave ears* / Floating Island, konten saat tertutup, ukuran minimize & maximize, posisi X/Y, radius, opasitas, auto-tutup, border, maskot, haptik, dan auto-buka diff).
- Perbaikan tampilan Setelan mobile (tombol `×` terkunci di bar tab atas, daftar file penyimpanan 1 kolom utuh tanpa terpotong, penataan responsif kartu anggaran & reset data, serta perbaikan label jumlah tugas aktif daemon).

### `v0.5.0`

- Restyling Liquid-Glass Music Player pada Dynamic Island dengan tray pemilih player dua bagian (`Sedang Aktif` + `App Terpasang`), scrubber gradien, dan *inline live lyric ticker*.
- Dukungan multi-player lintas OS (`.desktop`, Flatpak, Snap, AppImage, `PATH`, browser MPRIS2, dan Windows SMTC) serta engine auto-detect lirik multi-tahap (`.lrc` lokal, LRCLIB, `lyrics.ovh`).

Catatan rilis versi sebelumnya tersedia di halaman [Releases](https://github.com/snzynx/nexcode-releases/releases).

## Troubleshooting

- **Pairing QR Android ke PC gagal terhubung:** pastikan kedua perangkat berada di jaringan Wi-Fi/LAN yang sama. Pada Linux dengan UFW, izinkan port remote yang ditampilkan di NexCode PC (default `47821`):
  ```bash
  sudo ufw allow 47821/tcp
  ```
- **Dynamic Island tidak muncul di Android:** aktifkan izin *Display over other apps* pada **Setelan → Notch Island**.
- **Peringatan Windows SmartScreen:** klik *More info* → *Run anyway* karena biner belum menggunakan sertifikat *code-signing* komersial.
- **APK Android ditolak saat dipasang:** hapus versi lama terlebih dahulu bila tanda tangan berubah, lalu pasang ulang `nexcode-0.7.1-android.apk`.
- **Auto-update tidak menemukan versi baru:** pastikan rilis terbaru di repo ini berstatus *Latest* dan **bukan** *Pre-release* — endpoint `releases/latest` mengabaikan pre-release.

## Arsitektur Rilis & Keamanan

- Repositori ini (`snzynx/nexcode-releases`) **hanya** menyimpan artefak rilis terkompilasi, checksum SHA-256, dan berkas statis situs showcase yang dipublikasikan melalui GitHub Pages pada domain **[code.nexsnzy.com](https://code.nexsnzy.com/)**.
- Kode sumber penuh **NexCode** dikelola pada repositori privat terpisah dan tidak pernah diunggah ke repositori ini.
- Endpoint auto-update publik: `https://api.github.com/repos/snzynx/nexcode-releases/releases/latest`.
- Halaman showcase disajikan langsung dari branch `main` repositori ini (*legacy* Pages build) — perubahan situs hanya tampil setelah hasil build `site/dist` di-push ke sini.

<div align="center">
  <br />
  <sub>NexCode &mdash; By Sanzzy &middot; <a href="https://code.nexsnzy.com/">code.nexsnzy.com</a></sub>
</div>
