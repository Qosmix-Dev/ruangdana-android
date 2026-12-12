# RuangDana Android (APK dari HP)

Paket ini membungkus file HTML RuangDana menggunakan Capacitor. APK dibuat secara online melalui GitHub Actions, jadi tidak perlu Android Studio di HP.

## Isi folder
- `www/index.html` : aplikasi RuangDana.
- `package.json` : dependensi Capacitor.
- `capacitor.config.json` : nama aplikasi dan ID paket.
- `.github/workflows/android.yml` : perintah build APK otomatis.

## Cara build hanya dari HP Android

1. Ekstrak ZIP ini menggunakan ZArchiver atau pengelola berkas.
2. Buka https://github.com di Chrome dan masuk/daftar akun.
3. Buat repository baru bernama `ruangdana-android`. Pilih Public atau Private sesuai keinginan.
4. Unggah isi proyek ke repository dengan struktur folder yang sama:
   - `package.json` di folder utama.
   - `capacitor.config.json` di folder utama.
   - folder `www` beserta `index.html`.
   - folder `.github/workflows` beserta `android.yml`.
   Jika unggah folder tersembunyi `.github` sulit dari HP, buat file baru di GitHub dengan nama `.github/workflows/android.yml`, lalu tempel isi file `android.yml` dari ZIP.
5. Pastikan branch bernama `main`.
6. Buka tab **Actions** pada repository. Jika diminta, pilih **I understand my workflows, go ahead and enable them**.
7. Workflow **Build RuangDana APK** akan berjalan otomatis setelah file diunggah. Bisa juga pilih workflow itu lalu tekan **Run workflow**.
8. Tunggu sampai status berwarna hijau / **Success**.
9. Buka hasil run yang sukses, cari bagian **Artifacts**, lalu unduh `RuangDana-APK`.
10. Ekstrak ZIP hasil unduhan. Di dalamnya ada `app-debug.apk`. Ketuk file tersebut untuk memasang aplikasi.

## Catatan penting
- APK ini adalah build debug untuk uji coba dan pemasangan pribadi, bukan rilis Play Store.
- Android mungkin meminta izin **Install unknown apps** untuk browser atau aplikasi pengelola berkas yang digunakan.
- Versi ini sudah memuat konfigurasi Firebase Web, login Google melalui popup, dan sinkronisasi data aplikasi ke Cloud Firestore pada dokumen `users/{uid}/ruangdana/main`.
- Sebelum uji login, buka Firebase Console → Authentication → Settings → Authorized domains, lalu pastikan domain tempat aplikasi web dijalankan sudah terdaftar. Jangan menguji login dari alamat `file://`.
- Login Google pada paket ini ditujukan untuk pengujian melalui browser web yang memakai domain terdaftar. Login native di dalam APK Capacitor memerlukan integrasi plugin autentikasi Android tersendiri; jangan anggap login APK sudah teruji atau siap sebelum tahap native itu selesai.
- Saat pertama kali login, data lokal pada perangkat/browser tersebut akan disalin ke Firestore jika akun belum memiliki data cloud. Jika akun sudah memiliki data cloud, data cloud akan dimuat dan menggantikan data lokal yang sedang terbuka. Gunakan akun yang benar dan jangan berganti akun untuk menggabungkan data secara otomatis.
- Sinkronisasi memerlukan internet. Setelah ada perubahan, status pada halaman Akun akan menunjukkan apakah data sudah tersimpan di cloud.
- Firebase Web API key di HTML adalah konfigurasi client publik, bukan password. Jangan pernah memasukkan service-account JSON atau private key ke dalam aplikasi atau repository.
- Jangan unggah file rahasia seperti service-account JSON atau private key ke repository.
- ID aplikasi saat ini `com.ruangdana.app`. Jangan mengubahnya setelah aplikasi dipakai menyimpan data kecuali memang ingin membuat identitas aplikasi baru.

IDENTITAS VISUAL RUANGDANA
- Ikon aplikasi Android: resources/icon.png (logo RuangDana dari gambar kedua yang kamu kirim).
- Logo aplikasi pada loading screen: www/assets/ruangdana-logo.png.
- Logo developer QOSMIX (Q Saturnus): www/assets/qosmix-logo.png.
- Loading screen otomatis menghilang setelah halaman selesai dimuat.
- Nama aplikasi Android: RuangDana.
Jika mengganti logo aplikasi, ganti resources/icon.png lalu jalankan ulang workflow GitHub Actions.
- Splash screen native Android: resources/splash.png.
