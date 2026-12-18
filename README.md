<div align="center">

# 🎓 Mahesa VS Dosen

**Campus Endless Runner — UNNES Edition**

Game endless runner 2D semi-pixel berbasis HTML5 Canvas dan JavaScript murni, tanpa library dan tanpa framework.
*A 2D pixel-art endless runner built with vanilla JavaScript and HTML5 Canvas.*

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License](https://img.shields.io/badge/license-MIT%20(code)-blue)

![Tampilan awal Mahesa VS Dosen](docs/screenshots/tampilan-awal.webp)

</div>

---

## Tentang Game

Kamu mengendalikan mahasiswa UNNES yang berlari menuju gelar **Sarjana**. Hindari rintangan kampus, kumpulkan koin,
lalu hadapi dosen penguji **Prof. Damar** yang melempar tugas dadakan dan berkas revisi.

- **500 m = 1 semester**, dan **8 semester (4000 m) = lulus Sarjana**
- 4 karakter yang bisa dimainkan, lengkap dengan animasi lari, lompat, slide, terluka, naik Shuttle, dan naik pesawat
- Berjalan di browser desktop maupun HP, tanpa instalasi

## Fitur

| Fitur | Keterangan |
|---|---|
| Kontrol responsif | Lompat variabel, double jump, jump buffer, slide, dan fast fall |
| Rintangan otomatis | Pola dibuat dari fisika lompat, jadi selalu mungkin dilewati |
| Power-up | Helm (perisai), Kopi (magnet), Kunci (Shuttle UNNES), Pulpen Laser (auto-aim) |
| Pesawat Eduwisata | Level terbang dengan 3 nyawa, awan petir, elang, dan drone penembak |
| Boss Prof. Damar | Kesulitan naik tiap pertemuan, ada mekanik *counter attack* flashdisk |
| Shop dan upgrade | Beli karakter dan tingkatkan durasi power-up (level 1-5) |
| Tantangan harian | 3 tantangan per hari dengan *seeded random*, sama untuk semua pemain |
| Statistik dan simpanan | Data tersimpan di LocalStorage |
| Siklus waktu | Langit berganti pagi, siang, sore, malam, dengan bulan dan bintang parallax |
| Audio | Musik latar dengan crossfade dan efek suara, memakai Web Audio |

## Screenshot

| Menu utama | Gameplay |
|---|---|
| ![Menu utama](docs/screenshots/menu-utama.webp) | ![Gameplay](docs/screenshots/gameplay.webp) |
| **Boss: Prof. Damar** | **Shuttle UNNES** |
| ![Boss](docs/screenshots/boss-gameplay.webp) | ![Shuttle](docs/screenshots/shuttle-gameplay.webp) |
| **Pesawat Eduwisata** | **Tampilan di HP** |
| ![Pesawat](docs/screenshots/eduwisata-gameplay.webp) | ![HP](docs/screenshots/hp-gameplay.webp) |

## Cara Menjalankan

**Main online (GitHub Pages):** setelah Pages diaktifkan, game tersedia di
`https://adityaregas09.github.io/webgame-project-rega/`

**Jalankan di komputer sendiri:**

```bash
git clone https://github.com/adityaregas09/webgame-project-rega.git
cd webgame-project-rega
```

Lalu pilih salah satu:

1. Klik dua kali `index.html` (paling mudah), atau
2. Buka folder di VS Code, pasang ekstensi **Live Server**, lalu *Open with Live Server* (disarankan, audio lebih lancar), atau
3. Jalankan server sederhana: `python -m http.server 8000`, lalu buka `http://localhost:8000`

**Di HP:** jalankan server di laptop, lalu buka `http://IP-LAPTOP:PORT` dari HP yang terhubung ke Wi-Fi yang sama.

## Kontrol

| Aksi | Keyboard | Mouse / Sentuh |
|---|---|---|
| Lompat | Spasi / W / Panah Atas (tahan = lebih tinggi) | Klik / tap |
| Double jump | Tekan lompat lagi di udara | Tap lagi |
| Slide | S / Panah Bawah | Swipe ke bawah |
| Panggil Shuttle | Q / Shift | Tap ikon kunci |
| Pause | P / Esc | Tombol pause |
| Mute / Layar penuh | M / F | Tombol di layar |

Daftar kontrol lengkap ada di [dokumentasi](docs/DOKUMENTASI.md#3-kontrol).

## Teknologi

- **HTML5 Canvas** untuk seluruh rendering, termasuk antarmuka
- **JavaScript ES6 murni**, tanpa framework dan tanpa ES module (jalan langsung dari `file://`)
- **Game loop** berbasis `requestAnimationFrame` dengan *delta time*
- **State machine** untuk karakter, boss, dan alur layar
- **Optimasi:** latar parallax di-render ke canvas *offscreen* sekali saja, objek di luar layar langsung dibuang
- **Web Audio API** dengan cadangan HTMLAudio, serta **LocalStorage** untuk penyimpanan

## Struktur Proyek

```
webgame-project-rega/
├── index.html
├── css/style.css
├── js/               # kode game (config, player, obstacle, boss, ui, main, dll.)
├── assets/
│   ├── sprites/      # karakter, rintangan, item, efek
│   ├── images/       # latar, ikon, poster
│   ├── audio/        # musik latar dan efek suara
│   └── fonts/        # Press Start 2P
└── docs/
    ├── DOKUMENTASI.md   # dokumentasi teknis lengkap
    ├── CREDITS.md       # sumber dan lisensi aset
    └── screenshots/
```

Penjelasan tiap modul, rumus kecepatan, mekanisme boss, dan proses pengembangan per sprint ada di
**[docs/DOKUMENTASI.md](docs/DOKUMENTASI.md)**.

## Pengembang

**Aditya Rega Safi'i**, mahasiswa Teknik Komputer, Universitas Negeri Semarang.
GitHub: [@adityaregas09](https://github.com/adityaregas09)

Pengembangan dibantu oleh Claude (Anthropic) dan Antigravity (Google) sebagai asisten pemrograman,
serta Gemini (Google) untuk pembuatan sebagian aset gambar. Konsep dan keputusan desain ditentukan oleh pengembang.

## Lisensi

- **Kode program** (`index.html`, `css/`, `js/`) dilisensikan di bawah [MIT License](LICENSE).
- **Aset** (gambar, audio, font di folder `assets/`) **tidak tercakup** oleh lisensi MIT dan mengikuti lisensi
  masing-masing sumbernya. Rinciannya ada di [docs/CREDITS.md](docs/CREDITS.md).

> Proyek ini dibuat untuk keperluan belajar dan portofolio. Nama dan elemen visual UNNES dipakai sebagai tema,
> dan proyek ini **tidak berafiliasi resmi** dengan Universitas Negeri Semarang.
