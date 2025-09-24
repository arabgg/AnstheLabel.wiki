# 📌 Dokumentasi Unit Testing  

## 🧪 Ringkasan Testing
| Modul             | Total Test | Passed | Failed | Assertions | Durasi |
|-------------------|------------|--------|--------|------------|--------|
| Produk            | 10         | 10     | 0      | 28         | 0.56s  |
| Kategori          | 11         | 11     | 0      | 31         | 0.22s  |
| Ukuran            | 12         | 12     | 0      | 34         | 0.27s  |
| Warna             | 11         | 11     | 0      | 35         | 0.34s  |
| Bahan             | 7          | 7      | 0      | 24         | 0.35s  |
| Metode Pembayaran | 9          | 9      | 0      | 17         | 0.20s  |
| Pesanan           | 15         | 15     | 0      | 31         | 0.76s  |
| Banner            | 6          | 6      | 0      | 13         | 1.36s  |
| Customer          | 13         | 8      | 5      | 13         | 1.57s  |
| Ekspedisi         | 10         | 9      | 1      | 22         | 0.55s  |
| Faq               | 8          | 8      | 0      | 24         | 0.27s  |
| Voucher           | 12         | 12     | 0      | 29         | 0.34s  |
| **Total**         | **124**    | **118**| **6**  | **331**    | ~6.79s |

## 📊 Kesimpulan
- **118 dari 124 test berhasil (95%)** ✅.  
- Ada **6 test gagal** ❌ (Customer & Ekspedisi).  
- Perubahan terakhir:
  - **CustomerTest**: sebagian route `/home`, `/collection`, `/about`, `/invoice`, `/cart` masih error (500).  
  - **EkspedisiTest**: gagal pada `create ekspedisi sukses` (500 error).  
  - Modul lain (Produk, Kategori, Ukuran, Warna, Bahan, Metode Pembayaran, Pesanan, Banner, Faq, Voucher) **stabil**.  

---

## 🧪 ProdukTest  

**Status:** ✅ Semua test lulus (10/10).  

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
- Delete produk: sukses

### Hasil
- Tests: 10 passed (28 assertions)  
- Duration: 0.56s  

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
  - sukses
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
- Duration: 0.22s  

---

## 🧪 UkuranTest  

**Status:** ✅ Semua test lulus (12/12).  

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
- Duration: 0.27s  

---

## 🧪 WarnaTest  

**Status:** ✅ Semua test lulus (11/11).  

### Skenario yang diuji
- Create warna:
  - sukses
  - gagal kode hex kosong
  - gagal nama warna kosong
  - gagal kode hex salah
- Index menampilkan data
- Show warna:
  - sukses (ajax)
  - redirect ke index (non-ajax)
- Update warna:
  - sukses
  - gagal kode hex kosong
- Delete warna:
  - sukses
  - gagal ketika warna tidak ada

### Hasil
- Tests: 11 passed (35 assertions)  
- Duration: 0.34s  

---

## 🧪 BahanTest  

**Status:** ✅ Semua test lulus (7/7).  

### Skenario yang diuji
- Create bahan:
  - sukses
  - gagal nama kosong
- Index menampilkan data
- Show bahan menampilkan detail
- Update bahan:
  - sukses
  - gagal nama kosong
- Delete bahan: sukses  

### Hasil
- Tests: 7 passed (24 assertions)  
- Duration: 0.35s  

---

## 🧪 MetodePembayaranTest  

**Status:** ✅ Semua test lulus (9/9).  

### Skenario yang diuji
- Admin bisa:
  - melihat daftar metode pembayaran
  - menambah metode pembayaran
  - melihat detail metode pembayaran (ajax)
  - update metode pembayaran
  - menghapus metode pembayaran
- Admin gagal:
  - menambah metode pembayaran invalid
  - melihat metode pembayaran yang tidak ada
  - update metode pembayaran invalid
  - hapus metode pembayaran tidak ada  

### Hasil
- Tests: 9 passed (17 assertions)  
- Duration: 0.20s  

---

## 🧪 PesananTest  

**Status:** ✅ Semua test lulus (15/15).  

### Skenario yang diuji
- Admin bisa:
  - melihat daftar pesanan
  - melihat detail pesanan
  - update status transaksi (valid)
  - export excel (all, filter tanggal, start, end date)
  - update status: menunggu, dikemas, dikirim, selesai, batal
- Admin gagal:
  - update transaksi invalid
  - tanpa login: tidak bisa lihat pesanan/detail/update  

### Hasil
- Tests: 15 passed (31 assertions)  
- Duration: 0.76s  

---

## 🧪 BannerTest  

**Status:** ✅ Semua test lulus (6/6).  

### Skenario yang diuji
- Admin bisa:
  - lihat daftar banner
  - lihat detail banner
  - lihat form edit banner
  - update dengan file valid
- Admin gagal:
  - update file tidak valid
  - update tanpa file  

### Hasil
- Tests: 6 passed (13 assertions)  
- Duration: 1.36s  

---

## 🧪 CustomerTest  

**Status:** ❌ Sebagian gagal (8/13).  

### Skenario yang diuji
- ✅ Berhasil:
  - lihat detail produk
  - cek invoice
  - lihat detail transaksi
  - tambah ke cart
  - update cart
  - remove cart
  - lihat form checkout
  - simpan checkout  
- ❌ Gagal (500 error):
  - lihat homepage
  - lihat collection
  - lihat about
  - lihat invoice
  - lihat cart  

### Hasil
- Tests: 8 passed, 5 failed (13 assertions)  
- Duration: 1.57s  

---

## 🧪 EkspedisiTest  

**Status:** ❌ Sebagian gagal (9/10).  

### Skenario yang diuji
- ✅ Berhasil:
  - create ekspedisi dengan icon
  - gagal create nama kosong
  - gagal create status kosong
  - index menampilkan data
  - show menampilkan detail
  - update sukses
  - update dengan icon baru
  - gagal update nama kosong
  - delete sukses
- ❌ Gagal:
  - create ekspedisi sukses (500 error)  

### Hasil
- Tests: 9 passed, 1 failed (22 assertions)  
- Duration: 0.55s  

---

## 🧪 FaqTest  

**Status:** ✅ Semua test lulus (8/8).  

### Skenario yang diuji
- Create faq:
  - sukses
  - gagal pertanyaan kosong
  - gagal jawaban kosong
- Index menampilkan data
- Show detail
- Update faq:
  - sukses
  - gagal pertanyaan/jawaban kosong
- Delete sukses  

### Hasil
- Tests: 8 passed (24 assertions)  
- Duration: 0.27s  

---

## 🧪 VoucherTest  

**Status:** ✅ Semua test lulus (12/12).  

### Skenario yang diuji
- Create voucher:
  - sukses
  - sukses nominal
  - gagal kode sudah ada
  - gagal kode kosong
  - gagal tipe diskon kosong
  - gagal nilai diskon kosong
  - gagal status kosong
- Index menampilkan data
- Show detail
- Update:
  - sukses
  - gagal kode sudah ada
  - gagal kode kosong
- Delete sukses  

### Hasil
- Tests: 12 passed (29 assertions)  
- Duration: 0.34s  

---

## 🧪 Manual Testing  

Selain PHPUnit, dilakukan juga manual testing.  

### Temuan Manual
- ❌ Inkonsistensi antara database dengan validasi pada controller. "icon" nullable atau tidak? pada database notnull tapi pada validasi controller tertulis nullable.

### Catatan
- 