# 🧪 Rekap Hasil Testing

Dokumentasi ini merangkum seluruh hasil testing untuk modul **Produk**, **Kategori**, dan **Ukuran**.
Setiap test berikut **mengharapkan validasi gagal** dan munculnya `session()->get('errors')`, namun validasi di controller tidak berjalan sehingga **session tidak memiliki key `errors`**, menyebabkan test gagal.

---

# # 📦 Modul Produk

---

## ### 1. create_produk_gagal_ketika_harga_nol()

### ✔️ Ekspektasi

* `harga = 0` → harus gagal validasi
* Rule seharusnya:

  ```
  'harga' => 'required|numeric|min:1'
  ```
* Redirect 302
* Session harus berisi error `harga`

### ❌ Kenyataan

* `harga = 0` dianggap valid
* Tidak ada error validasi
* Session tidak memiliki `errors`

> Test gagal: **Session is missing expected key [errors]**

---

## ### 2. create_produk_gagal_ketika_stok_negatif()

### ✔️ Ekspektasi

* `stok_produk = -5` → harus gagal
* Rule:

  ```
  'stok_produk' => 'required|integer|min:0'
  ```
* Redirect 302
* Error harus muncul di session

### ❌ Kenyataan

* Nilai negatif diterima
* Tidak ada error validasi

> Test gagal: **Session is missing expected key [errors]**

---

## ### 3. create_produk_gagal_ketika_diskon_lebih_dari_100()

### ✔️ Ekspektasi

* Input: `diskon = 150`
* Rule:

  ```
  'diskon' => 'required|integer|min:0|max:100'
  ```
* Redirect 302
* Harus ada session error `diskon`

### ❌ Kenyataan

* Diskon 150 dianggap valid
* Tidak ada error validasi

> Test gagal: **Session is missing expected key [errors]**

---

## ### 4. create_produk_gagal_ketika_nama_produk_duplikasi()

### ✔️ Ekspektasi

* `nama_produk` duplikat → harus gagal
* Rule seharusnya:

  ```
  'nama_produk' => 'required|string|unique:t_produk,nama_produk,' . $id . ',produk_id'
  ```
* Redirect 302
* Session harus berisi error

### ❌ Kenyataan

* Tidak ada validasi unique
* Duplikasi diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 5. create_produk_gagal_ketika_nama_produk_karakter_khusus()

### ✔️ Ekspektasi

* Input: `Hijab@#$%^&*()`
* Rule:

  ```
  'nama_produk' => 'required|string|max:255|regex:/^[a-zA-Z0-9\s]+$/
  ```
* Harus gagal

### ❌ Kenyataan

* Tidak ada regex
* Karakter special diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 6. create_produk_gagal_ketika_deskripsi_terlalu_panjang()

### ✔️ Ekspektasi

* Deskripsi panjang → invalid
* Rule:

  ```
  'deskripsi' => 'required|string|max:1000'
  ```

### ❌ Kenyataan

* Tidak ada rule max
* Deskripsi sangat panjang dianggap valid

> Test gagal: **Session is missing expected key [errors]**

---

# # 🗂️ Modul Kategori

---

## ### 1. create_kategori_gagal_ketika_nama_duplikasi()

### ✔️ Ekspektasi

* `nama_kategori` duplikat → invalid
* Rule:

  ```
  'nama_kategori' => 'required|string|max:255|unique:m_kategori,nama_kategori'
  ```

### ❌ Kenyataan

* Tidak ada rule unique
* Duplikasi dianggap valid

> Test gagal: **Session is missing expected key [errors]**

---

## ### 2. create_kategori_gagal_ketika_nama_karakter_khusus()

### ✔️ Ekspektasi

* Input seperti `"Hijab@#$%"` harus gagal
* Rule seharusnya:

  ```
  'regex:/^[A-Za-z0-9\s\-.,()]+$/
  ```

### ❌ Kenyataan

* Validasi tidak membatasi simbol
* Karakter khusus diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 3. create_kategori_gagal_ketika_nama_angka_saja()

### ✔️ Ekspektasi

* `"123456"` harus gagal
* Rule harus mewajibkan huruf:

  ```
  'regex:/[A-Za-z]/'
  ```

### ❌ Kenyataan

* Rule `string` mengizinkan angka
* Input numerik murni dianggap valid

> Test gagal: **Session is missing expected key [errors]**

---

# # 📏 Modul Ukuran

---

## ### 1. create_ukuran_gagal_ketika_nama_duplikasi()

### ✔️ Ekspektasi

* `nama_ukuran` duplikat → gagal
* Rule:

  ```
  'nama_ukuran' => 'required|string|max:50|unique:m_ukuran,nama_ukuran'
  ```

### ❌ Kenyataan

* Tidak ada rule unique
* Duplikasi diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 2. create_ukuran_gagal_ketika_nama_karakter_khusus()

### ✔️ Ekspektasi

* Input `XL@#$%^` harus ditolak
* Rule:

  ```
  'regex:/^[A-Za-z0-9\s\-]+$/'
  ```

### ❌ Kenyataan

* Tidak ada regex
* Karakter khusus diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 3. create_ukuran_gagal_ketika_deskripsi_terlalu_panjang()

### ✔️ Ekspektasi

* Deskripsi panjang → invalid
* Rule:

  ```
  'deskripsi' => 'nullable|string|max:255'
  ```

### ❌ Kenyataan

* Tidak ada rule max
* Deskripsi sangat panjang diterima

> Test gagal: **Session is missing expected key [errors]**

---

## ### 4. create_ukuran_gagal_ketika_nama_hanya_angka()

### ✔️ Ekspektasi

* `"123"` harus invalid
* Rule wajib huruf:

  ```
  'regex:/[A-Za-z]/'
  ```

### ❌ Kenyataan

* Rule string masih menerima angka
* Input numerik diterima

> Test gagal: **Session is missing expected key [errors]**

---

# # 🎯 Ringkasan Perbaikan Utama

| Modul    | Kasus             | Penyebab Utama       | Solusi Validasi                                  |            |         |           |
| -------- | ----------------- | -------------------- | ------------------------------------------------ | ---------- | ------- | --------- |
| Produk   | harga = 0         | Tidak ada rule min:1 | `'harga' => 'required                            | numeric    | min:1'` |           |
| Produk   | stok negatif      | Tidak ada min:0      | `'stok_produk' => 'required                      | integer    | min:0'` |           |
| Produk   | diskon > 100      | Tidak ada max:100    | `'diskon' => 'required                           | integer    | min:0   | max:100'` |
| Produk   | nama duplikat     | Tidak ada unique     | `'nama_produk' => 'unique:t_produk,nama_produk'` |            |         |           |
| Produk   | karakter khusus   | Tidak ada regex      | `'regex:/^[A-Za-z0-9\s]+$/'`                     |            |         |           |
| Produk   | deskripsi panjang | Tidak ada max        | `'deskripsi' => 'string                          | max:1000'` |         |           |
| Kategori | nama duplikat     | Tidak ada unique     | `'unique:m_kategori,nama_kategori'`              |            |         |           |
| Kategori | karakter khusus   | Tidak ada regex      | `'regex:/^[A-Za-z0-9\s\-.,()]+$/'`               |            |         |           |
| Kategori | angka saja        | Tidak wajib huruf    | `'regex:/[A-Za-z]/'`                             |            |         |           |
| Ukuran   | nama duplikat     | Tidak ada unique     | `'unique:m_ukuran,nama_ukuran'`                  |            |         |           |
| Ukuran   | karakter khusus   | Tidak ada regex      | `'regex:/^[A-Za-z0-9\s\-]+$/'`                   |            |         |           |
| Ukuran   | deskripsi panjang | Tidak ada max        | `'max:255'`                                      |            |         |           |
| Ukuran   | nama angka saja   | Tidak wajib huruf    | `'regex:/[A-Za-z]/'`                             |            |         |           |