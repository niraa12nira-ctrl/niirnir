MY FINANCE — PAKET WEBSITE & ANDROID

Isi paket:
- index.html: aplikasi keuangan responsif (ringkasan, transaksi, anggaran, tabungan, utang/piutang, kalender, laporan, mode gelap).
- manifest.webmanifest + sw.js: dukungan PWA setelah di-host menggunakan HTTPS.
- Backup/restore JSON.

PENYIMPANAN:
Versi ini menyimpan data secara lokal pada browser/perangkat. Data tetap ada saat browser ditutup, tetapi tidak otomatis tersinkron antara HP dan laptop. Gunakan tombol Backup secara berkala. Untuk sinkronisasi lintas perangkat dibutuhkan database online + login, misalnya Supabase/Firebase, dengan konfigurasi akun pemilik.

WEBSITE:
Upload ketiga file ke hosting statis HTTPS (GitHub Pages, Netlify, atau Vercel). Buka URL HTTPS di Android Chrome, menu ⋮ > Install app / Add to Home screen.

APK:
Paket ini belum berupa APK siap pasang. Ini adalah sumber web yang dapat dibungkus menjadi APK melalui Capacitor + Android Studio:
1) Install Node.js LTS dan Android Studio.
2) Buat proyek Capacitor: npm init -y
   npm install @capacitor/core @capacitor/cli
   npx cap init "MY FINANCE" "com.myfinance.app" --web-dir=www
3) Buat folder www, salin index.html, manifest.webmanifest, sw.js ke dalamnya.
4) npm install @capacitor/android
   npx cap add android
   npx cap open android
5) Di Android Studio pilih Build > Generate Signed Bundle / APK > APK.
Untuk APK publik, simpan signing key dengan aman. Hubungkan database cloud sebelum memakai data yang perlu sinkron lintas perangkat.
