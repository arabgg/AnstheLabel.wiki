# 📌 Dokumentasi Unit Testing  

## 🧪 Ringkasan Testing
| Modul             | Total Test | Passed | Failed | Assertions | Durasi |
|-------------------|------------|--------|--------|------------|--------|
| Produk            | 11         | 11     | 0      | 31         | 0.86s  |
| Kategori          | 11         | 11     | 0      | 33         | 0.60s  |
| Ukuran            | 12         | 12     | 0      | 36         | 0.62s  |
| Warna             | 15         | 15     | 0      | 48         | 0.72s  |
| Bahan             | 7          | 7      | 0      | 25         | 0.43s  |
| Metode Pembayaran | 9          | 9      | 0      | 17         | 1.63s  |
| Customer          | 16         | 16     | 0      | 16         | 1.78s  |
| Transaksi         | 9          | 2      | 7      | 9          | 1.75s  |
| **Total**         | **90**     | **83** | **7**  | **215**    | ~7.7s  |

## 📊 Kesimpulan
- **83 dari 90 test (92,2%) berhasil.**
- Semua modul **Produk, Kategori, Ukuran, Warna, Bahan, Metode Pembayaran, Customer** stabil (semua test lolos ✅).
- Modul **Transaksi** masih gagal (7 test gagal), penyebab utama adalah route `/admin/transaksi` belum tersedia.
- Perubahan terakhir:
  - Pada **UkuranTest**, validasi `deskripsi` dijadikan required agar konsisten dengan schema → semua test lolos.
  - Pada **WarnaTest**, validasi `kode_hex` diperbaiki dengan regex → semua test lolos.
  - Ditambahkan **BahanTest**, semua skenario lolos.
  - Ditambahkan **MetodePembayaranTest**, perbaikan validasi unique (tabel & kolom pakai underscore, bukan strip).
  - Ditambahkan **CustomerTest**, error pada route cart & checkout sudah diperbaiki → semua test lolos.
  - **TransaksiTest** masih gagal karena belum ada route/controller untuk transaksi di area admin.

---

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

---

## 🧪 KategoriTest  

**Status:** ✅ Semua test lulus (11/11).  

### Skenario yang diuji
- Create kategori:
  - sukses
  - gagal nama kosong
  - gagal nama terlalu panjang
- Index menampilkan data
- Show menampilkan detail
- Update kategori:
  - sukses
  - gagal nama kosong
- Delete kategori

### Hasil
- Tests: 11 passed (33 assertions)  
- Duration: 0.60s  

---

## 🧪 UkuranTest  

**Status:** ✅ Semua test lulus (12/12).  

### Perubahan & Perbaikan
- **Sebelumnya:**  
  - Test `create ukuran sukses tanpa deskripsi` gagal (error 500) karena ada inkonsistensi antara controller (nullable) dan database schema (`deskripsi` NOT NULL).  
- **Perbaikan:**  
  - Controller diperbarui: `deskripsi` dijadikan **required**.  
  - Test case diubah menjadi `create ukuran gagal ketika tanpa deskripsi` (expect validation error).  

### Skenario yang diuji
- Create ukuran:
  - sukses
  - gagal tanpa deskripsi (wajib)
  - gagal nama kosong
  - gagal nama terlalu panjang
- Index menampilkan data
- Show ukuran:
  - sukses
  - gagal ketika ukuran tidak ada
- Update ukuran:
  - sukses
  - gagal nama kosong
  - gagal ketika ukuran tidak ada
- Delete ukuran:
  - sukses
  - gagal ketika ukuran tidak ada

### Hasil
- Tests: 12 passed (36 assertions)  
- Duration: 0.62s  

---

## 🧪 WarnaTest  

**Status:** ✅ Semua test lulus (15/15).  

### Perubahan & Perbaikan
- **Sebelumnya:**  
  - Test `create warna gagal ketika kode hex terlalu panjang` dan `create warna gagal ketika kode hex format salah` gagal karena validasi tidak sesuai.  
- **Perbaikan:**  
  - Menambahkan validasi regex di controller:  
    ```php
    'kode_hex' => 'required|regex:/^#[0-9A-Fa-f]{6}$/|max:7'
    ```
  - Dengan regex ini, kode warna harus diawali `#` dan terdiri dari **6 digit hex**.  
  - Setelah perbaikan, semua skenario berhasil.  

### Skenario yang diuji
- Create warna:
  - sukses
  - gagal kode hex kosong
  - gagal nama warna kosong
  - gagal kode hex terlalu panjang
  - gagal kode hex format salah
  - gagal nama warna terlalu panjang
- Index warna menampilkan data
- Show warna:
  - sukses
  - gagal ketika warna tidak ada
- Update warna:
  - sukses
  - gagal kode hex kosong
  - gagal nama warna kosong
  - gagal ketika warna tidak ada
- Delete warna:
  - sukses
  - gagal ketika warna tidak ada

### Hasil
- Tests: 15 passed (48 assertions)  
- Duration: 0.72s  

---

## 🧪 BahanTest  

**Status:** ✅ Semua test lulus (7/7).  

### Skenario yang diuji
- Create bahan:
  - sukses
  - gagal ketika nama kosong
- Index menampilkan data
- Show bahan menampilkan detail
- Update bahan:
  - sukses
  - gagal ketika nama kosong
- Delete bahan:
  - sukses

### Hasil
- Tests: 7 passed (25 assertions)  
- Duration: 0.43s