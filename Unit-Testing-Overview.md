# 🧪 Rekapitulasi Hasil Pengujian (Test Report)

## 📌 Ringkasan Status Modul

| Modul / Menu                      | Status     | Catatan           |
|----------------------------------|:----------:|-------------------|
| Auth                             | ✅ Pass    | –                 |
| Produk                           | ⚠️ Fail    | Sudah di-test     |
| Kategori                         | ⚠️ Fail    | Sudah di-test     |
| Ukuran                           | ⚠️ Fail    | Sudah di-test     |
| Warna                            | ✅ Pass    | –                 |
| Bahan                            | ✅ Pass    | –                 |
| Metode Pembayaran                | ✅ Pass    | –                 |
| Pesanan                          | ⚠️ Fail    | Sudah di-test     |
| Banner                           | ✅ Pass    | -                 |
| Voucher                          | ❌ Fail    | Belum di-test     |
| Ekspedisi                        | ❌ Fail    | Belum di-test     |
| Faq                              | ❌ Fail    | Belum di-test     |
| Customer (Landing, Checkout)     | ❌ Fail    | Belum di-test     |

---

# ✅ PASSING TESTS

## AuthTest
<details>
<summary><strong>Lihat detail</strong></summary>

- ✓ user bisa melihat halaman login
- ✓ super admin bisa login dan redirect ke admin dashboard
- ✓ admin bisa login dan redirect ke produk
- ✓ login gagal dengan username salah
- ✓ login gagal dengan password salah
- ✓ login gagal tanpa recaptcha
- ✓ user bisa melihat form change password
- ✓ user bisa change password sukses
- ✓ change password gagal dengan current password salah
- ✓ change password gagal dengan new password kurang dari 6 karakter
- ✓ change password gagal dengan confirmation tidak sama
- ✓ user bisa logout

</details>

---

## WarnaTest
<details>
<summary><strong>Lihat detail</strong></summary>

- ✓ create warna sukses
- ✓ create warna gagal ketika kode hex kosong
- ✓ create warna gagal ketika nama warna kosong
- ✓ create warna gagal ketika kode hex terlalu panjang
- ✓ index warna menampilkan data
- ✓ show warna menampilkan detail dengan ajax
- ✓ show warna redirect ke index ketika non ajax
- ✓ update warna sukses
- ✓ update warna gagal ketika kode hex kosong
- ✓ delete warna sukses
- ✓ delete warna gagal ketika warna tidak ada
- ✓ create warna gagal ketika kode hex duplikasi
- ✓ create warna gagal ketika kode hex format salah
- ✓ create warna gagal ketika kode hex tanpa hash
- ✓ create warna gagal ketika kode hex karakter invalid
- ✓ create warna gagal ketika nama warna duplikasi
- ✓ create warna gagal ketika nama warna karakter khusus

</details>

---

## BahanTest
<details>
<summary><strong>Lihat detail</strong></summary>

- ✓ create bahan sukses
- ✓ create bahan gagal ketika nama kosong
- ✓ index bahan menampilkan data
- ✓ show bahan menampilkan detail
- ✓ update bahan sukses
- ✓ update bahan gagal ketika nama kosong
- ✓ delete bahan sukses
- ✓ create bahan gagal ketika nama duplikasi
- ✓ create bahan gagal ketika nama karakter khusus
- ✓ create bahan gagal ketika deskripsi kosong
- ✓ create bahan gagal ketika deskripsi terlalu panjang
- ✓ create bahan gagal ketika nama hanya angka

</details>

---

## BannerTest
<details>
<summary><strong>Lihat detail</strong></summary>

- ✓ admin bisa melihat daftar banner
- ✓ admin bisa melihat detail banner
- ✓ admin bisa melihat form edit banner
- ✓ admin bisa update banner dengan file valid
- ✓ admin tidak bisa update banner dengan file tidak valid
- ✓ admin tidak bisa update banner tanpa file
- ✓ admin bisa melihat form create banner
- ✓ admin bisa menambah banner dengan file valid
- ✓ admin tidak bisa menambah banner dengan file tidak valid
- ✓ admin tidak bisa menambah banner tanpa file
- ✓ admin tidak bisa menambah banner dengan file terlalu besar
- ✓ admin tidak bisa menambah banner dengan file bukan gambar
- ✓ admin tidak bisa menambah banner dengan file resolusi rendah
- ✓ admin tidak bisa melihat banner tanpa login
- ✓ admin tidak bisa menambah banner tanpa login

</details>

---

## MetodePembayaranTest
<details>
<summary><strong>Lihat detail</strong></summary>

- ✓ admin bisa melihat daftar metode pembayaran
- ✓ admin bisa menambah metode pembayaran
- ✓ admin tidak bisa menambah metode pembayaran dengan data tidak valid
- ✓ admin bisa melihat detail metode pembayaran dengan ajax
- ✓ admin tidak bisa melihat metode pembayaran yang tidak ada
- ✓ admin bisa update metode pembayaran
- ✓ admin tidak bisa update metode pembayaran dengan data tidak valid
- ✓ admin bisa menghapus metode pembayaran
- ✓ admin tidak bisa menghapus metode pembayaran yang tidak ada
- ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar duplikasi
- ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar karakter khusus
- ✓ admin tidak bisa menambah metode pembayaran dengan nama pembayaran terlalu panjang
- ✓ admin tidak bisa menambah metode pembayaran dengan atas nama terlalu panjang
- ✓ admin tidak bisa menambah metode pembayaran dengan status invalid
- ✓ admin tidak bisa menambah metode pembayaran dengan icon bukan gambar
- ✓ admin tidak bisa menambah metode pembayaran dengan icon terlalu besar

</details>

---

# ❌ FAILING TESTS

## CustomerTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ customer bisa melihat homepage
- ⨯ customer bisa melihat collection
- ⨯ customer bisa melihat about
- ⨯ customer bisa melihat detail produk
- ⨯ customer bisa melihat invoice
- ✓ customer bisa cek invoice dengan kode valid
- ⨯ customer bisa melihat detail transaksi
- ✓ customer bisa menambah produk ke cart
- ⨯ customer bisa melihat cart
- ✓ customer bisa update cart
- ✓ customer bisa remove cart
- ✓ customer bisa melihat form checkout (kosong & valid)
- ⨯ customer bisa simpan checkout (kosong & valid)
- ✓ validasi error qty, produk tidak ada, invoice tidak ada, dll.
- ⨯ customer tidak bisa simpan checkout dengan telepon invalid

</details>

---

## EkspedisiTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ create ekspedisi sukses
- ⨯ create ekspedisi gagal ketika nama duplikasi
- ⨯ create ekspedisi gagal ketika nama karakter khusus

</details>

---

## FaqTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ pertanyaan duplikasi
- ⨯ pertanyaan karakter khusus
- ⨯ jawaban terlalu panjang

</details>

---

## KategoriTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ nama duplikasi
- ⨯ nama karakter khusus
- ⨯ nama hanya angka

</details>

---

## PesananTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ update status transaksi selesai
- ⨯ export excel dengan start date invalid
- ⨯ export excel dengan end date invalid
- ⨯ export excel ketika start > end
- ⨯ export excel tanggal masa depan

</details>

---

## ProdukTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ harga nol
- ⨯ stok negatif
- ⨯ diskon lebih dari 100
- ⨯ nama duplikasi
- ⨯ nama karakter khusus
- ⨯ deskripsi terlalu panjang

</details>

---

## UkuranTest — ❌ Fail
<details>
<summary><strong>Lihat detail error</strong></summary>

- ⨯ nama duplikasi
- ⨯ nama karakter khusus
- ⨯ deskripsi terlalu panjang
- ⨯ nama hanya angka

</details>

---

# 📌 Catatan Tambahan

- Modul dengan **⚠️ Fail (Sudah di Test)** → fungsional utama berjalan tetapi ada edge-case yang gagal.
- Modul dengan **❌ Fail (Belum di Test)** → masih membutuhkan full test coverage.
- Daftar ini bisa menjadi dasar sprint perbaikan & regression test.

---
