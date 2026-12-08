# Orchid Apps

Aplikasi pemandu wisata Android untuk kawasan **Orchid Forest Cikole, Lembang**. Orchid Apps mengenali lokasi pengunjung, memberi tahu saat tiba di titik wisata, memutar narasi audio yang tetap jalan saat layar mati, dan menampilkan informasi jenis anggrek lewat scan QR di papan. Semua data tersimpan di perangkat, jadi aplikasi tetap bisa dipakai tanpa sinyal.

Dibuat oleh Kelompok 11 "Nona" untuk mata kuliah II4011 Transformasi Digital, Institut Teknologi Bandung.

## Fitur

- **Pemicu lokasi**: getar, notifikasi, dan narasi otomatis saat masuk radius 17 titik wisata.
- **Narasi audio**: putar, jeda, dan ulang dari aplikasi maupun dari layar kunci.
- **Pencarian**: cari tempat atau kegiatan (mis. "kopi") dan filter per kategori.
- **Navigasi**: arahan suara langkah demi langkah ke tujuan, dengan hitung ulang rute saat menyimpang.
- **Scan QR papan anggrek**: 8 papan di Orchid House, tiap papan menampilkan 4 jenis anggrek beserta foto, ciri, asal, klasifikasi, dan narasinya.
- **Rekomendasi**: saran tempat berikutnya setelah tiba, serta Mode Hujan/Kabut yang menunjukkan tempat berteduh terdekat.
- **Offline**: peta, detail, audio, pencarian, dan navigasi tetap berjalan dalam mode pesawat setelah peta diunduh sekali.

## Kebutuhan

- Ponsel atau tablet Android 8.0 (API 26) atau lebih baru.
- GPS aktif. Earphone disarankan.
- Suara Bahasa Indonesia untuk mesin text-to-speech (biasanya sudah terpasang lewat Google Speech Services).
- Internet hanya diperlukan sekali untuk mengunduh peta kawasan.

## Instalasi

1. Unduh file APK Orchid Apps (`OrchidApps-*.apk`) ke ponsel.
2. Buka file tersebut. Jika muncul peringatan, izinkan **Instal aplikasi tidak dikenal** untuk aplikasi pembuka file (Chrome atau File Manager).
3. Ketuk **Instal**, lalu **Buka**.
4. Saat diminta, berikan izin berikut:
   - **Lokasi akurat**: untuk mendeteksi titik wisata. Pilih "Saat aplikasi digunakan".
   - **Notifikasi**: untuk pemberitahuan saat tiba.
   - **Kamera**: hanya saat memakai Scan QR.

Jika izin lokasi ditolak, aplikasi tetap bisa dipakai dengan memilih tempat secara manual.

## Panduan Penggunaan

### 1. Memulai

Setelah halaman pembuka, izinkan akses lokasi. Sambungkan ke internet sekali (mis. di loket masuk), lalu buka **Pengaturan → Unduh Peta Offline** agar peta tersedia tanpa sinyal.

Aplikasi punya lima menu di bagian bawah: **Peta**, **Cari**, **Scan QR**, **Tempat**, dan **Pengaturan**.

### 2. Menjelajah dengan peta

1. Buka **Peta**, lalu tekan **Mulai Jelajah**.
2. Simpan ponsel di saku dan pakai earphone. Saat masuk radius titik wisata, ponsel bergetar, notifikasi muncul, dan narasi diputar otomatis.
3. Kendalikan narasi dari bilah audio di aplikasi atau dari layar kunci.
4. Tekan **Akhiri Jelajah** untuk berhenti.

Marker di peta menandai titik wisata. Tombol **Ke posisi saya** memusatkan peta ke lokasi Anda.

### 3. Mencari tempat

Buka **Cari** atau **Tempat**, ketik nama tempat atau kegiatan (mis. "kopi"), atau pilih kategori. Ketuk hasilnya untuk membuka halaman detail berisi foto, deskripsi, kegiatan, info keselamatan, dan tombol narasi.

### 4. Navigasi ke tujuan

Di halaman detail, tekan **Mulai Navigasi**. Ikuti arahan suara dan petunjuk di layar. Jika Anda keluar dari rute, aplikasi menghitung ulang rute. Tekan **Hentikan Navigasi** untuk berhenti.

### 5. Mengenal anggrek lewat QR

1. Buka **Scan QR** dan izinkan kamera.
2. Arahkan kamera ke QR pada papan anggrek di Orchid House.
3. Daftar 4 jenis anggrek di papan itu muncul. Ketuk salah satunya untuk melihat foto, ciri, asal, klasifikasi, dan mendengarkan narasinya.

QR di papan titik wisata langsung membuka halaman detail tempat tersebut. File QR siap cetak ada di [`docs/qr-papan`](docs/qr-papan).

### 6. Pengaturan

| Pengaturan | Fungsi |
|---|---|
| Audio Otomatis (Auto-Play) | Jika dimatikan, narasi tidak diputar otomatis dan hanya diputar lewat tombol Dengarkan di notifikasi atau tombol putar di halaman detail. |
| Suara narasi | Membuka pengaturan text-to-speech jika suara belum siap. |
| Peta offline | Mengunduh atau memperbarui peta kawasan. |
| Mode Demo Lokasi | Hanya di build debug. Mengganti GPS dengan posisi palsu dan joystick di peta untuk mencoba pemicu lokasi tanpa datang ke lokasi. |

## Build dari Source

Kebutuhan: JDK 17 dan Android SDK (API 35). Android Studio versi terbaru sudah menyertakan keduanya.

```bash
git clone https://github.com/greeyash/II4011_Orchid-Smart-Apps.git
cd II4011_Orchid-Smart-Apps
./gradlew assembleDebug
```

APK hasil build ada di `app/build/outputs/apk/debug/app-debug.apk`. Pasang ke perangkat yang tersambung dengan:

```bash
./gradlew installDebug
```

Menjalankan unit test:

```bash
./gradlew test
```

## Struktur Proyek

```
app/src/main/
├── assets/pois.json        # data 17 titik wisata, 8 papan, dan 32 jenis anggrek
└── java/com/orchidapps/
    ├── audio/              # narasi (TTS dan pemutar audio)
    ├── data/               # model dan pembaca dataset
    ├── exploration/        # layanan jelajah di latar belakang
    ├── location/           # lokasi dan geofence
    ├── map/                # peta dan peta offline
    ├── navigation/         # rute dan arahan suara
    ├── qr/                 # pencocokan kode QR
    ├── recommendation/     # rekomendasi tempat
    ├── search/             # pencarian
    └── ui/                 # layar aplikasi (Jetpack Compose)
docs/                       # QR siap cetak dan dokumen pengujian
```

Teknologi: Kotlin, Jetpack Compose (Material 3), MapLibre dengan OpenFreeMap, Media3, CameraX dengan ML Kit untuk scan QR offline, dan Fused Location Provider.

## Tim

| Nama | NIM |
|---|---|
| Salma Az Zahra | 18224015 |
| Zhafira Kayla Nafisa | 18224018 |
| Nabilla Eka Putri Sunarto | 18224056 |
| Yumna Fathonah Kautsar | 18224063 |
| Zahrah Nur Azizah | 18224092 |

Dosen pengampu: Prof. Ir. Kridanto Surendro, M.Sc., Ph.D.
