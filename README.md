# ElectroAR Lab

Media pembelajaran Kelompok 4 untuk materi **Pemrograman PLC dan Sistem Otomasi Industri** serta **Instalasi Sensor dan Aktuator Industri**.

Halaman utama adalah `index.html`. Setiap materi disimpan sebagai file HTML terpisah dan ditampilkan dari halaman utama melalui `iframe` agar gaya, pustaka, dan JavaScript masing-masing modul tidak saling berbenturan.

## Isi website

- `materi-1/plc-omron-cp1h.html` — model edukatif Omron SYSMAC CP1H, uraian komponen, contoh simulasi masukan-keluaran, serta pemindaian QR untuk membuka model pada pratinjau kamera.
- `materi-2/inductive-proximity-sensor.html` — model WebGL sensor induktif M12, uraian komponen, dan simulasi deteksi target logam.
- `materi-2/photoelectric-sensor.html` — visualisasi perspektif berbasis Canvas 2D dan simulasi sensor fotoelektrik diffuse-reflective.
- `materi-2/solenoid-valve.html` — model WebGL katup solenoid 5/2 dan skema isometrik aliran pneumatik.
- `materi-2/silinder-pneumatik.html` — model WebGL silinder pneumatik kerja ganda, tampilan terurai, dan simulasi gerak.
- `assets/electroar-module.css` — aturan tampilan bersama untuk menjaga konsistensi antarmodul.

## Catatan ketepatan media

- Model 3D merupakan visualisasi pembelajaran, bukan gambar CAD manufaktur.
- Modul fotoelektrik menggunakan gambar perspektif Canvas 2D; bukan model WebGL 3D.
- Skema aliran katup dan silinder pada modul solenoid merupakan ilustrasi SVG, bukan pengujian pneumatik fisik.
- Pemindaian QR pada modul PLC hanya memicu tampilan model pada pratinjau kamera. Pelacakan posisi dan orientasi marker (image tracking) belum diterapkan.
- Tegangan, tipe output, urutan port, pengawatan, dan material harus dicocokkan dengan nomor model serta datasheet perangkat yang benar-benar digunakan.
- Simulasi tidak menggantikan pengukuran, instalasi, atau pengujian perangkat nyata.

## Menjalankan secara lokal

Buka folder ini melalui server lokal (contoh: `python -m http.server 8000`) lalu akses `http://localhost:8000`. Server lokal diperlukan untuk beberapa fitur browser, terutama akses kamera. Koneksi internet dibutuhkan untuk pustaka yang dimuat dari CDN.

## Publikasi

Struktur ini disiapkan untuk GitHub Pages dengan sumber `main` dan folder `/(root)`. Pastikan `index.html`, `.nojekyll`, folder `assets`, `materi-1`, dan `materi-2` berada pada root repository.
