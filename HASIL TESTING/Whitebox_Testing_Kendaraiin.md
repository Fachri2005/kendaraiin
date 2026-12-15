# Laporan White-Box Testing — Aplikasi Kendaraiin

## 1. Informasi Umum

| Item | Keterangan |
|---|---|
| Nama Aplikasi | Kendaraiin (Aplikasi Rental Kendaraan) |
| Package | `com.example.myapplication` |
| Platform | Android (Kotlin), minSdk 24, targetSdk 35 |
| Versi | 1.0 (versionCode 1) |
| Metode Pengujian | **White-Box Testing** (berfokus pada struktur internal, alur logika, percabangan, dan cakupan kode) |
| Metode Analisis | Analisis statis kode sumber + perhitungan Cyclomatic Complexity + desain basis path (tanpa eksekusi runtime) |
| Tanggal Pengujian | 15 Desember 2026 |
| Total File Sumber Utama | 25 file Kotlin produksi |

> **Catatan Metodologi:** Pengujian dilakukan dengan membaca kode sumber dan menghitung jalur eksekusi secara statis. Tidak ada eksekusi unit test aplikasi karena proyek hanya memiliki `ExampleUnitTest` bawaan template (`2 + 2 = 4`).

## 2. Dasar Teori yang Digunakan

- **Statement Coverage:** persentase pernyataan yang dieksekusi.
- **Branch/Decision Coverage:** persentase cabang `if`, `when`, `catch`, loop yang dieksekusi.
- **Basis Path Testing:** menguji setiap jalur independen berdasarkan Cyclomatic Complexity.
- **Rumus Cyclomatic Complexity (McCabe):**

  `V(G) = P + 1`

  dengan `P` = jumlah titik keputusan (decision point). Dalam laporan ini:
  - setiap `if` / `when` branch (di luar default) / `catch` / loop dihitung 1;
  - setiap operator logika `&&` / `||` di dalam kondisi juga dihitung 1 (untuk mempertimbangkan condition coverage).

Kategori risiko kompleksitas:
- **Rendah:** `V(G) ≤ 4`
- **Sedang:** `5 ≤ V(G) ≤ 10`
- **Tinggi:** `V(G) ≥ 11`

## 3. Ringkasan Cyclomatic Complexity Fungsi Kunci

| No | File : Baris | Fungsi | Titik Keputusan (P) | V(G) = P+1 | Kategori |
|---|---|---|---|---:|---|
| 1 | `MainActivity.kt:25-72` | `onCreate` (alur login & navigasi) | 4 | 5 | Sedang |
| 2 | `RegisterActivity.kt:55-99` | Listener submit registrasi (tingkat `if`) | 4 | 5 | Sedang |
| 3 | `RegisterActivity.kt:55-99` | Listener submit registrasi (dekomposisi 7 kondisi `\|\|`) | 10 | 11 | Tinggi |
| 4 | `UserRepository.kt:27-40` | `loginUser` | 3 | 4 | Rendah |
| 5 | `UserViewModel.kt:26-51` | `login` | 4 | 5 | Sedang |
| 6 | `UserViewModel.kt:53-83` | `register` | 4 | 5 | Sedang |
| 7 | `Event.kt:51-77` | `calculateStatus` | 11 | 12 | Tinggi |
| 8 | `EventViewModel.kt:37-82` | `fetchEventsFromApi` | 10 | 11 | Tinggi |
| 9 | `EventViewModel.kt:132-158` | `updateRentalStatus` | 6 | 7 | Sedang |
| 10 | `EventViewModel.kt:160-182` | `rentVehicle` | 4 | 5 | Sedang |
| 11 | `EventRepository.kt:21-50` | `saveEventsToLocal` | 1 | 2 | Rendah |
| 12 | `EventRepository.kt:97-109` | `rentVehicleLocal` | 0 | 1 | Rendah |
| 13 | `HomeFragment.kt:116-146` | `updateVehicleList` | 7 | 8 | Sedang |
| 14 | `ListFragment.kt:129-164` | `applyFilter` | 6 | 7 | Sedang |
| 15 | `RentalFormFragment.kt:109-133` | Listener konfirmasi sewa | 4 | 5 | Sedang |
| 16 | `TicketFragment.kt:77-103` | `applyFilters` | 4 | 5 | Rendah |
| 17 | `VehicleDetailFragment.kt:126-170` | Logika visibilitas aksi detail | 7 | 8 | Sedang |
| 18 | `LocaleHelper.kt:21-37` | `updateResources` | 1 | 2 | Rendah |
| 19 | `NotificationHelper.kt:38-67` | `showNotification` | 3 | 4 | Rendah |
| 20 | `EventWrapper.kt:15-22` | `getContentIfNotHandled` | 1 | 2 | Rendah |
| 21 | `Event.kt:44-49` | `effectiveStatus` (getter) | 1 | 2 | Rendah |
| 22 | `Event.kt:79-84` | `numericPrice` (getter) | 1 | 2 | Rendah |

Fungsi dengan kompleksitas **Tinggi** (prioritas pengujian white-box):
1. `Event.calculateStatus` (`Event.kt:51-77`)
2. `EventViewModel.fetchEventsFromApi` (`EventViewModel.kt:37-82`)
3. `RegisterActivity` submit listener (`RegisterActivity.kt:55-99`)

## 4. Detail Basis Path Testing

### 4.1 `UserRepository.loginUser` — `UserRepository.kt:27-40`

**Struktur keputusan:**
- D1 (baris 30): `if (response.isSuccessful)`
- D2 (baris 32): `if (body?.success == true)`
- D3 (baris 36): `catch (e: Exception)`

`V(G) = 3 + 1 = 4` → 4 basis path.

| Path | Jalur | Hasil |
|---|---|---|
| P1 | 27 → 29 → 30 (true) → 32 (true) → 32 | Mengembalikan `body.data` (User) |
| P2 | 27 → 29 → 30 (true) → 32 (false) → 32 | Mengembalikan `null` |
| P3 | 27 → 29 → 30 (false) → 34 | Mengembalikan `null` |
| P4 | 27 → 29 → 36 (catch) → 38 | Mencatat log, mengembalikan `null` |

**Test case whitebox:**
| ID | Path | Input / Mock | Expected |
|---|---|---|---|
| WB-01 | P1 | HTTP 200, `success=true`, `data=User` | Mengembalikan objek User |
| WB-02 | P2 | HTTP 200, `success=false` | Mengembalikan `null` |
| WB-03 | P3 | HTTP 500 (`isSuccessful=false`) | Mengembalikan `null` |
| WB-04 | P4 | Lempar exception (mis. IOException) | Mengembalikan `null` tanpa crash |

### 4.2 `UserViewModel.login` — `UserViewModel.kt:26-51`

**Struktur keputusan:**
- D1 (31): `if (result != null)`
- D2 (38): `catch (e: IOException)`
- D3 (41): `catch (e: HttpException)`
- D4 (44): `catch (e: Exception)`

`V(G) = 4 + 1 = 5` → 5 basis path.

| Path | Jalur | Aksi |
|---|---|---|
| P1 | 26 → 28 → 30 → 31 (true) → 32-34 | Simpan sesi, `_user` = result, `_error` = null |
| P2 | 26 → 28 → 30 → 31 (false) → 36 | `_error` = `error_login_failed` |
| P3 | 26 → 28 → 30 → 38 (IOException) → 40 | `_error` = `error_network` |
| P4 | 26 → 28 → 30 → 41 (HttpException) → 43 | `_error` = `error_server_unavailable` |
| P5 | 26 → 28 → 30 → 44 (Exception) → 46 | `_error` = `error_login_failed` |

**Test case whitebox:**
| ID | Path | Input / Kondisi | Expected |
|---|---|---|---|
| WB-05 | P1 | Repository mengembalikan User | `isLoading` true→false, sesi tersimpan, `user` terisi |
| WB-06 | P2 | Repository mengembalikan null | `error` = `error_login_failed` |
| WB-07 | P3 | Repository melempar `IOException` | `error` = `error_network` |
| WB-08 | P4 | Repository melempar `HttpException` | `error` = `error_server_unavailable` |
| WB-09 | P5 | Repository melempar `RuntimeException` | `error` = `error_login_failed` |

> Catatan: karena `UserRepository.loginUser` menangkap `Exception` di dalam dirinya (`UserRepository.kt:36`), jalur P3/P4/P5 pada `UserViewModel.login` sulit tercapai kecuali `saveLoginSession` atau mock repository melempar exception. Ini indikasi **redundansi penanganan error** (defensive coding berlapis).

### 4.3 `RegisterActivity` submit listener — `RegisterActivity.kt:55-99`

**Titik keputusan (tingkat `if`):**
- D1 (67): field wajib kosong
- D2 (73): format email tidak valid
- D3 (78): password < 6 karakter
- D4 (83): password ≠ konfirmasi

`V(G) = 4 + 1 = 5` → 5 basis path utama:

| Path | Jalur | Hasil |
|---|---|---|
| P1 | D1 true → 69-70 | Toast `error_empty_fields`, return |
| P2 | D1 false → D2 true → 74-75 | Toast `error_invalid_email`, return |
| P3 | D1-D2 false → D3 true → 79-80 | Toast `error_password_short`, return |
| P4 | D1-D3 false → D4 true → 84-85 | Toast `error_password_mismatch`, return |
| P5 | Semua false → 88-98 | Buat `User`, panggil `userViewModel.register(newUser)` |

Jika operator `||` pada D1 didekomposisi (7 operand → 6 operator), maka `V(G) = 10 + 1 = 11`. Ini menunjukkan **kondisi majemuk yang padat**;

**Test case whitebox:**
| ID | Path | Input | Expected |
|---|---|---|---|
| WB-10 | P1 | Semua kosong | Toast field kosong, tidak ada panggilan `register` |
| WB-11 | P2 | Email `bukan-email` | Toast email tidak valid |
| WB-12 | P3 | Password `12345` | Toast password minimal 6 |
| WB-13 | P4 | Password `123456`, konfirmasi `123457` | Toast password tidak cocok |
| WB-14 | P5 | Semua valid | `register()` dipanggil dengan objek User lengkap |
| WB-15 | P1 varian | Hanya `confirmPassword` kosong | Masuk P1 (membuktikan cakupan OR) |
| WB-16 | P1 varian | Hanya `etBirth` kosong | Masuk P1 |
| WB-17 | P1 varian | Hanya `emergencyPhone` kosong | Masuk P1 |

> Temuan whitebox: variabel `gender` (baris 60) tidak pernah divalidasi, sehingga nilai kosong tetap lolos ke objek `User`.

### 4.4 `RentalFormFragment` konfirmasi sewa — `RentalFormFragment.kt:109-133`

**Titik keputusan:**
- D1 (115): field kosong
- D2 (125): `userEmail.isEmpty() || userEmail == "guest@kendaraiin.com"` → 2 titik (if + `||`)
- D3 (130): `vehicleId != -1`

`V(G) = 4 + 1 = 5` → 5 basis path.

| Path | Jalur | Hasil |
|---|---|---|
| P1 | D1 true → 116-117 | Toast field kosong, return |
| P2 | D1 false → D2 (email kosong) true → 126-127 | Toast harus login, return |
| P3 | D1 false → D2 (email guest) true → 126-127 | Toast harus login, return |
| P4 | D1-D2 false → D3 false (`vehicleId == -1`) | Tidak ada panggilan `rentVehicle` (silent) |
| P5 | D1-D2 false → D3 true | `rentVehicle(vehicleId, email, startDate, duration, pickup)` dipanggil |

**Test case whitebox:**
| ID | Path | Input | Expected |
|---|---|---|---|
| WB-18 | P1 | Lokasi kosong | Toast field kosong |
| WB-19 | P2 | Email sesi kosong | Toast harus login |
| WB-20 | P3 | Email `guest@kendaraiin.com` | Toast harus login |
| WB-21 | P4 | Email valid, `vehicleId = -1` | Tidak terjadi request sewa |
| WB-22 | P5 | Email valid, `vehicleId = 1`, semua field valid | `rentVehicle` dipanggil |

> Temuan whitebox: `durationStr` dikonversi dengan `toIntOrNull() ?: 0` (baris 120) tanpa pengecekan `duration > 0`, dan path P4 (`vehicleId == -1`) tidak memberikan umpan balik ke pengguna (silent failure).

### 4.5 `Event.calculateStatus` — `Event.kt:51-77`

**Titik keputusan:**
- D1 (53): `if (renterEmail.isNullOrEmpty())`
- D2-D5 (55-61): `when (s)` → 4 cabang non-default (`approved`, `canceled`, `completed`, `pending`)
- D6-D8 (63): `if (baseStatus == "approved" && !rentalStartDate.isNullOrEmpty() && rentalDuration != null)` → `if` + 2 `&&`
- D9 (67): `if (startDate != null)`
- D10 (72): `if (Date().after(calendar.time))`
- D11 (74): `catch (e: Exception)`

`V(G) = 11 + 1 = 12` → 12 basis path (kategori **Tinggi**).

**Cabang utama yang harus diuji:**

| ID | Kondisi | Expected `effectiveStatus` |
|---|---|---|
| WB-23 | `renterEmail` null/kosong | `""` |
| WB-24 | Status `"approved"` / `"1"` / `"setuju"` / `"sukses"` / `"berhasil"` / `"active"` | `"approved"` (jika belum kedaluwarsa) |
| WB-25 | Status `"canceled"` / `"2"` / `"rejected"` / `"tolak"` / `"batal"` | `"canceled"` |
| WB-26 | Status `"completed"` / `"3"` / `"finished"` / `"selesai"` | `"completed"` |
| WB-27 | Status `"pending"` / `"0"` / `"menunggu"` / `"wait"` / `""` | `"pending"` |
| WB-28 | Status tidak dikenal mis. `"xyz"` | `"xyz"` (else) |
| WB-29 | `approved`, tanggal mulai + durasi sudah lewat | `"completed"` |
| WB-30 | `approved`, tanggal mulai + durasi belum lewat | `"approved"` |
| WB-31 | `approved`, `rentalStartDate` kosong / `rentalDuration` null | `"approved"` (skip blok tanggal) |
| WB-32 | `approved`, format tanggal tidak valid | Exception ditangkap → tetap `"approved"` |
| WB-33 | `rentalStartDate` valid tapi `startDate == null` | Tidak masuk blok `calendar` → `"approved"` |

> Catatan: terdapat caching `_cachedStatus` (`Event.kt:41,44-49`). Karena `Event` adalah `data class`, nilai cache `@Transient` dapat memengaruhi konsistensi jika objek di-`copy()` tanpa reset; hasil `copy()` membuat instance baru sehingga `_cachedStatus` bernilai null (aman), namun perubahan manual field tidak mungkin karena `val`. Pengujian sebaiknya memverifikasi bahwa `effectiveStatus` stabil untuk objek yang sama.

### 4.6 `EventViewModel.fetchEventsFromApi` — `EventViewModel.kt:37-82`

**Titik keputusan:**
- D1-D2 (38): `if (!forceRefresh && _isLoading.value == true)` → 2
- D3 (44): `if (!forceRefresh)` → 1
- D4-D5 (47): `if (response.isSuccessful && response.body()?.success == true)` → 2
- D6 (59): fallback `renterEmail` (`if/else`) → 1
- D7 (60): fallback `rentalStatus` (`if/else`) → 1
- D8 (70): `catch (ProtocolException)` → 1
- D9 (73): `catch (CancellationException)` → 1
- D10 (75): `catch (Exception)` → 1

`V(G) = 10 + 1 = 11` → 11 basis path (kategori **Tinggi**).

**Skenario whitebox penting:**
| ID | Kondisi | Expected |
|---|---|---|
| WB-34 | `forceRefresh=false` dan sedang loading | Method langsung return (tidak ada request ganda) |
| WB-35 | `forceRefresh=false`, data lokal ada | `_events` diisi data lokal dulu sebelum fetch |
| WB-36 | `forceRefresh=true` | Data lokal tidak ditampilkan dulu, langsung fetch API |
| WB-37 | API sukses `success=true` | Data remote disinkronkan, digabung dengan lokal, disimpan, `_events` diperbarui |
| WB-38 | API gagal (non-2xx / `success=false`) | Hanya log error, `_events` tidak berubah |
| WB-39 | Remote `renterEmail` kosong, lokal ada | Memakai `renterEmail` lokal |
| WB-40 | Remote `renterEmail` terisi | Memakai `renterEmail` remote |
| WB-41 | Remote `rentalStatus` kosong, lokal ada | Memakai `rentalStatus` lokal |
| WB-42 | `ProtocolException` | `_error` = `error_network` |
| WB-43 | `CancellationException` | Di-log, tidak set error |
| WB-44 | Exception lain | `_error` = `error_network` |
| WB-45 | Semua jalur | `finally` selalu set `_isLoading = false` |

**Fungsi pendukung `checkAndNotify` (`EventViewModel.kt:84-106`):**
titik keputusan: notifikasi nonaktif (86), role Admin (90), count > 0 (92), role Customer && email != null (97), `r.renterEmail == userEmail && ...` (99). `V(G) = 5 + 1 = 6`. Perlu diuji untuk memastikan tidak ada notifikasi ganda dan penghormatan preferensi `notifications_enabled`.

### 4.7 `TicketFragment.applyFilters` — `TicketFragment.kt:77-103`

**Titik keputusan:**
- D1 (78): `_binding == null`
- D2 (85): `if (isAdmin)`
- D3 (90): `if (currentStatusFilter == "semua")`
- D4 (94): `if (filteredList.isEmpty())`

`V(G) = 4 + 1 = 5` → 5 basis path.

**Basis path:**
| ID | Path | Expected |
|---|---|---|
| WB-46 | `_binding == null` | Return tanpa akses view |
| WB-47 | Customer, filter semua, ada data | Tampilkan semua milik customer |
| WB-48 | Customer, filter status tertentu | Hanya status itu |
| WB-49 | Admin | Hanya kendaraan admin dengan status terisi |
| WB-50 | Hasil filter kosong | Empty state VISIBLE, list GONE |

## 5. Analisis Statement & Branch Coverage (Statis)

### 5.1 Kondisi Pengujian Saat Ini
- Test unit yang tersedia hanya `ExampleUnitTest.kt:13-16` (`assertEquals(4, 2 + 2)`).
- Test instrumentasi hanya `ExampleInstrumentedTest.kt` bawaan template.
- **Tidak ada satu pun test yang menyentuh kode aplikasi** (`com.example.myapplication` domain/viewmodel/repository/fragment).

### 5.2 Estimasi Cakupan

| Komponen | Statement Coverage (estimasi) | Branch Coverage (estimasi) |
|---|---:|---:|
| `MainActivity` | 0% | 0% |
| `RegisterActivity` | 0% | 0% |
| `UserRepository` | 0% | 0% |
| `UserViewModel` | 0% | 0% |
| `Event` (model) | 0% | 0% |
| `EventRepository` | 0% | 0% |
| `EventViewModel` | 0% | 0% |
| `EventAdapter` | 0% | 0% |
| `HomeFragment` / `ListFragment` / `TicketFragment` | 0% | 0% |
| `RentalFormFragment` / `VehicleDetailFragment` | 0% | 0% |
| `LocaleHelper` / `NotificationHelper` / `EventWrapper` | 0% | 0% |

**Kesimpulan cakupan:** 0% (tidak ada test fungsional yang tertulis). Seluruh path pada laporan ini masih berupa **rancangan test case**, belum dieksekusi.

### 5.3 Test Case Whitebox Minimum yang Disarankan
- Unit test murni untuk `Event.effectiveStatus`, `Event.numericPrice`, `Event.formattedPrice`, `Event.isAvailable` (tanpa Android).
- Unit test `EventWrapper` (event hanya diproses sekali).
- Unit test `LocaleHelper` normalisasi kode bahasa `id → in`.
- Unit test `UserRepository`/`EventRepository` dengan mock `ApiService` (MockWebServer) untuk seluruh basis path pada bagian 4.1–4.2.
- Unit test `UserViewModel`/`EventViewModel` dengan fake repository + `kotlinx-coroutines-test`.
- Instrumented test (Espresso) untuk validasi form registrasi, login, rental, dan alur admin.

## 6. Temuan White-Box (Bug / Risiko / Kualitas Kode)

| No | Lokasi | Temuan | Dampak | Severity |
|---|---|---|---|---|
| WB-T1 | `RetrofitClient.kt:13` | `BASE_URL = " http://10.0.2.2/event_api/"` memiliki spasi di awal | Berpotensi `IllegalArgumentException` saat Retrofit menginisialisasi base URL; seluruh API gagal | Tinggi |
| WB-T2 | `app/build.gradle.kts:26-33` | Password & alias keystore release di-hardcode di build script | Kebocoran kredensial signing; ditolak untuk rilis Play Store | Tinggi |
| WB-T3 | `AndroidManifest.xml:16` | `usesCleartextTraffic="true"` | Trafik HTTP (termasuk login/password) tidak terenkripsi | Tinggi |
| WB-T4 | `RentalFormFragment.kt:120` | `durationStr.toIntOrNull() ?: 0`, tidak ada validasi `duration > 0` | Permintaan sewa dengan durasi 0/negatif tetap dikirim ke API | Sedang |
| WB-T5 | `RentalFormFragment.kt:130` | Path `vehicleId == -1` tidak memberi umpan balik | Tombol konfirmasi tampak tidak merespons (silent failure) | Sedang |
| WB-T6 | `RegisterActivity.kt:60,67-71` | `gender` tidak divalidasi / tidak wajib | Data pengguna bisa tanpa gender | Rendah |
| WB-T7 | `Event.kt:51-77` | `V(G) = 12` dengan banyak alias status string | Rentan salah pemetaan status; sulit diuji dan dirawat | Sedang |
| WB-T8 | `EventViewModel.kt:37-82` | `V(G) = 11`; cabang `catch (CancellationException)` dan `catch (ProtocolException)` bertumpuk dengan `catch (Exception)` | Beberapa jalur sulit dicapai; duplikasi penanganan error | Sedang |
| WB-T9 | `UserRepository.kt:27-40` vs `UserViewModel.kt:26-51` | Penanganan exception berlapis (`Repository` menangkap semua `Exception` lalu `ViewModel` juga menangkap `IOException`/`HttpException`) | Cabang error di ViewModel sebagian tidak pernah tercapai; sulit diuji | Rendah |
| WB-T10 | `UserViewModel.kt:107-112` | `updateUser` mengandalkan `_user.value`; jika `fetchUser` belum selesai, sesi login tidak diperbarui | Nama/foto di sesi lokal bisa basi setelah edit profil | Sedang |
| WB-T11 | `NotificationHelper.kt:38-67` | `showNotification` ID tetap (`99` untuk admin) | Notifikasi dapat saling menimpa | Rendah |
| WB-T12 | `ListFragment.kt:55` | `EventViewModel` di-scope per-fragment (`ViewModelProvider(this, ...)`), berbeda dari `HomeActivity`/`HomeFragment` yang memakai scope activity (via `ViewModelProvider(requireActivity(), ...)` di `HomeFragment.kt:77`) | Data state/tiket antarlayar bisa tidak sinkron dan memicu fetch berulang | Sedang |
| WB-T13 | `ShopFragment.kt:81` | Daftar kendaraan toko diambil dari SQLite lokal, bukan API | Jika sinkronisasi lokal tertunda/kosong, toko tampil tidak lengkap | Rendah |
| WB-T14 | `LocaleHelper.kt:21-37` | Menggunakan `res.updateConfiguration` yang deprecated | Perilaku locale bisa tidak konsisten pada Android versi baru (per-app language) | Rendah |
| WB-T15 | `EventRepository.kt:52-61` | `updateRentalStatusLocal` hanya mengubah `is_registered` untuk status tertentu, tidak memvalidasi transisi status | Transisi tidak sah (mis. `completed → pending`) tetap diproses API | Sedang |
| WB-T16 | `EventViewModel.kt:132-141` | `updateRentalStatus` tidak memeriksa transisi status yang diizinkan | Data status bisa tidak konsisten antara lokal & server | Sedang |
| WB-T17 | `MainActivity.kt:83-88`, `SettingsFragment.kt:81-87` | Beberapa observer memakai `getString(errorResId)` tanpa guard `!= 0/null` (hanya sebagian fragment lain yang mengecek) | Potensi `Resources.NotFoundException` bila id 0 | Rendah |
| WB-T18 | `TicketFragment.kt:77-103` | Jumlah basis path 5 (termasuk guard `_binding`) | Perlu test guard lifecycle untuk mencegah NPE | Rendah |

## 7. Kesimpulan White-Box

1. Sebagaimana analisis struktur, aplikasi memiliki 22 fungsi kunci dengan kompleksitas bervariasi: mayoritas **Rendah–Sedang**, sedangkan 3 fungsi (`Event.calculateStatus`, `EventViewModel.fetchEventsFromApi`, dan listener submit `RegisterActivity` dengan kondisi majemuk) tergolong **Tinggi** sehingga wajib mendapat prioritas pengujian.
2. Berdasarkan desain basis path, tersusun **50 test case white-box** (WB-01 s.d. WB-50) yang menargetkan seluruh jalur independen utama, termasuk jalur error/catch dan cabang status penyewaan.
3. **Cakupan pengujian aktual saat ini 0%** karena hanya terdapat test bawaan template; belum ada unit test maupun instrumented test untuk kode aplikasi. Test case pada laporan ini belum dieksekusi.
4. Ditemukan 18 temuan kualitas/risiko (WB-T1 s.d. WB-T18), dengan prioritas tertinggi pada `BASE_URL` tidak valid (`RetrofitClient.kt:13`), kredensial keystore hardcoded (`app/build.gradle.kts:26-33`), dan izin cleartext traffic (`AndroidManifest.xml:16`).
5. **Rekomendasi:** perbaiki temuan prioritas tinggi, tambahkan validasi durasi sewa > 0, kurangi kompleksitas `calculateStatus` dengan pemetaan terstruktur (enum/map), lalu implementasikan unit test JUnit + coroutines-test untuk seluruh basis path agar target branch coverage ≥ 80% dapat diukur secara objektif.
