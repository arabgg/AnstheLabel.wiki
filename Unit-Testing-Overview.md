# 📌 Dokumentasi Unit Testing  

## 🧪 Ringkasan Testing
| Modul             | Total Test | Passed | Failed | Assertions | Durasi |
|-------------------|------------|--------|--------|------------|--------|
| Produk            | 11         | 11     | 0      | 31         | 1.46s  |
| Kategori          | 11         | 11     | 0      | 31         | 0.84s  |
| Ukuran            | 12         | 12     | 0      | 34         | 0.75s  |
| Warna             | 11         | 11     | 0      | 35         | 0.75s  |
| Bahan             | 7          | 7      | 0      | 24         | 0.63s  |
| Metode Pembayaran | 9          | 9      | 0      | 17         | 1.75s  |
| Pesanan           | 4          | 4      | 0      | 9          | 1.51s  |
| Banner            | 6          | 6      | 0      | 13         | 1.76s  |
| Customer          | 13         | 13     | 0      | 13         | 1.69s  |
| **Total**         | **84**     | **84** | **0**  | **207**    | ~10.4s |

## 📊 Kesimpulan
- **Semua 84 test berhasil (100%)** ✅.
- Semua modul **stabil** tanpa kegagalan.
- Perubahan terakhir:
  - Pada **UkuranTest**, validasi `deskripsi` dijadikan required agar konsisten dengan schema → semua test lolos.
  - Pada **WarnaTest**, validasi `kode_hex` diperbaiki dengan regex → semua test lolos.
  - Ditambahkan **BahanTest**, semua skenario lolos.
  - Ditambahkan **MetodePembayaranTest**, perbaikan validasi unique (tabel & kolom pakai underscore, bukan strip).
  - Ditambahkan **PesananTest**, semua test lolos.
  - Ditambahkan **BannerTest**, semua test lolos.
  - Ditambahkan **CustomerTest**, semua test lolos.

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
- Duration: 1.46s  

---

## 🧪 KategoriTest  

**Status:** ✅ Semua test lulus (11/11).  

### Skenario yang diuji
- Create kategori:
  - sukses
  - gagal nama kosong
  - gagal nama terlalu panjang
- Index menampilkan data
- Show kategori:
  - sukses (detail tampil)
  - gagal ketika kategori tidak ada
- Update kategori:
  - sukses
  - gagal nama kosong
  - gagal ketika kategori tidak ada
- Delete kategori:
  - sukses
  - gagal ketika kategori tidak ada

### Hasil
- Tests: 11 passed (31 assertions)  
- Duration: 0.84s  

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
- Tests: 12 passed (34 assertions)  
- Duration: 0.75s  

---

## 🧪 WarnaTest  

**Status:** ✅ Semua test lulus (11/11).  

### Perubahan & Perbaikan
- **Sebelumnya:**  
  - Test validasi `kode_hex` gagal karena regex tidak sesuai.  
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
  - gagal kode hex format salah
- Index warna menampilkan data
- Show warna:
  - sukses (via ajax)
  - redirect ke index ketika non-ajax
- Update warna:
  - sukses
  - gagal kode hex kosong
- Delete warna:
  - sukses
  - gagal ketika warna tidak ada

### Hasil
- Tests: 11 passed (35 assertions)  
- Duration: 0.75s  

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
- Tests: 7 passed (24 assertions)  
- Duration: 0.63s  

---

## 🧪 MetodePembayaranTest  

**Status:** ✅ Semua test lulus (9/9).  

### Perubahan & Perbaikan
- **Sebelumnya:**  
  - Semua test gagal karena validasi menggunakan nama tabel dan kolom yang salah:  
    - `t_metode-pembayaran` (pakai strip)  
    - `metode-pembayaran_id`  
- **Perbaikan:**  
  - Diganti menjadi nama yang benar sesuai migration dan model:  
    - `t_metode_pembayaran` (pakai underscore)  
    - `metode_pembayaran_id`  
  - Validasi pada controller diubah menjadi:  
    ```php
    'kode_bayar' => 'required|string|max:50|unique:t_metode_pembayaran,kode_bayar,' . $id . ',metode_pembayaran_id',
    ```
  - Setelah perbaikan, semua test berhasil.  

### Skenario yang diuji
- Admin bisa:
  - melihat daftar metode pembayaran
  - menambah metode pembayaran
  - melihat detail metode pembayaran
  - update metode pembayaran
  - menghapus metode pembayaran
- Admin gagal:
  - menambah metode pembayaran dengan data tidak valid
  - melihat metode pembayaran yang tidak ada
  - update metode pembayaran dengan data tidak valid
  - menghapus metode pembayaran yang tidak ada  

### Hasil
- Tests: 9 passed (17 assertions)  
- Duration: 1.75s  

---

## 🧪 PesananTest  

**Status:** ✅ Semua test lulus (4/4).  

### Skenario yang diuji
- Admin bisa:
  - melihat daftar pesanan
  - melihat detail pesanan
  - update status transaksi dengan data valid
- Admin gagal:
  - update status transaksi dengan data tidak valid

### Hasil
- Tests: 4 passed (9 assertions)  
- Duration: 1.51s  

---

## 🧪 BannerTest  

**Status:** ✅ Semua test lulus (6/6).  

### Skenario yang diuji
- Admin bisa:
  - melihat daftar banner
  - melihat detail banner
  - melihat form edit banner
  - update banner dengan file valid
- Admin gagal:
  - update banner dengan file tidak valid
  - update banner tanpa file  

### Hasil
- Tests: 6 passed (13 assertions)  
- Duration: 1.76s  

---

## 🧪 CustomerTest  

**Status:** ✅ Semua test lulus (13/13).  

### Skenario yang diuji
- Customer bisa:
  - melihat homepage
  - melihat collection
  - melihat about
  - melihat detail produk
  - melihat invoice
  - cek invoice
  - melihat detail transaksi
  - menambah produk ke cart
  - melihat cart
  - update cart
  - remove cart
  - melihat form checkout
  - simpan checkout

### Hasil
- Tests: 13 passed (13 assertions)  
- Duration: 1.69s  

---

## 🧪 Manual Testing  

Selain automated testing dengan PHPUnit, dilakukan juga manual testing. Berikut adalah temuan kekurangan/fungsi yang belum sesuai:

### Temuan Manual
- ❌ **Export data penjualan** belum tersedia.  
- ❌ **Optimasi setiap halaman admin** agar semua halaman jika saat melakukan create, update, delete langsung otomatis refresh tanpa harus refresh manual.  
- ❌ **Label edit dan hapus** pada menu "Produk" admin hanya muncul setelah halaman direfresh.  

### Catatan
- Semua poin di atas bersifat *UI/UX issue* dan belum ter-cover oleh automated test.