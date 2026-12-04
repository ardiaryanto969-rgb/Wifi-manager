# WiFi Manager Offline

Proyek Android ringan (WebView lokal) untuk pencatatan pelanggan WiFi. Semua antarmuka disimpan di `app/src/main/assets/index.html`, dan data disimpan di localStorage perangkat melalui WebView. Aplikasi tidak meminta izin internet dan tidak mengirim data ke server.

## Fitur
- Data pelanggan: nama, alamat, nomor HP, tarif bulanan; jatuh tempo tetap setiap tanggal 25
- Status pembayaran bulan berjalan dan catatan pembayaran
- Daftar tagihan belum dibayar dan total tunggakan bulan berjalan
- Penagihan WhatsApp dengan bulan/tahun dan tanggal pengingat otomatis, jatuh tempo tanggal 25; pengguna menekan Kirim di WhatsApp
- Catatan pengeluaran
- Ringkasan pelanggan, pemasukan, pengeluaran, dan selisih
- Ekspor/impor backup JSON

## Membuat APK
1. Pasang Android Studio di komputer.
2. Ekstrak ZIP ini.
3. Android Studio > Open > pilih folder `WiFiManagerOffline`.
4. Tunggu Gradle Sync. Pastikan Android SDK Platform 35 terpasang (atau ubah `compileSdk` ke SDK yang tersedia).
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug biasanya tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan
- Proyek ini adalah source project Android, belum berupa APK terkompilasi.
- Untuk menghindari kehilangan data, buka tab Backup dan unduh backup secara berkala.
- Menghapus aplikasi/data aplikasi dapat menghapus data lokal yang belum dicadangkan.

## Penagihan WhatsApp
Tombol 'Tagih via WhatsApp' membuka chat WhatsApp dengan nomor pelanggan dan pesan pengingat yang sudah terisi. Pengiriman tetap perlu dikonfirmasi dengan menekan tombol Kirim di WhatsApp. Isi nomor HP pelanggan dengan nomor WhatsApp aktif.

## Aturan jatuh tempo
- Semua pelanggan memiliki tanggal jatuh tempo tetap pada tanggal 25 setiap bulan.
- Bulan dan tahun tagihan serta tanggal pembuatan pengingat WhatsApp mengikuti tanggal HP saat tombol penagihan ditekan.
- Setelah tanggal 25 dan pelanggan belum membayar, status ditampilkan sebagai TERLAMBAT.
