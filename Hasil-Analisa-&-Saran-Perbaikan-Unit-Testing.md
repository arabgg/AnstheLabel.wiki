---

# 🧪 Rekap Hasil Testing – Produk & Kategori

Dokumentasi ini berisi rangkuman hasil testing yang menunjukkan bahwa sejumlah validasi belum berjalan sesuai harapan. Setiap test berikut **seharusnya menghasilkan error validasi**, namun **controller tidak memunculkan session errors**, sehingga test gagal.

---

# ## 📦 Modul: Produk

---

## 1. **create_produk_gagal_ketika_harga_nol()**

### ✔️ Ekspektasi

* Input: `harga = 0`
* Harus gagal validasi
* Aturan yang benar:

  ```
  'harga' => 'required|numeric|min:1'
  ```
* Response harus: Redirect **302**
* `session()->get('errors')` harus berisi error untuk field `harga`

### ❌ Kenyataan

* Payload `harga = 0` dianggap valid
* Tidak ada error validasi
* Tidak ada `session()->get('errors')`
* Test gagal dengan pesan:

  > Session is missing expected key [errors]

---

## 2. **create_produk_gagal_ketika_stok_negatif()**

### ✔️ Ekspektasi

* Input: `stok_produk = -5`
* Harus gagal validasi
* Aturan yang benar:

  ```
  'stok_produk' => 'required|integer|min:0'
  ```
* Redirect 302
* Session harus memiliki error pada `stok_produk`

### ❌ Kenyataan

* Nilai negatif **tidak dianggap salah**
* Tidak ada error validasi
* Tidak ada session errors
* Test gagal dengan pesan:

  > Session is missing expected key [errors]

---

## 3. **create_produk_gagal_ketika_diskon_lebih_dari_100()**

### ✔️ Ekspektasi

* Input: `diskon = 150`
* Harus gagal validasi
* Aturan yang benar:

  ```
  'diskon' => 'required|integer|min:0|max:100'
  ```
* Redirect 302
* Session harus berisi error `diskon`

### ❌ Kenyataan

* Diskon 150 diterima sebagai valid
* Tidak ada error validasi
* Tidak ada session errors
* Test gagal dengan pesan:

  > Session is missing expected key [errors]

---

## 4. **create_produk_gagal_ketika_nama_produk_duplikasi()**

### ✔️ Ekspektasi

* Produk dengan nama sama sudah ada di database
* Input nama produk duplikat harus ditolak
* Aturan validasi seharusnya:

  ```
  'nama_produk' => 'required|string|unique:t_produk,nama_produk,' . $id . ',produk_id'
  ```
* Redirect 302
* Session harus memiliki error `nama_produk`

### ❌ Kenyataan

* Validasi `unique` tidak dijalankan
* Tidak ada error validasi
* Session tidak punya `errors`
* Test gagal:

  > Session is missing expected key [errors]

---

## 5. **create_produk_gagal_ketika_nama_produk_karakter_khusus()**

### ✔️ Ekspektasi

* Input: `Hijab@#$%^&*()`
* Harus gagal validasi karena mengandung karakter ilegal
* Aturan yang benar:

  ```
  'nama_produk' => 'required|string|max:255|regex:/^[a-zA-Z0-9\s]+$/
  ```
* Redirect 302
* Session harus berisi error untuk `nama_produk`

### ❌ Kenyataan

* Regex/sanitasi tidak diterapkan
* Laravel menganggap string tersebut valid
* Tidak ada error validasi
* Session errors kosong
* Test gagal:

  > Session is missing expected key [errors]

---

## 6. **create_produk_gagal_ketika_deskripsi_terlalu_panjang()**

### ✔️ Ekspektasi

* Input: deskripsi sangat panjang (melebihi batas)
* Aturan seharusnya:

  ```
  'deskripsi' => 'required|string|max:1000'
  ```
* Redirect 302
* Session harus berisi `errors['deskripsi']`

### ❌ Kenyataan

* Tidak ada aturan `max:` pada field deskripsi
* Deskripsi panjang diterima
* Tidak ada error validasi
* Test gagal:

  > Session is missing expected key [errors]

---

---

# ## 🗂️ Modul: Kategori

---

## 1. **create_kategori_gagal_ketika_nama_duplikasi()**

### ✔️ Ekspektasi

* `nama_kategori` duplikat → harus gagal
* Redirect 302
* Session harus memiliki error untuk `nama_kategori`

Validasi seharusnya:

```
'nama_kategori' => 'required|string|max:255|unique:m_kategori,nama_kategori'
```

### ❌ Kenyataan

* Validasi gagal mendeteksi duplikasi
* Tidak ada session errors
* Test gagal:

  > Session is missing expected key [errors]

---

## 2. **create_kategori_gagal_ketika_nama_karakter_khusus()**

### ✔️ Ekspektasi

* `nama_kategori` = `"Hijab@#$%^&*()"`
* Harus gagal validasi karakter ilegal
* Redirect 302
* Session harus berisi error `nama_kategori`

Validasi ideal:

```
'nama_kategori' => [
  'required',
  'string',
  'max:255',
  'unique:m_kategori,nama_kategori',
  'regex:/^[A-Za-z0-9\s\-.,()]+$/'
]
```

### ❌ Kenyataan

* Karakter khusus tidak ditolak
* Tidak ada error validasi
* Tidak ada entry session errors
* Test gagal:

  > Session is missing expected key [errors]

---

## 3. **create_kategori_gagal_ketika_nama_angka_saja()**

### ✔️ Ekspektasi

* Input: `"123456"`
* Harus gagal validasi
* Redirect 302
* Session harus memiliki error `nama_kategori`

Validasi umum:

```
'regex:/[A-Za-z]/'  // minimal mengandung huruf
```

### ❌ Kenyataan

* Angka saja dianggap valid
* Tidak ada error validasi
* Tidak ada session errors
* Test gagal:

  > Session is missing expected key [errors]

---

# 🎯 **Ringkasan Masalah Utama**

* Banyak field **tidak memiliki aturan validasi yang sesuai** (min, max, regex, unique).
* Controller **tidak mengembalikan session errors**, sehingga test gagal.
* Laravel menerima input yang seharusnya ditolak.