**PASS  Tests\Feature\AuthTest**
* ✓ user bisa melihat halaman login
* ✓ super admin bisa login dan redirect ke admin dashboard
* ✓ admin bisa login dan redirect ke produk
* ✓ login gagal dengan username salah
* ✓ login gagal dengan password salah
* ✓ login gagal tanpa recaptcha
* ✓ user bisa melihat form change password
* ✓ user bisa change password sukses
* ✓ change password gagal dengan current password salah
* ✓ change password gagal dengan new password kurang dari 6 karakter
* ✓ change password gagal dengan confirmation tidak sama
* ✓ user bisa logout

**PASS  Tests\Feature\BahanTest**
> ✓ create bahan sukses
> ✓ create bahan gagal ketika nama kosong
> ✓ index bahan menampilkan data
> ✓ show bahan menampilkan detail
> ✓ update bahan sukses
> ✓ update bahan gagal ketika nama kosong
> ✓ delete bahan sukses
> ✓ create bahan gagal ketika nama duplikasi
> ✓ create bahan gagal ketika nama karakter khusus
> ✓ create bahan gagal ketika deskripsi kosong
> ✓ create bahan gagal ketika deskripsi terlalu panjang
> ✓ create bahan gagal ketika nama hanya angka

**PASS  Tests\Feature\BannerTest**
✓ admin bisa melihat daftar banner
✓ admin bisa melihat detail banner
✓ admin bisa melihat form edit banner
✓ admin bisa update banner dengan file valid
✓ admin tidak bisa update banner dengan file tidak valid
✓ admin tidak bisa update banner tanpa file
✓ admin bisa melihat form create banner
✓ admin bisa menambah banner dengan file valid
✓ admin tidak bisa menambah banner dengan file tidak valid
✓ admin tidak bisa menambah banner tanpa file
✓ admin tidak bisa menambah banner dengan file terlalu besar
✓ admin tidak bisa menambah banner dengan file bukan gambar
✓ admin tidak bisa menambah banner dengan file resolusi rendah
✓ admin tidak bisa melihat banner tanpa login
✓ admin tidak bisa menambah banner tanpa login

**FAIL  Tests\Feature\CustomerTest**
⨯ customer bisa melihat homepage
⨯ customer bisa melihat collection
⨯ customer bisa melihat about
⨯ customer bisa melihat detail produk
⨯ customer bisa melihat invoice
✓ customer bisa cek invoice dengan kode valid
⨯ customer bisa melihat detail transaksi
✓ customer bisa menambah produk ke cart
⨯ customer bisa melihat cart
✓ customer bisa update cart
✓ customer bisa remove cart
✓ customer bisa melihat form checkout dengan cart kosong
✓ customer bisa melihat form checkout dengan cart valid
⨯ customer bisa simpan checkout dengan cart kosong
⨯ customer bisa simpan checkout dengan cart valid
✓ customer tidak bisa melihat detail produk yang tidak ada
✓ customer tidak bisa cek invoice dengan kode kosong
✓ customer tidak bisa cek invoice dengan kode invalid
✓ customer tidak bisa melihat detail transaksi yang tidak ada
✓ customer tidak bisa menambah produk ke cart dengan produk id tidak ada
✓ customer tidak bisa menambah produk ke cart dengan qty negatif
✓ customer tidak bisa menambah produk ke cart dengan qty nol
✓ customer tidak bisa menambah produk ke cart dengan qty terlalu banyak
✓ customer tidak bisa update cart dengan index tidak ada
✓ customer tidak bisa update cart dengan qty negatif
✓ customer tidak bisa remove cart dengan index tidak ada
✓ customer tidak bisa simpan checkout dengan nama kosong
✓ customer tidak bisa simpan checkout dengan alamat kosong
✓ customer tidak bisa simpan checkout dengan email invalid
⨯ customer tidak bisa simpan checkout dengan telepon invalid
✓ customer tidak bisa simpan checkout dengan metode pembayaran invalid

**FAIL  Tests\Feature\EkspedisiTest**
⨯ create ekspedisi sukses
✓ create ekspedisi dengan icon sukses
✓ create ekspedisi gagal ketika nama kosong
✓ create ekspedisi gagal ketika status kosong
✓ index ekspedisi menampilkan data
✓ show ekspedisi menampilkan detail
✓ update ekspedisi sukses
✓ update ekspedisi dengan icon baru sukses
✓ update ekspedisi gagal ketika nama kosong
✓ delete ekspedisi sukses
⨯ create ekspedisi gagal ketika nama duplikasi
⨯ create ekspedisi gagal ketika nama karakter khusus
✓ create ekspedisi gagal ketika status bukan 0 atau 1
✓ create ekspedisi gagal ketika icon bukan gambar
✓ create ekspedisi gagal ketika icon terlalu besar

**FAIL  Tests\Feature\FaqTest**
✓ create faq sukses
✓ create faq gagal ketika pertanyaan kosong
✓ create faq gagal ketika jawaban kosong
✓ index faq menampilkan data
✓ show faq menampilkan detail
✓ update faq sukses
✓ update faq gagal ketika pertanyaan kosong
✓ update faq gagal ketika jawaban kosong
✓ delete faq sukses
⨯ create faq gagal ketika pertanyaan duplikasi
⨯ create faq gagal ketika pertanyaan karakter khusus
✓ create faq gagal ketika pertanyaan terlalu panjang
⨯ create faq gagal ketika jawaban terlalu panjang
✓ create faq gagal ketika pertanyaan hanya spasi

**FAIL  Tests\Feature\KategoriTest**
✓ create kategori sukses
✓ create kategori gagal ketika nama kosong
✓ create kategori gagal ketika nama terlalu panjang
⨯ create kategori gagal ketika nama duplikasi
⨯ create kategori gagal ketika nama karakter khusus
✓ create kategori gagal ketika nama hanya spasi
⨯ create kategori gagal ketika nama angka saja
✓ index kategori menampilkan data
✓ show kategori menampilkan detail
✓ show kategori gagal ketika kategori tidak ada
✓ update kategori sukses
✓ update kategori gagal ketika nama kosong
✓ update kategori gagal ketika kategori tidak ada
✓ delete kategori sukses
✓ delete kategori gagal ketika kategori tidak ada

**PASS  Tests\Feature\MetodePembayaranTest**
✓ admin bisa melihat daftar metode pembayaran
✓ admin bisa menambah metode pembayaran
✓ admin tidak bisa menambah metode pembayaran dengan data tidak valid
✓ admin bisa melihat detail metode pembayaran dengan ajax
✓ admin tidak bisa melihat metode pembayaran yang tidak ada
✓ admin bisa update metode pembayaran
✓ admin tidak bisa update metode pembayaran dengan data tidak valid
✓ admin bisa menghapus metode pembayaran
✓ admin tidak bisa menghapus metode pembayaran yang tidak ada
✓ admin tidak bisa menambah metode pembayaran dengan kode bayar duplikasi
✓ admin tidak bisa menambah metode pembayaran dengan kode bayar karakter khusus
✓ admin tidak bisa menambah metode pembayaran dengan nama pembayaran terlalu panjang
✓ admin tidak bisa menambah metode pembayaran dengan atas nama terlalu panjang
✓ admin tidak bisa menambah metode pembayaran dengan status invalid
✓ admin tidak bisa menambah metode pembayaran dengan icon bukan gambar
✓ admin tidak bisa menambah metode pembayaran dengan icon terlalu besar

**FAIL  Tests\Feature\PesananTest**
✓ admin bisa melihat daftar pesanan
✓ admin bisa melihat detail pesanan
✓ admin bisa update status transaksi dengan data valid
✓ admin tidak bisa update status transaksi dengan data tidak valid
✓ admin bisa export excel semua data
✓ admin bisa export excel dengan filter tanggal
✓ admin bisa export excel hanya start date
✓ admin bisa export excel hanya end date
✓ admin bisa update status transaksi menunggu pembayaran
✓ admin bisa update status transaksi dikemas
✓ admin bisa update status transaksi dikirim
⨯ admin bisa update status transaksi selesai
✓ admin bisa update status transaksi batal
✓ admin tidak bisa update status transaksi tanpa login
✓ admin tidak bisa melihat pesanan tanpa login
✓ admin tidak bisa melihat detail pesanan tanpa login
✓ admin tidak bisa update status transaksi dengan status invalid
✓ admin tidak bisa update status transaksi dengan status kosong
⨯ admin tidak bisa export excel dengan start date invalid
⨯ admin tidak bisa export excel dengan end date invalid
⨯ admin tidak bisa export excel dengan start date lebih besar dari end date
⨯ admin tidak bisa export excel dengan tanggal masa depan

**FAIL  Tests\Feature\ProdukTest**
✓ create produk minimal fields sukses
✓ create produk gagal ketika nama kosong
✓ create produk gagal ketika harga bukan angka
✓ create produk gagal ketika harga negatif
⨯ create produk gagal ketika harga nol
⨯ create produk gagal ketika stok negatif
✓ create produk gagal ketika diskon negatif
⨯ create produk gagal ketika diskon lebih dari 100
✓ create produk gagal ketika foto utama bukan gambar
✓ create produk gagal ketika foto utama terlalu besar
✓ create produk gagal ketika ukuran id kosong
✓ create produk gagal ketika warna id kosong
⨯ create produk gagal ketika nama produk duplikasi
⨯ create produk gagal ketika nama produk karakter khusus
⨯ create produk gagal ketika deskripsi terlalu panjang
✓ index produk menampilkan data
✓ show produk menampilkan detail
✓ update produk sukses
✓ update produk gagal ketika nama kosong
✓ delete produk sukses
✓ update produk gagal ketika produk tidak ada
✓ show produk gagal ketika produk tidak ada

**FAIL  Tests\Feature\UkuranTest**
✓ create ukuran sukses
✓ create ukuran gagal ketika tanpa deskripsi
✓ create ukuran gagal ketika nama kosong
✓ create ukuran gagal ketika nama terlalu panjang
✓ index ukuran menampilkan data
✓ show ukuran menampilkan detail
✓ update ukuran sukses
✓ update ukuran gagal ketika nama kosong
✓ update ukuran gagal ketika ukuran tidak ada
✓ delete ukuran sukses
✓ delete ukuran gagal ketika ukuran tidak ada
⨯ create ukuran gagal ketika nama duplikasi
⨯ create ukuran gagal ketika nama karakter khusus
✓ create ukuran gagal ketika deskripsi kosong
⨯ create ukuran gagal ketika deskripsi terlalu panjang
⨯ create ukuran gagal ketika nama hanya angka
✓ show ukuran gagal ketika ukuran tidak ada