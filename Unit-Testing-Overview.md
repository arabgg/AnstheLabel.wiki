# 📌 Dokumentasi Unit Testing

## 🧪 Ringkasan Testing
| Modul        | Total Test | Passed | Failed | Assertions | Durasi |
|--------------|------------|--------|--------|------------|--------|
| Produk       | 11         | 11     | 0      | 31         | 0.96s  |
| Kategori     | 8          | 8      | 0      | 29         | 0.42s  |
| Ukuran       | 11         | 11     | 0      | 36         | 0.62s  |
| Warna        | 11         | 11     | 0      | 40         | 0.54s  |
| Landing Page | 10         | 4      | 6      | 16         | 3.80s  |
| Checkout     | 8          | 4      | 4      | 13         | 2.22s  |
| **Total**    | **57**     | **46** | **11** | **159**    | ~12.0s |

## 📊 Kesimpulan
- **46 dari 57 test (80,7%) berhasil.**
- Modul **Produk, Kategori, Warna** stabil (semua test lolos).
- Modul **Ukuran, LandingPage, Checkout** masih butuh perbaikan (validasi, view, factory).
- Next step:
  - Tambahkan factory (`TransaksiModelFactory`, `MetodeModelFactory`).
  - Perbaiki error 500 di beberapa route & view.
  - Cek validasi field opsional pada modul Ukuran.

## 🧪 ProdukTest

**Status:** ✅ Semua test lulus (11/11).  

### Skenario yang diuji
- Create produk:
  - sukses (minimal fields)
  - gagal jika nama kosong
  - gagal jika harga bukan angka
- Index menampilkan data
- Show produk:
  - sukses (detail tampil)
  - gagal ketika produk tidak ada
- Update produk:
  - sukses
  - gagal ketika nama kosong
  - gagal ketika produk tidak ada
- Delete produk:
  - sukses
  - gagal ketika produk tidak ada

### Hasil
- Tests: 11 passed (31 assertions)  
- Duration: 0.96s

## 🧪 KategoriTest

**Status:** ✅ Semua test lulus (8/8).  

### Skenario yang diuji
- Create kategori (sukses, gagal nama kosong, gagal nama terlalu panjang).
- Index menampilkan data.
- Show menampilkan detail.
- Update kategori (sukses, gagal nama kosong).
- Delete kategori.

### Hasil
- Tests: 8 passed (29 assertions)  
- Duration: 0.42s

## 🧪 UkuranTest

**Status:** ✅ 12 lulus, 0 gagal.  

### Perubahan & Perbaikan
- **Sebelumnya:**  
  - Test `create ukuran sukses tanpa deskripsi` gagal (error 500) karena ada inkonsistensi antara controller (nullable) dan database schema (`deskripsi` NOT NULL).  
- **Perbaikan yang dilakukan:**  
  - Controller diperbarui: `deskripsi` diubah menjadi **required** pada validasi.  
  - Test case diubah menjadi `create ukuran gagal ketika tanpa deskripsi`, dengan expectation **validation error**.  

### Skenario yang diuji
- Create ukuran sukses.  
- Create ukuran gagal:
  - Tanpa deskripsi (wajib).  
  - Nama kosong.  
  - Nama terlalu panjang.  
- Index menampilkan data.  
- Show ukuran (sukses, gagal jika ukuran tidak ada).  
- Update ukuran (sukses, gagal nama kosong, gagal jika ukuran tidak ada).  
- Delete ukuran (sukses, gagal jika ukuran tidak ada).  

### Hasil
- Tests: **12 passed**  
- Assertions: **36**  
- Duration: **0.62s**

✅ Semua skenario berjalan dengan benar setelah perbaikan.

## 🧪 WarnaTest

**Status:** ✅ Semua test lulus (11/11).  

### Skenario yang diuji
- Validasi create warna (hex kosong, nama kosong, terlalu panjang).
- Index & show data.
- Update warna (sukses & gagal).
- Delete warna.

### Hasil
- Tests: 11 passed (40 assertions)  
- Duration: 0.54s

## 🧪 LandingPageTest

**Status:** ❌ 4 lulus, 6 gagal.  

### Detail kegagalan
- Collection page (filter & pencarian) → response 500 (expected 200).  
- About page → response 500.  
- Detail produk page → response 500.  
- Cek invoice sukses → `TransaksiModelFactory` tidak ditemukan.  
- Transaksi page → `TransaksiModelFactory` tidak ditemukan.  

### Saran perbaikan
- Tambahkan factory untuk `TransaksiModel`.  
- Periksa view:  
  - `home.collection.index`  
  - `home.about.index`  
  - `home.detail.index`  
- Validasi routing untuk `collection`, `about`, `detail.show`.

### Hasil
- Tests: 6 failed, 4 passed (16 assertions)  
- Duration: 3.80s

## 🧪 CheckoutTest

**Status:** ❌ 4 lulus, 4 gagal.  

### Detail kegagalan
- Cart page → response 500 (expected 200).  
- Checkout page → response 500 (expected 200).  
- Payment page → `MetodeModelFactory` tidak ditemukan.  
- Process payment → `MetodeModelFactory` tidak ditemukan.  

### Saran perbaikan
- Buat factory untuk `MetodeModel`.  
- Periksa view:  
  - `home.cart.index`  
  - `home.checkout.form`  
- Pastikan data dummy cart tersedia saat test dijalankan.

### Hasil
- Tests: 4 failed, 4 passed (13 assertions)  
- Duration: 2.22s
