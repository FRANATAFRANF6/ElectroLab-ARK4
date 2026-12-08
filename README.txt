ELECTROAR LAB - PAKET WEBSITE TERINTEGRASI
==========================================

ISI PAKET
---------
index.html
  Website utama: dashboard, navigasi, dan area untuk memuat modul.

materi-1/plc-omron-cp1h.html
  Modul Materi 1: Omron SYSMAC CP1H - 3D PLC Teardown.

materi-2/inductive-proximity-sensor.html
  Modul Materi 2: Inductive Proximity Sensor 3D Studio.

materi-2/photoelectric-sensor.html
  Modul Materi 2: Photoelectric Sensor Exploded View & Simulation.

materi-2/solenoid-valve.html
  Modul Materi 2: Solenoid Valve 5/2 3D Exploded & Simulation Rev. 2.

materi-2/silinder-pneumatik.html
  Modul Materi 2: Silinder Pneumatik Exploded View & Informasi Komponen.

CARA MENJALANKAN
----------------
1. Ekstrak seluruh isi ZIP ke satu folder, jangan memindahkan file HTML modul keluar dari foldernya.
2. Pastikan struktur folder materi-1 dan materi-2 tetap sama.
3. Untuk melihat dashboard, buka index.html di Chrome atau Edge.
4. Untuk penggunaan fitur kamera/AR, jalankan melalui localhost atau hosting HTTPS. Browser biasanya tidak mengizinkan akses kamera dari file://.
5. Sebagian modul memuat Three.js, Tailwind, atau font dari CDN, sehingga koneksi internet dibutuhkan untuk modul-modul tersebut.

CARA MENJALANKAN MELALUI LOCALHOST (WINDOWS)
---------------------------------------------
Jika Python sudah terpasang:
- Buka folder ElectroAR_Lab_Integrasi.
- Klik address bar File Explorer, ketik cmd, lalu Enter.
- Jalankan: py -m http.server 8000
- Buka Chrome: http://localhost:8000

Jika perintah py tidak tersedia, coba: python -m http.server 8000
Tekan Ctrl+C pada jendela terminal untuk menghentikan server.

CATATAN INTEGRASI
-----------------
Website utama memuat masing-masing modul menggunakan iframe. Kode internal setiap modul tetap terpisah untuk mengurangi benturan CSS/JavaScript dan menjaga fungsi 3D/simulasinya.

Nama file modul sudah diseragamkan. Jika nanti ada revisi baru, ganti file di folder yang sama atau ubah path pada objek MODULES di index.html.

Fitur kamera dalam iframe memerlukan izin camera. Index sudah memberikan atribut allow untuk camera, microphone, fullscreen dan spatial tracking.

STATUS
------
Ini adalah kerangka integrasi awal. Modul Materi 1 dan empat modul Materi 2 dimasukkan dari file HTML yang tersedia. Halaman integrasi sistem otomasi masih berupa penanda tahap pengembangan berikutnya.
