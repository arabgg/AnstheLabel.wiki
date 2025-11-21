# 📘 QA Report – Rekap Hasil Test & Rekomendasi Perbaikan

Dokumen ini merupakan hasil analisa dari seluruh kegagalan unit/feature test yang ditemukan pada sistem, disusun agar mudah dipahami oleh tim developer serta siap ditempel ke GitHub Wiki.

---

## 📑 Daftar Isi

1. AuthTest
2. ProdukTest
3. KategoriTest
4. UkuranTest
5. WarnaTest
6. BahanTest
7. MetodePembayaranTest
8. PesananTest
9. VoucherTest
10. EkspedisiTest
11. FaqTest
12. CustomerTest

---

# 🔐 AuthTest

## Masalah Utama

### Error: `Route [post.login] not defined`

Test mengakses:

```php
route('post.login')
```

Namun route tersebut tidak ditemukan di `web.php`.

### Logout gagal

User masih dianggap login setelah logout.

## ✅ Solusi

Tambahkan route berikut:

```php
Route::post('/login', [AuthController::class, 'login'])->name('post.login');
Route::get('/login', [AuthController::class, 'showLoginForm'])->name('login');
```

Perbaiki logout:

```php
public function logout(Request $request)
{
    Auth::logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();

    return redirect('/home');
}
```

---

# 📦 ProdukTest

## Pola Error

```
Session is missing expected key [errors]
```

Validasi data produk tidak lengkap.

## ✅ Solusi

Tambahkan validasi berikut:

```php
$request->validate([
    'nama_produk' => 'required|unique:t_produk,nama_produk|regex:/^[a-zA-Z0-9\s]+$/',
    'harga' => 'required|numeric|min:1',
    'stok_produk' => 'required|integer|min:0',
    'diskon' => 'nullable|numeric|min:0|max:100',
    'deskripsi' => 'required|max:255',
]);
```

---

# 🗂️ KategoriTest

## Masalah

Data invalid tetap lolos validasi.

## ✅ Solusi

```php
$request->validate([
    'nama_kategori' => [
        'required',
        'unique:m_kategori,nama_kategori',
        'regex:/^[A-Za-z\s]+$/'
    ],
]);
```

---

# 📏 UkuranTest

## ✅ Solusi

```php
$request->validate([
    'nama_ukuran' => [
        'required',
        'unique:m_ukuran,nama_ukuran',
        'regex:/^[A-Za-z\s]+$/'
    ],
    'deskripsi' => 'nullable|max:255',
]);
```

---

# 🎨 WarnaTest

## ✅ Solusi

```php
$request->validate([
    'nama_warna' => [
        'required',
        'unique:m_warna,nama_warna',
        'regex:/^[A-Za-z\s]+$/'
    ],
    'kode_hex' => [
        'required',
        'unique:m_warna,kode_hex',
        'regex:/^#([A-Fa-f0-9]{6})$/'
    ],
]);
```

---

# 🧪 BahanTest

## ✅ Solusi

```php
$request->validate([
    'nama_bahan' => [
        'required',
        'max:100',
        'unique:m_bahan,nama_bahan',
        'regex:/^[A-Za-z\s]+$/'
    ],
    'deskripsi' => 'nullable|max:255',
]);
```

---

# 💳 MetodePembayaranTest

## ✅ Solusi

```php
$request->validate([
    'nama_pembayaran' => 'required|string|max:100',
    'kode_bayar' => [
        'required',
        'string',
        'max:50',
        'unique:t_metode_pembayaran,kode_bayar',
        'regex:/^[A-Z0-9\-]+$/'
    ],
]);
```

---

# 📑 PesananTest

## Update Status Error 500

Tambahkan validasi & handling null:

```php
$request->validate([
    'status_transaksi' => 'required|in:menunggu,dikirim,selesai,dibatalkan'
]);
```

Return JSON wajib:

```php
return response()->json(['success' => true]);
```

## Export tanpa validasi tanggal

Tambahkan:

```php
$request->validate([
    'start_date' => ['nullable', 'date'],
    'end_date' => ['nullable', 'date', 'after_or_equal:start_date'],
]);
```

---

# 🎟️ VoucherTest

## Nilai diskon = 0 tetap lolos

## ✅ Solusi

```php
'nilai_diskon' => 'required|numeric|gt:0'
```

---

# 🚚 EkspedisiTest

## ✅ Solusi

```php
$request->validate([
    'nama_ekspedisi' => [
        'required',
        'unique:m_ekspedisi,nama_ekspedisi',
        'regex:/^[A-Za-z\s]+$/'
    ],
]);
```

---

# ❓ FaqTest

## ✅ Solusi

```php
$request->validate([
    'pertanyaan' => [
        'required',
        'unique:m_faq,pertanyaan',
        'regex:/^[A-Za-z0-9\s\?\.\,]+$/'
    ],
    'jawaban' => 'required|max:500'
]);
```

---

# 🛒 CustomerTest

## Masalah Umum

* View menggunakan variabel undefined
* Redirect tidak sesuai ekspektasi
* Validasi telepon tidak lengkap
* Error voucher dan stok

## ✅ Solusi

Perbaikan penting:

```php
return view('home.checkout.index', compact('cart','total'));
```

Redirect:

```php
return redirect('/cart');
return redirect('/invoice');
```

Validasi telepon:

```php
'telepon' => ['required','numeric','digits_between:10,15']
```

Voucher invalid:

```php
return back()->with('error','Voucher tidak valid');
```

Stok habis:

```php
return redirect('/cart')->with('error','Produk habis stok');
```

---

# ✅ Kesimpulan Akhir

Sebagian besar kegagalan test disebabkan oleh:

* Validasi input yang tidak sesuai standar QA
* View menggunakan variabel yang tidak didefinisikan
* Redirect yang tidak sesuai ekspektasi test

Dengan implementasi solusi di atas, seluruh test diharapkan berubah menjadi ✅ PASS.

---

> 📌 Dokumen ini siap dipaste langsung ke GitHub Wiki dalam format Markdown (.md).
