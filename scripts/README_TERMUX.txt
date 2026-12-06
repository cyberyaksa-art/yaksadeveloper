LEGEND OF THE VILLAGE - ANDROID PROJECT

PENTING:
- Ini adalah proyek Android WebView lokal, bukan Unity.
- Min Android 7.0 (API 24), landscape, package com.yaksa.legend.
- Game HTML dimasukkan ke app/src/main/assets/index.html.
- Three.js perlu disimpan sebagai app/src/main/assets/js/three.min.js. Workflow GitHub akan mengunduhnya saat build.
- Firebase tetap memerlukan internet untuk fitur multiplayer. Bagian game single-player dan Three.js lokal dapat dimuat tanpa internet.
- Build awal memakai debug signing otomatis untuk pengujian. Untuk APK release dengan kunci permanen, buat keystore sendiri dan simpan rahasia dengan aman.

LANGKAH TERMUX:
1. Ekstrak ZIP ini ke ~/LegendOfTheVillage.
2. cd ~/LegendOfTheVillage
3. Buat repo GitHub dan push folder ini.
4. Buka tab Actions di GitHub, jalankan workflow "Build Legend of the Village APK".
5. Unduh artifact APK hasil build.

PERINTAH SALIN FILE HTML JIKA PERLU:
cp ~/storage/downloads/Legend_of_the_Village_Yaksa_VideoLoading_FULLSCREEN.html app/src/main/assets/index.html
Kemudian pastikan tag Three.js di HTML menggunakan: js/three.min.js
