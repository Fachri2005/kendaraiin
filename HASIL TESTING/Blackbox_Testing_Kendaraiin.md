    # Laporan Black-Box Testing — Aplikasi Kendaraiin

## 1. Informasi Umum

| Item | Keterangan |
|---|---|
| Nama Aplikasi | Kendaraiin (Aplikasi Rental Kendaraan) |
| Package | `com.example.myapplication` |
| Platform | Android (Kotlin, minSdk 24, targetSdk 35) |
| Versi | 1.0 (versionCode 1) |
| Metode Pengujian | **Black-Box Testing** (berfokus pada input/output dan perilaku fitur tanpa melihat implementasi internal) |
| Metode Analisis | Analisis statis kode & desain test case (tanpa eksekusi emulator/perangkat) |
| Tanggal Pengujian | 15 Desember 2026 |
| Basis Acuan | Spesifikasi fitur dari struktur layar, navigasi (`nav_graph.xml`), dan alur UI |

> **Catatan Metodologi:** Karena aplikasi membutuhkan emulator Android dan backend PHP pada `10.0.2.2/event_api/`, pengujian dilakukan melalui **review perilaku dari sisi antarmuka dan alur pengguna** terhadap kode sumber. Kolom *Actual Result* diisi berdasarkan hasil pembacaan alur fungsional, bukan observasi runtime perangkat nyata.

## 2. Ruang Lingkup Fitur yang Diuji

1. Login (email/password & mode tamu)
2. Registrasi akun
3. Beranda / Katalog kendaraan (customer & admin)
4. Pencarian dan filter kendaraan
5. Detail kendaraan & halaman toko penyedia
6. Formulir penyewaan kendaraan
7. Riwayat / Tiket penyewaan dan manajemen status
8. Pengelolaan kendaraan oleh admin (tambah, ubah, hapus)
9. Profil dan edit profil
10. Ganti password
11. Pengaturan (notifikasi, bahasa, hapus akun)
12. Sesi login & logout

## 3. Teknik Black-Box yang Digunakan

- **Equivalence Partitioning (EP):** membagi input valid/invalid (mis. email valid vs tidak valid, password ≥6 vs <6 karakter).
- **Boundary Value Analysis (BVA):** nilai batas panjang password (5/6 karakter), durasi sewa (0/1), harga.
- **Decision Table / Rule-based:** kombinasi kondisi validasi formulir.
- **State Transition Testing:** perpindahan status sewa `pending → approved/canceled → completed`.
- **Use Case / Scenario Testing:** alur utama pengguna (login → pilih kendaraan → sewa → riwayat).

## 4. Tabel Test Case Black-Box

Kode status:
- **Sesuai** = perilaku pada kode sesuai dengan expected result (hasil analisis statis).
- **Temuan** = terdapat ketidaksesuaian/risiko yang perlu diperbaiki.

### 4.1 Autentikasi — Login (`MainActivity`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-01 | Login valid | Email & password terisi, kredensial benar | Toast selamat datang, pindah ke `HomeActivity`, sesi tersimpan | Kode memanggil `login()`, observer `user` menampilkan `home_welcome` dan `navigateToHome()` | Sesuai |
| BB-02 | Login field kosong | Email kosong atau password kosong | Toast "field tidak boleh kosong", tidak kirim request | `email.isEmpty() || password.isEmpty()` → Toast `error_empty_fields` lalu return | Sesuai |
| BB-03 | Login kredensial salah | Email/password terisi, server menolak | Toast login gagal | `loginUser` mengembalikan `null` → `error_login_failed` | Sesuai |
| BB-04 | Login saat jaringan error | Perangkat offline / server tidak dapat dijangkau | Toast error jaringan | `UserViewModel` menangkap error → `error_network` | Sesuai |
| BB-05 | Login saat tombol ditekan berulang | Loading aktif | Tombol `Masuk` nonaktif, progress tampil | Observer `isLoading` menonaktifkan tombol & menampilkan progress | Sesuai |
| BB-06 | Masuk sebagai tamu | Tekan tombol Tamu | Masuk beranda dengan peran Customer, sesi tamu tersimpan | `loginAsGuest()` menyimpan user tamu `guest@kendaraiin.com`, role Customer | Sesuai |
| BB-07 | Sesi sudah login | Aplikasi dibuka ulang saat sudah login | Langsung ke `HomeActivity` tanpa tampil form login | `if (userViewModel.isLoggedIn()) navigateToHome()` | Sesuai |
| BB-08 | Buka layar registrasi | Tekan tab daftar | Berpindah ke `RegisterActivity` | Intent ke `RegisterActivity` | Sesuai |

### 4.2 Autentikasi — Registrasi (`RegisterActivity`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-09 | Registrasi valid | Semua field wajib terisi, email valid, password ≥6, konfirmasi cocok | Toast registrasi berhasil, sesi login, pindah ke `HomeActivity` | Validasi lolos → `register()` → otomatis login → `isSuccess` → pindah Home | Sesuai |
| BB-10 | Registrasi field kosong | Salah satu field wajib kosong | Toast field tidak boleh kosong | Pengecekan 7 field → `error_empty_fields` | Sesuai |
| BB-11 | Format email tidak valid | Email `abc` / tanpa `@` | Toast email tidak valid | `Patterns.EMAIL_ADDRESS` gagal → `error_invalid_email` | Sesuai |
| BB-12 | Password terlalu pendek (BVA) | Password 5 karakter | Toast password minimal 6 karakter | `password.length < 6` → `error_password_short` | Sesuai |
| BB-13 | Password pas di batas (BVA) | Password 6 karakter, konfirmasi sama | Registrasi lanjut | `length < 6` bernilai false → lolos | Sesuai |
| BB-14 | Konfirmasi password tidak cocok | Password ≠ konfirmasi | Toast password tidak cocok | `password != confirmPassword` → `error_password_mismatch` | Sesuai |
| BB-15 | Role tidak dipilih | Dropdown role kosong | Default role Customer | `.ifEmpty { getString(R.string.role_customer) }` | Sesuai |
| BB-16 | Email sudah terdaftar | Server menolak registrasi | Toast registrasi gagal | `registerUser` false → `error_register_failed` | Sesuai |
| BB-17 | Pilih tanggal lahir | Klik field tanggal | Muncul DatePickerDialog, hasil format `yyyy-MM-dd` | `DatePickerDialog` mengisi `etBirth` | Sesuai |
| BB-18 | Gender tidak diisi | Field gender kosong | — | **Gender tidak termasuk validasi field wajib** sehingga bisa tersimpan kosong | Temuan |
| BB-19 | Password pendek via spasi | `"      "` (6 spasi) | Dihitung memenuhi panjang | `.trim()` membuat password kosong → tertangkap validasi kosong | Sesuai |

### 4.3 Beranda & Katalog (`HomeFragment`, `EventAdapter`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-20 | Customer melihat katalog | Login role Customer | Hanya kendaraan belum disewa (`!isRegistered`) tampil | Filter `!it.isRegistered` untuk non-admin | Sesuai |
| BB-21 | Admin melihat dasbor | Login role Admin | Dashboard admin tampil, filter customer disembunyikan, hanya kendaraan milik admin | `layoutAdminDashboard` VISIBLE, filter `adminEmail == userEmail` | Sesuai |
| BB-22 | Admin melihat total unit & disewa | Data kendaraan admin tersedia | Angka total unit dan total disewa (`approved`/`pending`) sesuai | `tvTotalUnit` = jumlah filter, `tvTotalRented` = hitungan status | Sesuai |
| BB-23 | Filter tipe kendaraan | Pilih chip Mobil atau Motor | Daftar hanya tipe terpilih | Filter `selectedTypes` case-insensitive | Sesuai |
| BB-24 | Filter rentang harga | Slider min/max diubah | Daftar sesuai rentang harga numerik | Filter `numericPrice in minPrice..maxPrice` | Sesuai |
| BB-25 | Urutkan harga | Pilih rendah→tinggi / tinggi→rendah | Daftar terurut sesuai | `sortedBy` / `sortedByDescending` | Sesuai |
| BB-26 | Reset filter | Tekan Reset | Filter kembali default (0–10.000.000), urutan null | Variabel direset dan daftar diperbarui | Sesuai |
| BB-27 | Tambah/Edit kendaraan admin | Nama & harga terisi | Data dikirim ke API, daftar diperbarui | `addEvent` / `updateEvent` dipanggil | Sesuai |
| BB-28 | Simpan kendaraan tanpa nama/harga | Nama kosong atau harga kosong | Tidak diproses | `if (name.isNotEmpty() && price.isNotEmpty())` | Sesuai |
| BB-29 | Harga berformat | Input `Rp 450.000` | Tersimpan numerik `450000` | Harga dibersihkan regex non-digit | Sesuai |
| BB-30 | Hapus kendaraan | Admin konfirmasi hapus | Data terhapus, daftar refresh | `deleteEvent` lalu callback `refreshData()` | Sesuai |
| BB-31 | Klik item sebagai customer | Pilih kendaraan | Buka `VehicleDetailFragment` | Navigate `navigation_detail` dengan `vehicle_id` | Sesuai |
| BB-32 | Klik item sebagai admin | Pilih kendaraan | Muncul opsi lihat/edit/hapus | Dialog admin options | Sesuai |

### 4.4 Pencarian (`ListFragment`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-33 | Cari nama kendaraan | Ketik `avanza` | Menampilkan kendaraan yang cocok | Filter `name.contains(query, ignoreCase)` | Sesuai |
| BB-34 | Cari tipe kendaraan | Ketik `motor` | Menampilkan tipe motor | Cocokkan `vehicleType` | Sesuai |
| BB-35 | Cari lokasi | Ketik `jakarta` | Menampilkan sesuai lokasi | Cocokkan `location` | Sesuai |
| BB-36 | Pencarian tidak ditemukan | Ketik `xyz` | Empty state tampil | `layoutEmpty` VISIBLE jika hasil kosong | Sesuai |
| BB-37 | Pencarian kosong | Hapus semua teks | Semua kendaraan tersedia tampil | Query kosong dianggap cocok semua | Sesuai |
| BB-38 | Pencarian cepat beruntun | Mengetik cepat | Tidak lag, hasil akhir sesuai input terakhir | Debounce 300ms + batalkan job sebelumnya | Sesuai |
| BB-39 | Tarik untuk refresh | Swipe refresh | Data disinkronkan ulang, indikator berhenti | `fetchEventsFromApi` dipanggil, `isRefreshing=false` | Sesuai |

### 4.5 Detail Kendaraan & Toko (`VehicleDetailFragment`, `ShopFragment`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-40 | Lihat detail kendaraan | Buka detail ID valid | Nama, harga, deskripsi, tipe, transmisi, kursi, lokasi, gambar tampil | `displayVehicle` mengisi seluruh komponen | Sesuai |
| BB-41 | Data API gagal | API error | Fallback data lokal SQLite | `getEventById` lokal dipakai saat gagal | Sesuai |
| BB-42 | Klik sewa saat belum login | Kendaraan tersedia, belum login | Toast harus login, tidak membuka form | Cek `isLoggedIn()` → `error_must_login` | Sesuai |
| BB-43 | Klik sewa customer login | Kendaraan tersedia | Buka form sewa dengan data kendaraan | Navigate `navigation_rental_form` dengan argumen | Sesuai |
| BB-44 | Status pending milik sendiri | Customer yang menyewa | Tombol "Batalkan Sewa" aktif | `isRenter` → update status `canceled` | Sesuai |
| BB-45 | Status pending milik orang lain | Customer lain | Tombol disabled "Sedang Diproses" | Tombol disabled dengan label status processing | Sesuai |
| BB-46 | Status approved | Kendaraan sedang disewa | Tombol disabled "Sedang Disewa" | Tombol disabled label `status_rented` | Sesuai |
| BB-47 | Status canceled | Kendaraan dibatalkan | Tombol "Sewa Sekarang" muncul kembali | `status.isEmpty() \|\| status == "canceled"` | Sesuai |
| BB-48 | Admin approve/reject pending | Admin buka detail pending | Tombol Setujui & Tolak tampil dan berfungsi | `layoutAdminActions` VISIBLE untuk admin saat pending | Sesuai |
| BB-49 | Buka toko penyedia | Tekan tombol kunjungi toko | `ShopFragment` menampilkan profil admin & daftar kendaraannya | Navigate `navigation_shop` dengan `admin_email` | Sesuai |
| BB-50 | Admin toko tidak ditemukan | Nama admin gagal diambil | Fallback "Penyewa Umum" / "Data toko tidak ditemukan" | Fallback text tersedia | Sesuai |
| BB-51 | ID kendaraan tidak valid | `vehicle_id = -1` | Tidak memuat data | `if (vehicleId != -1) loadVehicleData()` | Sesuai |

### 4.6 Formulir Penyewaan (`RentalFormFragment`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-52 | Field kosong | Nama/tanggal/durasi/lokasi kosong | Toast field tidak boleh kosong | Validasi 4 field | Sesuai |
| BB-53 | Tamu mencoba menyewa | Email kosong atau `guest@kendaraiin.com` | Toast harus login, tidak kirim sewa | Cek email kosong/guest → `error_must_login` | Sesuai |
| BB-54 | Durasi diisi angka | Durasi `3`, harga `450000` | Total = `1.350.000` | `duration * vehiclePrice` diformat | Sesuai |
| BB-55 | Durasi bukan angka / kosong | Input `abc` | Total `0` tanpa crash | `toLongOrNull() ?: 0` | Sesuai |
| BB-56 | Durasi 0 (BVA) | Durasi `0` | — | **Tidak ada validasi durasi > 0**, rentang null diterima lalu API dipanggil | Temuan |
| BB-57 | Pilih tanggal mulai | Klik field tanggal | DatePicker, tanggal sebelum hari ini tidak bisa dipilih | `minDate = calendar.timeInMillis` | Sesuai |
| BB-58 | Sewa berhasil | Semua valid & server sukses | Toast sukses, kembali ke Home | `rentalSuccess` → Toast + popBackStack | Sesuai |
| BB-59 | Sewa gagal server | Server menolak | Toast error server | `error_server_unavailable` | Sesuai |
| BB-60 | Tombol back | Tekan tombol kembali | Kembali ke layar sebelumnya | `findNavController().navigateUp()` | Sesuai |

### 4.7 Riwayat / Tiket (`TicketFragment`)

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-61 | Customer lihat riwayat | Login customer | Hanya penyewaan milik email sendiri | Filter `renterEmail == userEmail` | Sesuai |
| BB-62 | Admin lihat riwayat | Login admin | Hanya penyewaan pada kendaraan milik admin dengan status terisi | Filter `adminEmail == userEmail && status.isNotEmpty()` | Sesuai |
| BB-63 | Filter tab Semua | Tekan chip Semua | Semua status tampil | `currentStatusFilter = "semua"` | Sesuai |
| BB-64 | Filter per status | Pilih Pending/Active/Finished/Canceled | Hanya status terpilih tampil | Cocokkan `effectiveStatus` | Sesuai |
| BB-65 | Riwayat kosong | Tidak ada data cocok | Empty state tampil, list disembunyikan | `layoutEmpty` VISIBLE, `rvTicket` GONE | Sesuai |
| BB-66 | Admin setujui pengajuan | Tekan Setujui pada item pending | Status berubah `approved`, data refresh | `updateRentalStatus(..., "approved", email)` | Sesuai |
| BB-67 | Admin tolak / Customer batalkan | Tekan Tolak/Batal | Status berubah `canceled` | Update status `canceled` | Sesuai |
| BB-68 | Status otomatis selesai | Approved & tanggal mulai + durasi sudah lewat | Status efektif menjadi `completed` | `Event.calculateStatus()` cek `Date().after(start+duration)` | Sesuai |
| BB-69 | Tarik untuk refresh | Swipe refresh | Data dimuat ulang | `loadData()` | Sesuai |

### 4.8 Profil, Edit Profil, Ganti Password

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-70 | Tampil profil | Buka tab Profil | Nama & email sesi tampil, lalu diperbarui dari API | Data sesi awal + observer `user` | Sesuai |
| BB-71 | Edit profil valid | Nama baru terisi | Toast berhasil, kembali ke profil, sesi diperbarui | `updateUser` sukses → Toast + navigateUp | Sesuai |
| BB-72 | Edit profil nama kosong | Nama kosong | Toast field tidak boleh kosong | Cek `newName.isNotEmpty() && email != null` | Sesuai |
| BB-73 | Edit profil ganti foto | Pilih gambar galeri | Gambar tampil & URI tersimpan | `OpenDocument` + persist permisi + Glide | Sesuai |
| BB-74 | Izin gambar ditolak | Gagal ambil izin URI | Toast error izin gambar, tidak crash | Catch exception → `error_image_permission` | Sesuai |
| BB-75 | Ganti password kosong | Salah satu field kosong | Toast field kosong | Validasi 3 field | Sesuai |
| BB-76 | Ganti password baru pendek (BVA) | Password baru 5 karakter | Toast minimal 6 karakter | `newPass.length < 6` | Sesuai |
| BB-77 | Konfirmasi password baru beda | Baru ≠ konfirmasi | Toast tidak cocok | `newPass != confirmPass` | Sesuai |
| BB-78 | Password saat ini salah | Server tolak | Toast password saat ini salah | Respons gagal → `error_current_password_wrong` | Sesuai |
| BB-79 | Ganti password berhasil | Semua valid & server sukses | Toast berhasil, kembali | `isSuccess` → Toast + navigateUp | Sesuai |
| BB-80 | Ganti password tanpa sesi | Email sesi null | Toast harus login, keluar halaman | Guard `getUserEmail() == null` → navigateUp | Sesuai |

### 4.9 Pengaturan, Notifikasi, Bahasa, Hapus Akun

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-81 | Toggle notifikasi mati | Switch dimatikan | Preferensi tersimpan, toast nonaktif | Simpan `notifications_enabled=false` | Sesuai |
| BB-82 | Toggle notifikasi nyala | Switch dinyalakan | Preferensi tersimpan, toast aktif | Simpan `true` | Sesuai |
| BB-83 | Notifikasi baru untuk admin | Ada rental pending baru dari server | Notifikasi lokal muncul (jika izin ada & notif aktif) | `checkAndNotify` cek role Admin & count pending baru | Sesuai |
| BB-84 | Notifikasi disetujui untuk customer | Rental customer berubah approved | Notifikasi lokal muncul | Cek role Customer, email cocok, approved baru | Sesuai |
| BB-85 | Notifikasi saat izin ditolak (Android 13+) | Izin POST_NOTIFICATIONS tidak diberikan | Tidak crash, notifikasi tidak tampil | Cek permission sebelum notify | Sesuai |
| BB-86 | Ubah bahasa ke English | Pilih English | Semua layar berbahasa Inggris, aplikasi restart ke Home | `LocaleHelper.setLocale` + restart `HomeActivity` | Sesuai |
| BB-87 | Ubah bahasa ke Indonesia | Pilih Indonesia | Bahasa Indonesia diterapkan | Kode `id` dinormalisasi ke `in` | Sesuai |
| BB-88 | Hapus akun — batal | Tekan Batal pada konfirmasi | Akun tidak terhapus | Tombol negatif null listener | Sesuai |
| BB-89 | Hapus akun — setuju | Tekan Hapus pada konfirmasi | Akun terhapus, sesi logout, kembali ke Login | `deleteAccount` sukses → logout → MainActivity | Sesuai |
| BB-90 | Logout | Tekan Logout di profil | Sesi dibersihkan, kembali ke Login | `logout()` + intent `MainActivity` clear task | Sesuai |
| BB-91 | Badge notifikasi ticket (customer) | Ada rental approved belum dilihat | Badge muncul jumlah approved baru; hilang setelah buka tab Tiket | `updateBadge` & `markNotificationsAsSeen` | Sesuai |
| BB-92 | Badge notifikasi ticket (admin) | Ada rental pending | Badge jumlah pending tampil | Hitungan pending kendaraan admin | Sesuai |

### 4.10 Kasus Non-Fungsional Terkait Perilaku

| ID | Skenario | Input / Kondisi | Expected Result | Actual Result (analisis) | Status |
|---|---|---|---|---|---|
| BB-93 | Koneksi backend | Aplikasi dijalankan pada emulator | Terhubung ke `http://10.0.2.2/event_api/` | Konstanta `BASE_URL` memiliki **spasi di awal** (`" http://10.0.2.2/event_api/"`) → berisiko `IllegalArgumentException` saat inisialisasi Retrofit | Temuan |
| BB-94 | Rotasi layar saat pesan error/sukses | Putar perangkat | Event tidak diproses dua kali | Menggunakan `EventWrapper.getContentIfNotHandled()` | Sesuai |
| BB-95 | Tidak ada koneksi saat buka Beranda | Offline, data lokal tersedia | Data lokal tetap tampil, toast error jaringan | Data lokal dimuat lebih dulu, error ditangani | Sesuai |

## 5. Ringkasan Hasil

| Kategori | Jumlah |
|---|---|
| Total Test Case | 95 |
| Sesuai (analisis statis) | 92 |
| Temuan / Perlu Perbaikan | 3 |

### Daftar Temuan
1. **BB-18 — Gender tidak wajib:** `RegisterActivity` tidak memasukkan `gender` ke validasi field wajib sehingga data gender bisa kosong.
2. **BB-56 — Durasi sewa 0 diterima:** `RentalFormFragment` tidak memvalidasi durasi > 0; input `0` atau negatif tetap dikirim ke API.
3. **BB-93 — BASE_URL tidak valid:** `RetrofitClient.BASE_URL` diawali spasi yang berpotensi menggagalkan inisialisasi Retrofit/OkHttp.

### Catatan Tambahan (Risiko)
- `android:usesCleartextTraffic="true"` mengizinkan HTTP tanpa enkripsi (risiko keamanan data).
- `build.gradle.kts` menyimpan password keystore dan alias secara hardcoded.
- `versionCode` masih `1` dan belum ada mekanisme migrasi versi aplikasi.

## 6. Kesimpulan

Berdasarkan analisis black-box terhadap 95 skenario fungsional, sebagian besar alur utama aplikasi Kendaraiin (login, registrasi, katalog, pencarian/filter, penyewaan, manajemen status, profil, pengaturan, notifikasi, dan multi-bahasa) sudah memiliki perilaku yang sesuai dengan kebutuhan fungsional. Ditemukan 3 temuan pada sisi validasi input dan konfigurasi jaringan yang disarankan untuk diperbaiki sebelum rilis produksi. Pengujian black-box ini perlu dilanjutkan dengan eksekusi pada emulator/perangkat nyata dan backend aktif untuk validasi hasil aktual runtime.
