# ElectroAR Lab

Media pembelajaran interaktif untuk **Pemrograman PLC dan Sistem Otomasi Industri** serta **Instalasi Sensor dan Aktuator Industri**.

Website menggunakan `index.html` sebagai halaman utama. Setiap materi tetap berupa file HTML mandiri dan dimuat di area konten utama menggunakan `iframe` agar CSS, JavaScript, dan library 3D antar-modul tidak saling berbenturan.

## Struktur repository

```text
ElectroAR-Lab/
├── index.html
├── .nojekyll
├── README.md
├── materi-1/
│   └── plc-omron-cp1h.html
└── materi-2/
    ├── inductive-proximity-sensor.html
    ├── photoelectric-sensor.html
    ├── solenoid-valve.html
    └── silinder-pneumatik.html
```

## Menjalankan secara lokal

1. Unduh dan ekstrak repository.
2. Buka terminal pada folder ini.
3. Jalankan `py -m http.server 8000` (Windows) atau `python -m http.server 8000`.
4. Buka `http://localhost:8000` pada Chrome atau Edge.

Untuk fitur kamera/AR, gunakan `localhost` atau website HTTPS. Beberapa library dan font dimuat dari CDN, jadi koneksi internet dibutuhkan.

## Menerbitkan menggunakan GitHub Pages

1. Buat repository GitHub baru, misalnya `electroar-lab`.
2. Ekstrak paket ini. Salin **isi folder** (bukan folder pembungkusnya) ke root repository. Pastikan `index.html`, `.nojekyll`, `materi-1/`, dan `materi-2/` berada sejajar di root.
3. Commit dan push ke branch `main`.
4. Buka **Settings → Pages** pada repository.
5. Pada **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
7. Setelah deployment berhasil, buka URL yang ditampilkan pada halaman Pages. Umumnya berbentuk `https://USERNAME.github.io/REPOSITORY/`.

GitHub Pages akan menggunakan `index.html` pada root sebagai halaman utama. `.nojekyll` disertakan agar file statis dipublikasikan tanpa pemrosesan Jekyll.

## Catatan penting

- Semua path modul pada `index.html` bersifat relatif. Pertahankan nama folder dan nama file agar navigasi tetap bekerja.
- Jangan mengunggah hanya `index.html`; folder `materi-1` dan `materi-2` wajib ikut diunggah.
- GitHub Pages merupakan hosting statis. File HTML dan JavaScript berjalan di browser; tidak ada backend/server-side code.
- Website yang diterbitkan dapat diakses publik. Jangan menyimpan password, token, data pribadi, atau file rahasia di repository.
- Kamera di dalam iframe membutuhkan izin browser dan konteks aman HTTPS/localhost. Pastikan izin kamera diberikan ketika diminta.
- Modul saat ini memuat sebagian library eksternal melalui CDN. Jika CDN tidak dapat diakses, fitur yang bergantung pada library tersebut dapat gagal dimuat.
- Modul 3D dan simulasi adalah media pembelajaran/prototipe; spesifikasi pengawatan dan komponen nyata harus selalu dicocokkan dengan datasheet perangkat yang dipakai.

## Status proyek

Kerangka integrasi telah berisi satu modul PLC (Materi 1) dan empat modul komponen (Materi 2). Halaman integrasi proses conveyor menyeluruh masih merupakan pengembangan lanjutan.
