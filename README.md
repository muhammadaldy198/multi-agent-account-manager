# 叠号 (Multi-Agent Account Manager)

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

> **Catatan Terjemahan & Kredit**  
> Repositori ini merupakan terjemahan Bahasa Indonesia dari proyek asli **[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager/)** karena repositori aslinya belum menyediakan dukungan Bahasa Indonesia. Kredit penuh atas pengembangan aplikasi ini diberikan kepada penulis asli ([ldjx7](https://github.com/ldjx7)).

## Gabung Komunitas AI "叠号"

<p>
  <img src="public/community-qr.jpg" alt="Kode QR Grup QQ 叠号" width="220" />
  <img src="public/community-wechat-qr.jpg" alt="Kode QR Grup WeChat 叠号" width="220" />
</p>

> Laporan masalah · Permintaan adaptasi platform AI baru · Diskusi cara pakai multi-akun｜Grup QQ **`1134249277`** · Pindai QR WeChat untuk bergabung · [Grup Telegram](https://t.me/+MvesIGdQFGxiODk9)

Alat isolasi dan peralihan cepat multi-akun asisten AI lintas platform (macOS / Windows / Android / iOS) yang dibangun dengan Tauri 2. Nama aplikasi setelah dipasang adalah **叠号**.

## Layanan yang Didukung & Fitur Utama

| Layanan | Status | Keterangan |
| --- | --- | --- |
| **Muse · Meta** | Aktif | Isolasi sesi independen, kanal protokol Noise/Protobuf asli (termasuk pengiriman rich media), deteksi email, sinkronisasi detail kuota & kuota tambahan, pratinjau Space |
| **Hark** | Aktif | Isolasi sesi independen, kirim/terima protokol asli & login PKCE browser sistem tanpa salin-tempel, deteksi email, sinkronisasi batas kuota harian/bulanan |
| **Cue (`cue.im`)** | Aktif | Protokol streaming RPC + Socket.IO asli, login Google OAuth tanpa tempel, multi-peran (sinkronisasi Agent resmi + peran kustom dengan sesi independen & ikatan obrolan grup), sinkronisasi poin harian/ekstra |
| **Xiaodou (Kanal Asli Doubao)** | Aktif | Obrolan pribadi & kolaborasi grup streaming protokol asli murni, mendukung kode verifikasi nomor HP, pindai QR HP, dan Cookie — tiga cara masuk tanpa membuka web |
| **ChatGPT · Dot** | Aktif | OAuth PKCE resmi OpenAI (callback otomatis `localhost:1455`), koneksi langsung protokol `aeon` asli untuk obrolan pribadi/grup, sinkronisasi real-time batas 5 jam/mingguan & saldo Credits |
| **API Eksternal / CLI / Situs Kustom** | Obrolan pribadi/grup tersedia | API kompatibel OpenAI & CLI lokal mendukung kolaborasi grup; mendukung penambahan situs web terisolasi kustom seperti ChatGPT / Claude / Gemini |

- **Tata Letak Tiga Kolom Gaya WeChat di Desktop & Tampilan Kuota Ringkas**:
  - Bagian atas mendukung lipat/buka independen **"Navigasi"** dan **"Daftar"**, dipadukan dengan bilah kiri yang bisa diseret dan otomatis melipat saat sempit.
  - Daftar akun menyediakan **bilah progres kuota ringkas & hitung mundur reset singkat** di kiri, dan saat mouse diarahkan akan muncul kartu detail mengambang **kuota lengkap / kuota ekstra / Credits** tanpa menutupi tampilan.
  - Bilah alat atas sudah dilengkapi **"Ganti Akun Pintar"** (sekali klik pindah ke akun dengan sisa kuota terbanyak di platform yang sama), **"Urutkan Kuota"**, **"Segarkan Kuota"**, **"Ringkasan"**, dan **"+ Situs Kustom"**.
- **Isolasi Multi-Akun Tingkat Asli**: macOS dan iOS (iOS 17+) menggunakan UUID `WKWebsiteDataStore` terpisah, Windows menggunakan `UserDataFolder` WebView2 terpisah, dan Android menggunakan `MULTI_PROFILE` WebView terpisah.
- **Obrolan Pribadi Ringan Asli & Kanal Koneksi Langsung Protokol (Semua Platform)**:
  - **Muse**: Koneksi langsung percakapan & pengiriman multimedia melalui gateway GraphQL dan WebSocket terenkripsi `Noise_XX_25519_AESGCM_SHA256` + protokol Protobuf, dengan fallback otomatis ke WebView jika terbatas atau terjadi kesalahan.
  - **Hark**: Kirim/terima & ambil lampiran asli berbasis `/api/conversations/main`, `/api/sync/poll`, `/api/messages/send`; mendukung pembukaan browser sistem default untuk menyelesaikan otorisasi PKCE + Loopback OAuth otomatis dan menulis Cookie `.hark.com`.
  - **Cue (`cue.im`)**: Obrolan pribadi & grup asli plus sinkronisasi poin berbasis RPC `UserService` / `SessionService` dan kanal streaming Socket.IO, mendukung **bilah peran** di atas (sekali klik **"Sinkronkan Agent"** untuk mengambil Agent resmi dari cloud, atau klik **"+ Peran"** untuk membuat peran kustom lokal dengan riwayat independen agar tidak tercampur).
  - **Xiaodou / ChatGPT Dot**: Kanal koneksi langsung protokol asli penuh (Dot mendukung callback OAuth resmi `localhost:1455` dan sinkronisasi batas real-time `/backend-api/wham/usage`), bisa kirim/terima dan ikut obrolan grup tanpa perlu membuka halaman web terkait.
  - **Kartu Obrolan Ringan (Peralihan Satu Klik Hark / Muse)**: Aktifkan obrolan ringan asli dari ikon ⚡ di baris akun atau di "Pengaturan Akun" (percakapan langsung, persetujuan otomatis & kartu otorisasi interaktif, tautan eksternal Markdown, ekspor percakapan & pencarian teks penuh) untuk menghemat memori WebView di sisi kanan/latar belakang; beralih kembali ke tampilan web kapan saja untuk operasi web yang kompleks.
- **Font & Penskalaan Antarmuka + Pergantian Bahasa**:
  - Mendukung pemilihan **"Bahasa Antarmuka"** di pengaturan (Cina Sederhana / English / Bahasa Indonesia, berlaku langsung).
  - Mendukung **"Font & Penskalaan Antarmuka"** (`70%–150%`, tingkat umum `80% / 90% / 100% / 110% / 125%`), pratinjau real-time dan otomatis kembali jika dibatalkan, antarmuka utama dan halaman web bawaan di kanan menyesuaikan tanpa jeda; desktop juga mendukung pintasan zoom `Cmd/Ctrl + +/-/0` dan `Ctrl + roda mouse` untuk fine-tuning halaman web di kanan.
- **Pengingat Pesan & Efek Suara Notifikasi**:
  - Mendukung balasan AI via obrolan langsung protokol & obrolan grup untuk **memunculkan notifikasi sistem**, **memutar suara peringatan**, mengatur **volume suara (10%–100%)**, serta **hanya mengingatkan saat jendela di latar belakang atau bukan sesi aktif**.
  - Sudah dilengkapi **4 set suara peringatan orisinal bebas hak cipta** (**Kaca Jernih / Gelembung Ceria / Xilofon Hangat / Piano Lembut**), serta mendukung unggahan audio kustom `MP3 / WAV / M4A / OGG` (di bawah `2MB`) dengan pratinjau sekali klik.
- **Tata Letak Gaya WeChat / QQ di Seluler (iOS / Android)**:
  - Bagian bawah menyediakan navigasi tiga tab **"Pesan"**, **"Kontak"**, **"Saya"** dengan menu cepat `+` di kanan atas; "Kontak" memakai grup lipat gaya QQ (Obrolan Grup Saya / Muse / Hark / Cue / Xiaodou / Dot / Anggota API·CLI / Situs Kustom) plus pencarian instan; obrolan pribadi & grup memakai tata letak imersif layar penuh, avatar simetris kiri-kanan, dan penanda waktu terpusat tiap 5 menit/ganti hari; sinkronisasi global, pengaturan, tema, manajemen pool proxy, dan pemeriksaan pembaruan semuanya terkumpul di halaman **"Saya"**.
- **Kolaborasi Obrolan Grup Multi-Akun (Semua Platform)**:
  - Desktop mendukung campuran anggota web & protokol, sedangkan seluler (iOS / Android) ikut obrolan grup lewat koneksi langsung protokol asli & OpenAI API; mendukung **ikatan peran Cue** serta `@anggota(saluran)` untuk menghilangkan ambiguitas akun bernama sama di saluran berbeda, dan lampiran multimedia dari saluran protokol bisa langsung ditampilkan & diunduh.
  - Mendukung 3 mode kolaborasi: **Diskusi Paralel**, **Alur Tinjauan**, dan **Estafet A2A**, serta penyebutan `@anggota`, `@kanal`, dan `@semua`; pemilihan akun otomatis per kanal memilih secara cerdas berdasarkan sisa kuota dan mendukung peralihan cooldown otomatis saat gagal.
  - Mendukung fitur orkestrasi lanjutan seperti **Konteks Bersama & Skills**, **Pengaturan Peran Anggota**, **Simpan Kesimpulan Sesi**, **Topik Baru**, dan **Penimpaan Adaptor Pemilih Situs Kustom**; WebView2 di Windows mendukung seret-dan-lepas berkas serta pengambilalihan unduhan.
- **Sinkronisasi Terenkripsi End-to-End Lintas Perangkat (4 Platform Terhubung)**:
  - **Mendukung centang sinkronisasi/ekspor per akun** serta saklar independen **"Sertakan konfigurasi proxy akun"** (default mati, disarankan mati untuk lintas perangkat).
  - **Transfer Langsung LAN via Kode QR**: Otomatis menyaring proxy TUN / kartu jaringan virtual dan mengenali IP LAN fisik asli, memakai enkripsi end-to-end `AES-256-GCM`, otomatis tertutup setelah 3 menit atau maksimal 3 kali penarikan; iOS / Android mendukung pindai kamera asli untuk menarik & menggabungkan sekali klik.
  - **Saluran Relay Terenkripsi Zero-Knowledge Cloudflare (opsional, default mati)**: Saat lintas jaringan atau proxy membuat koneksi LAN langsung sulit, bisa diaktifkan manual (default terhubung ke `https://kampung-agent-relay.muhammadaldy198.workers.dev`, atau bangun sendiri [`relay-worker/`](relay-worker)); kunci sekali pakai 256-bit dibuat lokal dan hanya ada di dalam kode QR/string sinkronisasi, server hanya menyimpan sementara data terenkripsi dan langsung menghapusnya setelah 3 menit atau setelah ditarik.
  - **Sinkronisasi Cloud Terenkripsi Multi-Backend Tanpa Terasa**: Mendukung **WebDAV** (Jianguoyun/Nextcloud/AList/NAS), **Gist Pribadi GitHub** (kosongkan untuk dibuat otomatis), **slot persisten Cloudflare Worker milik sendiri** (`relay-worker/` `/v1/cloud/:slot`), dan **endpoint HTTP kustom** (presigned S3/R2 atau `GET/PUT` milik sendiri); mendukung **unggah otomatis 3 detik setelah login**, **tarik & pulihkan otomatis saat kembali ke foreground / saat akun terputus** (berdasarkan stempel waktu login per akun agar tidak menimpa), serta **kode QR konfigurasi (`maam-cloud-cfg://`) untuk mengikat lintas perangkat sekali klik**.
  - **Berkas Cadangan Terenkripsi `.maam`**: Mendukung ekspor dan impor konfigurasi akun, proxy, zona waktu, obrolan grup, dan status login Cookie wadah terisolasi; penulisan ke disk menggunakan penggabungan inkremental (hanya menambah, tidak menghapus data lokal yang sudah ada).
- **Penjagaan Koneksi & Kontrol Frekuensi Deteksi Anti-Batas Proxy Sama (Desktop)**:
  - Mendukung "Hanya jaga akun aktif saat ini untuk proxy yang sama" dan kustomisasi "Interval penjagaan latar belakang / deteksi kuota" (`0–120` menit, isi `0` untuk refresh manual saja).
- **Persetujuan Otomatis Izin Alat & Pemulihan Pemeriksaan Status Login (Semua Platform)**:
  - Otomatis mengenali permintaan otorisasi baca/tulis yang aman di koneksi langsung protokol & halaman web penjaga, serta memblokir operasi berisiko tinggi seperti hapus/batalkan/keluar/bayar; otomatis mendeteksi halaman terputus/terbatas yang bermasalah dan menyediakan **bersihkan & login ulang** sekali klik.
- **Pool Proxy Lanjutan & Relay Dua Lapis Jalur Depan Global**:
  - Mendukung proxy HTTP / SOCKS5 independen per akun, serta **pool proxy router lintas saluran** (mendukung parsing langganan bandara Clash/Base64 dan node `vmess / vless / ss / trojan / hysteria2 / tuic`, filter wilayah, uji kecepatan nyata berdasarkan pintu masuk platform target, **lewati TUN sistem untuk koneksi langsung ke node**, node tetap per akun, template Resin `{account}`, dan pengalihan otomatis saat gangguan).
  - Desktop kini punya **proxy jalur depan global (relay dua lapis)**: bisa diaktifkan di pool proxy atau per akun sebagai proxy rantai ganda `jalur depan → IP tujuan`, sehingga perangkat ini bisa mengakses proxy tujuan lewat node depan tanpa perlu menyalakan proxy sistem Clash / Shadowrocket.
- **Ganti Akun Cepat, Tray & Pembaruan**:
  - Mendukung pintasan ganti akun `⌘1~9` / `Ctrl+1~9` dan `⌘↑`/`⌘↓`/`⌘[`/`⌘]`, pintasan global untuk memanggil/menyembunyikan, minimize ke system tray saat ditutup, tampilan masa berlaku Cookie & salin sekali klik, serta pembaruan dalam aplikasi dengan verifikasi `SHA-256` dari GitHub Releases.

---

## Panduan Penggunaan Fitur Utama

### 1. Gambaran Pengaturan Aplikasi (Desktop / Seluler)

Di desktop, klik **"Pengaturan"** di pojok kiri bawah (di seluler, buka **"Saya → Pengaturan Aplikasi"**) untuk mengonfigurasi antarmuka, protokol, notifikasi, dan strategi penjagaan koneksi dalam satu tempat:

| Item Pengaturan | Nilai Default / Opsi | Keterangan |
| --- | --- | --- |
| **Bahasa Antarmuka** | `Cina Sederhana` / `English` / `Bahasa Indonesia` | Berlaku langsung setelah diganti, mendukung antarmuka lengkap Cina, Inggris & Indonesia. |
| **Font & Penskalaan Antarmuka** | `70%–150%` (umum `80/90/100/110/125%`) | Pratinjau real-time ukuran font antarmuka utama & halaman web bawaan (terhubung tanpa jeda); desktop mendukung `Cmd/Ctrl + +/-/0`, halaman web kanan mendukung `Ctrl + roda mouse` untuk fine-tuning, klik "Batal" untuk kembali otomatis. |
| **Minimize ke system tray saat jendela utama ditutup** (Desktop) | Aktif | Menutup jendela utama tidak menghentikan proses, ikon tray & pengiriman/penerimaan pesan protokol latar belakang tetap berjalan; bisa keluar sepenuhnya dari menu tray. |
| **Persetujuan Otomatis Permintaan Izin** | Aktif | Otomatis mengizinkan otorisasi baca/tulis yang aman di obrolan pribadi/grup protokol & halaman web penjaga, memblokir operasi berisiko tinggi seperti hapus, batalkan, keluar, bayar, dan ganti kata sandi. |
| **Hanya jaga akun aktif saat ini untuk proxy yang sama** (Desktop) | Aktif | Akun di platform yang sama yang belum punya proxy independen atau berbagi proxy yang sama hanya mempertahankan jendela aktif saat ini, jendela lama otomatis dilepas saat ganti akun untuk mencegah pembatasan IP; jika masing-masing akun sudah punya proxy keluar independen, bisa dimatikan untuk mengembalikan pemanasan latar belakang penuh. |
| **Aktifkan akselerasi koneksi langsung protokol** | Aktif | Mencakup Hark / Muse / Cue / Xiaodou (Dot selalu memakai protokol asli), otomatis kembali ke WebView kanan saat terjadi anomali atau pembatasan. |
| **Pengingat Pesan & Suara Peringatan** | Notifikasi + `Kaca Jernih` (volume `85%`) | Mencakup balasan AI via obrolan langsung protokol & obrolan grup, mendukung "hanya ingatkan saat jendela di latar belakang atau bukan sesi aktif", 4 set efek suara bawaan (Kaca Jernih / Gelembung Ceria / Xilofon Hangat / Piano Lembut), pengaturan volume, unggahan audio kustom (di bawah `2MB`), dan "Uji Notifikasi / Dengarkan". |
| **Interval penjagaan latar belakang / deteksi kuota** (Desktop) | `15 menit` (`0–120`) | Tingkat cepat `5 menit / 15 menit / 30 menit / Manual saja (0)`; membatasi frekuensi kembali ke jendela & polling terjadwal. |
| **Pintasan global panggil / sembunyikan** (Desktop) | `CommandOrControl+Shift+M` | Memanggil/menyembunyikan jendela utama dengan cepat dari aplikasi apa pun, preset mendukung `Alt+Space`, `Cmd/Ctrl+Alt+A`, atau dinonaktifkan. |
| **Pool proxy independen multi-akun** | Pintasan masuk | Langsung menuju pengelolaan pool proxy router & jalur relay depan global. |
| **Diagnostik tangkapan paket antarmuka protokol** (Desktop) | Mati | Untuk men-debug popup izin & antarmuka unggah file, klik "Ekspor Tangkapan" untuk otomatis menghapus data sensitif Cookie & kunci. |

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & penskalaan antarmuka, penjagaan koneksi & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan & suara peringatan bawaan/kustom, interval penjagaan & pintasan" width="49%" />
</p>

### 2. Akses Protokol Asli ChatGPT Dot & Xiaodou

1. **ChatGPT · Dot**: Klik `+ Tambah` di samping `ChatGPT · Dot`, pilih **login OAuth resmi** untuk membuka browser sistem dan menyelesaikan otorisasi OpenAI, lalu callback otomatis ke `localhost:1455` untuk masuk ke kanal asli `aeon`; kolom akun otomatis menyinkronkan **batas 5 jam, batas mingguan & saldo Credits** (arahkan mouse ke baris akun untuk melihat detail lengkap), mendukung obrolan pribadi langsung atau bergabung ke obrolan grup multi-AI.
2. **Xiaodou (Kanal Asli Doubao)**: Klik `+ Tambah` untuk masuk lewat **kode verifikasi nomor HP (membuka jendela verifikasi keamanan resmi)**, **pindai lewat Aplikasi Douyin / Doubao / Xiaodou**, atau **tempel Cookie** — koneksi langsung protokol murni tanpa perlu memuat halaman web Doubao.

### 3. Multi-Peran Cue (Sinkronisasi Agent + Peran Kustom) & Ikatan Obrolan Grup

1. **Agent Resmi vs Peran Kustom**: Buka sesi Cue apa pun, di bagian atas akan terlihat **bilah peran**:
   - **"Sinkronkan Agent"**: Mengambil daftar Agent resmi yang dikonfigurasi di bawah akun ini dari cloud Cue (setiap Agent resmi memakai percakapan cloud independen masing-masing).
   - **"+ Peran"**: Membuat peran kustom lokal (tentukan nama & pengaturan sistem/persona). Setiap peran kustom memiliki **riwayat pesan & Topik lokal yang sepenuhnya terisolasi**, sehingga beralih peran tidak akan tercampur dengan sesi utama atau peran lain.
2. **Ikatan peran obrolan grup**: Saat membuat atau mengedit obrolan grup multi-AI, anggota Cue yang sudah login dapat mengikat Agent resmi atau peran kustom tertentu di pengaturan peran anggota, sehingga satu akun Cue yang sama bisa berpartisipasi dalam kolaborasi Paralel/Tinjauan/A2A dengan identitas profesional tertentu.

<p align="center">
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: Agent resmi & peran kustom lokal dengan sesi independen (privasi sudah disensor)" width="84%" />
</p>

### 4. Kolaborasi Obrolan Grup Multi-Akun

1. Di desktop, klik **"Obrolan Grup Multi-AI +"** di bilah kiri (di seluler, mulai dari **"Kontak → Obrolan Grup Saya +"** atau menu `+` di atas), centang anggota web atau protokol (termasuk Cue / Xiaodou / Dot / Hark / Muse) atau tambahkan model eksternal **"API/CLI"**.
2. Pada bilah alat atas, Anda dapat mengatur **Konteks Bersama & Skills**, mengedit peran anggota & mengikat peran Cue, **menyimpan kesimpulan ronde ini**, membuka **topik baru**, atau mengonfigurasi **adaptor situs**.
3. Di bawah kotak input, pilih mode **Paralel / Alur Tinjauan / Estafet A2A**, ketik pesan, dan gunakan `@anggota`, `@kanal`, atau `Semua Anggota` untuk memulai pertanyaan kolaboratif.

### 5. Pool Proxy, Uji Kecepatan Langganan & Relay Dua Lapis Global (Desktop / Seluler)

#### Cara 1: "Pool Proxy Router" Bawaan (Disarankan, Mendukung Parsing Langganan, Uji Kecepatan & Pemetaan Banyak-ke-Banyak)

1. Beralih ke **"Pool Proxy"** di bilah kiri atau buka popup dari **Pengaturan → Kelola Pool Proxy**, klik **"+ Pool Baru"**, mendukung dua sumber node:
   - **Node langganan (Desktop)**: Tempel langsung tautan langganan bandara (Clash YAML / Base64) atau tautan node `vmess://` / `vless://` / `ss://` / `trojan://` / `hysteria2://` / `tuic://` lalu klik **"Tarik & Parsing"**; mendukung filter kata kunci/wilayah (mis. `Amerika|Jepang|Singapura`), centang node yang diaktifkan, dan meneruskan lewat port lokal acak bawaan yang terisolasi tanpa mengubah proxy sistem.
   - **Node manual**: Mendukung satu node HTTP / SOCKS5 per baris, perluasan rentang port, dan template sesi lengket Resin `{account}`:

     ```text
     http://{account}:TOKEN@127.0.0.1:2260
     http://127.0.0.1:17891-17895
     socks5://user:pass@1.2.3.4:1080
     ```

2. Klik **"Uji Kecepatan"** untuk mengukur latensi nyata berdasarkan pintu masuk layanan yang dipilih saat ini, mendukung pengurutan berdasarkan latensi atau "hanya yang tersedia"; centang **"Lewati TUN sistem untuk koneksi langsung ke node"** agar tidak membentuk proxy loop ganda dengan Shadowrocket/Clash di perangkat ini; centang akun yang akan diikat secara massal di kanan dan opsional **"Ikutkan zona waktu default"**.
3. Akun juga bisa dipatok ke node tertentu di pool lewat **"Pengaturan Akun → Node Tertentu di Pool"**, atau mengaktifkan pengalihan otomatis saat gangguan di dalam pool; dipadukan dengan template [Resin](https://github.com/Resinat/Resin) `http://{account}:TOKEN@host:port`, alokasi IP lengket bisa berjalan tanpa perlu mengelola port.

#### Cara 2: Proxy Jalur Depan Global (Relay Rantai Dua Lapis: Jalur Depan → IP Tujuan)

1. Saat IP tujuan (rumah/statis residensial) perlu diakses lewat jalur relay cepat dan perangkat ini tidak ingin menyalakan proxy sistem global, centang **"Proxy jalur depan global (relay dua lapis, tanpa perlu menyalakan proxy sistem perangkat ini)"** di bagian atas **"Pool Proxy Router"**.
2. Pilih satu pool proxy relay (atau node tertentu di pool) atau isi langsung alamat node depan (mis. `http://127.0.0.1:7890` / `socks5://...`), centang **"Lewati TUN sistem untuk koneksi langsung ke node"** bila perlu, lalu klik **"Simpan Jalur Depan"**.
3. Buka **"Pengaturan Akun"** pada akun terkait, centang **"Lewat relay jalur depan global (relay rantai dua lapis: jalur depan → IP tujuan)"**, 叠号 akan otomatis membangun terowongan rantai di perangkat ini untuk menyelesaikan akses dua lapis "jalur depan → IP tujuan".

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Pengaturan pool proxy router & relay dua lapis jalur depan global (privasi langganan & node sudah disensor)" width="84%" />
</p>

#### Cara 3: Menautkan Multi-Port Clash Verge per Akun (Windows / macOS)

1. **Tambahkan Skrip Ekstensi Global**: Buka **Clash Verge**, masuk ke halaman **"Langganan (Profiles)"** di sebelah kiri, temukan **"Global Extension Script"**, klik kanan dan pilih **"Edit File"**, lalu masukkan skrip berikut:

   <p align="center">
     <img src="docs/screenshots/clash-verge-script.jpg" alt="Edit skrip ekstensi global Clash Verge" width="76%" />
   </p>

   ```js
   function main(config) {
     const count = 5;          // Jumlah proxy dapat diubah sesuai kebutuhan
     const startPort = 17891;  // Nomor port awal dapat diubah sesuai kebutuhan
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `Akun${i}Keluar`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. **Pilih Node untuk Setiap Grup Keluar**: Setelah menyimpan dan mengaktifkan skrip, di halaman **"Proxy"** sebelah kiri Clash Verge akan muncul grup kebijakan seperti `Akun1Keluar`, `Akun2Keluar`, dst. Pilih node proxy yang berbeda untuk masing-masing grup.

   <p align="center">
     <img src="docs/screenshots/clash-verge-groups.jpg" alt="Pilih node berbeda untuk setiap grup kebijakan akun di Clash Verge" width="76%" />
   </p>
3. **Tautkan Port di 叠号 dan Uji**: Buka **"Pengaturan Akun"** pada akun terkait di 叠号, isi alamat proxy lokal terkait di **"Proxy Independen (HTTP / SOCKS5)"** (mis. `http://127.0.0.1:17891` s.d. `http://127.0.0.1:17895`), klik **"Uji Kecepatan & Cek IP"** untuk memverifikasi IP keluar; bisa juga dipadukan dengan **"Zona Waktu Kustom"** di bawahnya.

> **Catatan Platform**: Karena batasan mekanisme sistem Android, konfigurasi proxy independen per akun untuk sementara tidak didukung; macOS / iOS yang memakai Shadowrocket (小火箭) tidak bisa membagi lalu lintas per port — gunakan pool proxy "node langganan" bawaan atau klien sejenis Clash yang mendukung banyak inbound `listeners`.

<p align="center">
  <img src="docs/screenshots/proxy-muse1.jpg" alt="Konfigurasi proxy independen Muse1" width="240" />
  <img src="docs/screenshots/proxy-muse2.jpg" alt="Konfigurasi proxy independen Muse2" width="240" />
  <img src="docs/screenshots/proxy-muse3.jpg" alt="Konfigurasi proxy independen Muse3" width="240" />
</p>

### 6. Impor Cookie untuk Login (Mengatasi Google OAuth yang Tidak Bisa Disematkan)

1. **Perbedaan Dua Cara Impor Cookie (Muse · Meta)**:
   - **Hanya mengimpor Cookie `muse.ai`** (misalnya menyalin header permintaan `Cookie:` atau hanya mengekspor domain tunggal `muse.ai`): Anda dapat **login dan menggunakan obrolan Muse, Space, dan sinkronisasi kuota secara normal**; namun karena halaman `muse.ai` sendiri tidak mengembalikan email dan tidak memiliki kredensial `.meta.com`, **email tidak dapat dikenali secara otomatis** (mengklik "Akun Meta" di pengaturan Muse juga akan berstatus belum login). Akun akan ditampilkan sebagai "Akun Sudah Login", dan Anda dapat mengisi nama catatan saat menambahkan atau mengklik **"Ubah nama manual"** di bawah kartu akun.
   - **Mengimpor Cookie `muse.ai` + `meta.com` sekaligus (Disarankan)**: Selain dapat menggunakan Muse secara normal, aplikasi juga akan **mengenali dan memperbarui email asli secara otomatis dari Meta Accounts Center (`accountscenter.meta.com`)**, dan status "Akun Meta" akan tetap login.
2. **Cara Ekspor Cookie Multi-Domain**: Disarankan menggunakan ekstensi Chrome **Get cookies.txt LOCALLY**, klik **Export All Cookies** (atau klik **Copy** di pojok kanan atas pada halaman `muse.ai` dan `accountscenter.meta.com` lalu gabungkan atas-bawah) untuk mendapatkan Netscape `cookies.txt` atau array JSON, lalu tempel langsung; aplikasi akan menyaring secara otomatis dan hanya mengimpor Cookie dari domain yang diizinkan oleh layanan terkait (`.muse.ai`, `.meta.com`, dll.), sehingga tidak perlu khawatir tercampur situs lain.
3. **Akses Impor**: Klik **"+ Tambah"** di pojok kanan atas bilah layanan, tempel pada bagian **"Impor Cookie (Opsional)"** lalu klik **"Buat dan Buka"** untuk langsung masuk dalam keadaan login; Anda juga dapat menempelkannya di **"Pengaturan Akun (ikon edit)"** pada akun yang sudah ada dan mengklik **"Impor Cookie"** untuk menimpa/memperbarui.

### 7. Sinkronisasi Terenkripsi Lintas Perangkat (Desktop ↔ iOS / Android)

1. **Kontrol Cakupan Sinkronisasi**: Di bagian atas panel sinkronisasi, perluas **"Pilih Akun"** untuk mencentang anggota yang akan disinkronkan, dan centang **"Sertakan konfigurasi proxy akun saat sinkronisasi / ekspor"** bila perlu (default mati untuk lintas perangkat).
2. **Transfer Langsung LAN via Kode QR (Default)**:
   - Di sisi pengirim, klik **"Buka Berbagi"** pada menu **"Sinkronisasi"** di desktop atau **"Saya → Sinkronisasi Terenkripsi Lintas Perangkat"** di seluler, otomatis menyaring TUN/kartu jaringan virtual dan membuat kode QR (tertutup setelah 3 menit atau maksimal 3 kali penarikan).
   - Di iOS / Android pada LAN yang sama, klik **"Pindai QR untuk Sinkronisasi Langsung"** untuk menyelesaikan penarikan, dekripsi & penggabungan inkremental; di desktop bisa juga langsung menempel string sinkronisasi `maam-sync://...` untuk menarik.
3. **Kanal Relay Terenkripsi Resmi / Cloudflare (Nonaktif Secara Default, Aktifkan Sesuai Kebutuhan)**:
   - Saat lintas jaringan atau proxy membatasi koneksi LAN langsung, di sisi pengirim centang **"Aktifkan saluran relay terenkripsi situs resmi / Cloudflare"** (saluran bawaan `https://kampung-agent-relay.muhammadaldy198.workers.dev`, juga mendukung `relay-worker/` milik sendiri).
   - Setiap sinkronisasi membuat kunci sekali pakai 256-bit secara acak di perangkat ini untuk enkripsi end-to-end `AES-256-GCM`, kunci hanya ada di fragmen `#` kode QR/string sinkronisasi dan tidak pernah diunggah ke server, lalu dihapus total setelah 3 menit atau mencapai batas penarikan.
4. **Sinkronisasi Cloud Otomatis Multi-Backend (WebDAV / Gist Pribadi GitHub / Cloudflare Milik Sendiri / HTTP Kustom)**:
   - Beralih ke tab **"Sinkronisasi Cloud Otomatis"** untuk memilih backend penyimpanan pribadi apa pun (`WebDAV`, `GitHub Gist` dengan PAT — kosongkan untuk membuat Gist pribadi otomatis, slot persisten `Cloudflare Worker` milik sendiri, atau endpoint HTTP/S3/R2 kustom yang mendukung `GET/PUT`), masukkan kata sandi enkripsi end-to-end minimal 4 karakter untuk mengunggah atau menarik.
   - Di **"Sinkronisasi Otomatis Tanpa Terasa"**, Anda dapat mengaktifkan **tarik otomatis saat aplikasi dibuka**, **dorong otomatis instan setelah login akun / impor Cookie**, **tarik & pulihkan otomatis saat kembali ke foreground / beralih ke akun yang sudah tidak valid**, dan **dorong terjadwal di latar belakang** (penggabungan berdasarkan stempel waktu login per akun agar data lama tidak menimpa yang baru); mendukung pembuatan kode QR konfigurasi `maam-cloud-cfg://` agar perangkat lain bisa mengikat sekali pindai.
5. **Berkas Cadangan Terenkripsi `.maam`**:
   - Beralih ke tab **"Berkas Cadangan Terenkripsi"**, atur kata sandi untuk mengekspor/mengimpor paket terenkripsi `.maam`; saat disimpan, penggabungan mengikuti prinsip hanya menambah (tidak menghapus), sehingga data yang sudah ada di perangkat penerima tetap terjaga.

---

## Pratinjau Antarmuka

### Pratinjau Perangkat Desktop (v0.5, Informasi Sensitif Sudah Disensor)

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Antarmuka utama desktop v0.5: tata letak tiga kolom gaya WeChat, daftar semua platform & baris kuota ringkas" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, font & penskalaan antarmuka, tray, persetujuan otomatis & koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan & suara peringatan, interval penjagaan & pintasan" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Pool proxy router: parsing node langganan & relay dua lapis jalur depan global" width="49%" />
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: sinkronisasi Agent resmi & sesi independen peran kustom" width="49%" />
</p>

### Obrolan Grup & Impor Login (Desktop)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Kolaborasi obrolan grup multi-akun (Estafet A2A & Agent eksternal)" width="49%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Impor Cookie langsung saat menambah akun" width="49%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="Manajemen multi-akun Muse & sinkronisasi kuota di macOS" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="Akun Hark & batas kuota ganda di macOS" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Manajemen multi-akun Muse & sinkronisasi kuota di Windows" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Akun Hark & batas kuota ganda di Windows" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Multi-akun Muse & kuota di Android" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Akun Hark & batas kuota ganda di Android" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Antarmuka isolasi sesi independen di Android" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Pemeriksaan pembaruan dalam aplikasi di Android" width="210" />
</p>

---

## Unduh & Pemasangan

Buka [GitHub Releases](https://github.com/muhammadaldy198/multi-agent-account-manager/releases) untuk mengunduh paket pemasangan sesuai platform Anda:

| Platform | Berkas Unduhan | Arsitektur / Persyaratan Sistem |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | ABI Universal (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | Paket arm64 belum ditandatangani (iOS 17.0+, perlu self-sign) |

> `account-manager-macos-universal.app.tar.gz` hanya digunakan untuk pembaruan otomatis dalam aplikasi macOS. Untuk pemasangan pertama kali, silakan unduh `.dmg`.

### Catatan Pemasangan macOS

1. **Seret ke Folder Applications**: Setelah membuka `account-manager-macos-universal.dmg`, pastikan untuk menyeret `叠号.app` ke folder `/Applications` sebelum menjalankannya. Jangan menjalankan langsung dari image DMG yang ter-mount, karena pembaruan otomatis dalam aplikasi tidak dapat menulis penggantian dan akan membuka folder hasil ekstrak untuk penggantian manual.
2. **Peringatan `"叠号" is damaged and can't be opened` atau `Developer cannot be verified`**:
   - Karena tidak ditandatangani dengan sertifikat developer berbayar Apple dan Notarization, macOS Gatekeeper menambahkan atribut karantina `com.apple.quarantine` pada aplikasi yang diunduh dari browser sehingga memicu peringatan "rusak".
   - **Solusi 1 (Disarankan, hapus atribut karantina via Terminal)**:

     ```bash
     xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

     Jika muncul pesan izin tidak mencukupi, gunakan:

     ```bash
     sudo xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

   - **Solusi 2 (Izinkan melalui Pengaturan Sistem)**: Klik "Batal" terlebih dahulu, lalu buka **Pengaturan Sistem → Privasi & Keamanan**, gulir ke bagian bawah untuk menemukan peringatan yang diblokir, dan klik **"Tetap Buka"**.
   - Jika membuka `.dmg` langsung juga memunculkan peringatan, jalankan `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` di Terminal terlebih dahulu.
3. **Penyimpanan Data**: Konfigurasi akun disimpan di `~/Library/Application Support/com.ldjx.accountmanager/`, dan status login Web disimpan di `WKWebsiteDataStore` sistem. Pemasangan ulang atau pembaruan dalam aplikasi tidak akan menghapus akun yang sudah login.

### Catatan Pemasangan Windows

1. **Pemblokiran Keamanan SmartScreen ("Windows protected your PC")**:
   - Karena paket pemasangan tidak ditandatangani dengan sertifikat EV/OV berbayar, saat pertama kali menjalankan `account-manager-windows-x64-setup.exe`, Microsoft Defender SmartScreen mungkin menampilkan jendela peringatan.
   - Klik **"More info" (Info selengkapnya)**, lalu klik **"Run anyway" (Tetap jalankan)** untuk memasang secara normal.
2. **Positif Palsu Antivirus & Verifikasi Hash**:
   - Jika antivirus memblokir secara keliru, periksa hash resmi pada `platforms.windows.sha256` di `latest.json` pada halaman Release, lalu cocokan dengan berkas lokal sebelum mengizinkannya:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **Ketergantungan WebView2 Runtime**:
   - Bergantung pada Microsoft Edge WebView2 Runtime bawaan sistem. Windows 11 sudah menyertakannya secara default; untuk sebagian Windows 10 versi lama atau yang dipangkas, jika layar kosong atau gagal terbuka saat pertama kali dijalankan, silakan unduh "Evergreen Standalone Installer (x64)" dari [halaman resmi Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
4. **Izin Pemasangan & Penyimpanan Data**:
   - Jika memasang ke direktori yang dilindungi sistem, diperlukan otorisasi UAC. Konfigurasi akun dan direktori data WebView2 independen masing-masing akun disimpan di `%APPDATA%\com.ldjx.accountmanager\`, sehingga pemasangan ulang atau pembaruan dalam aplikasi tidak akan menghapus status login yang ada.

### Catatan Pemasangan Android

1. **Izinkan Pemasangan Aplikasi dari Sumber Tidak Dikenal**: Saat pertama kali memasang `.apk` maupun saat menggunakan pembaruan dalam aplikasi, sistem akan meminta izin "Izinkan pemasangan dari sumber tidak dikenal". Setelah diizinkan, kembali untuk memicu installer sistem.
2. **Persyaratan Kernel WebView**: Isolasi multi-akun bergantung pada kemampuan `MULTI_PROFILE` dari Android System WebView; jika muncul pesan tidak didukung, perbarui Android System WebView (atau Chrome) melalui toko aplikasi atau pembaruan sistem.
3. **Konsistensi Tanda Tangan**: Semua Release APK ditandatangani dengan kunci rilis tetap, sehingga dapat langsung menimpa/memperbarui versi lama dan mempertahankan semua status login multi-akun.

### Catatan Pemasangan iOS

1. **Pemasangan Self-Sign**: `account-manager-ios-unsigned.ipa` adalah build tanpa tanda tangan; Anda dapat menggunakan **Sideloadly / SideStore / AltStore** dengan Apple ID pribadi untuk menandatangani dan memasangnya ke iPhone (memerlukan iOS 17.0+).
2. **Percayai Sertifikat Saat Pertama Kali Dibuka**: Jika muncul pesan "Untrusted Developer" saat pertama kali dibuka, buka **Pengaturan → Umum → VPN & Manajemen Perangkat** untuk mempercayai sertifikat developer terkait (untuk iOS 16+ jika diminta mengaktifkan Mode Pengembang, buka **Pengaturan → Privasi & Keamanan → Mode Pengembang**, aktifkan lalu mulai ulang perangkat).
3. **Perpanjangan 7 Hari & Penyimpanan Data**: Masa berlaku tanda tangan Apple ID gratis adalah 7 hari. Sebelum kedaluwarsa, tanda tangani ulang/perpanjang menggunakan alat dan akun yang sama di tempat yang sama untuk mempertahankan akun lokal dan status login (dapat juga diperpanjang secara nirkabel melalui SideStore).
4. **Keterangan Izin**: Saat menggunakan fitur sinkronisasi transfer langsung via pindai QR, berikan izin **"Kamera"** dan **"Jaringan Lokal"** sesuai dialog sistem.

---

## Pembaruan Dalam Aplikasi & Rilis

- **Pemeriksaan Pembaruan di Klien**: Di desktop, klik tombol **"Perbarui"** di bagian bawah bilah kiri; di seluler, buka **"Saya → Periksa Pembaruan"** untuk memeriksa versi terbaru, mengunduh, memverifikasi, dan memasang dengan satu klik (iOS mengarahkan ke halaman rilis untuk mengunduh IPA terbaru); aplikasi juga melakukan pemeriksaan senyap sekali saat dimulai dan menampilkan titik merah jika ada pembaruan.
- **Merilis Versi Baru bagi Pengelola**:
  1. Perbarui nomor versi aplikasi secara bersamaan di `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, dan `src-tauri/tauri.conf.json`.
  2. Commit dan push tag `v*` (GitHub Actions akan otomatis mengompilasi paket untuk keempat platform: macOS / Windows / Android / iOS, membuat `latest.json`, dan membuat Release):

     ```bash
     git tag v0.5.0
     git push origin v0.5.0
     ```

---

## Pengembangan Lokal

Persyaratan lingkungan: Node.js 22+, Rust 1.85+; build Android memerlukan konfigurasi Android SDK dan NDK 26+; build iOS memerlukan Xcode di macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Referensi & Ucapan Terima Kasih

- [qybaihe/botark](https://github.com/qybaihe/botark): Menjadi referensi konsep workbench koneksi langsung protokol asli untuk menyempurnakan kemampuan Muse (Noise + Protobuf), kirim/terima sesi asli Hark, dan pengiriman protokol rich media.
- [Resinat/Resin](https://github.com/Resinat/Resin): Menjadi referensi desain routing lengket (Sticky Session) gateway pool proxy dan pemisahan sesi `{account}` untuk membangun pool proxy router bawaan 叠号 serta mekanisme failover otomatis.
- Proyek ini bergabung dengan dan berterima kasih kepada komunitas sumber terbuka [LINUX DO](https://linux.do/), serta dirilis di bawah lisensi [Apache-2.0](LICENSE).
