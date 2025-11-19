# PASS  Tests\Feature\AuthTest

***
1. ✓ user bisa melihat halaman login
1. ✓ super admin bisa login dan redirect ke admin dashboard
1. ✓ admin bisa login dan redirect ke produk
1. ✓ login gagal dengan username salah
1. ✓ login gagal dengan password salah
1. ✓ login gagal tanpa recaptcha
1. ✓ user bisa melihat form change password
1. ✓ user bisa change password sukses
1. ✓ change password gagal dengan current password salah
1. ✓ change password gagal dengan new password kurang dari 6 karakter
1. ✓ change password gagal dengan confirmation tidak sama
1. ✓ user bisa logout

# PASS  Tests\Feature\BahanTest

***
1. ✓ create bahan sukses
1. ✓ create bahan gagal ketika nama kosong
1. ✓ index bahan menampilkan data
1. ✓ show bahan menampilkan detail
1. ✓ update bahan sukses
1. ✓ update bahan gagal ketika nama kosong
1. ✓ delete bahan sukses
1. ✓ create bahan gagal ketika nama duplikasi
1. ✓ create bahan gagal ketika nama karakter khusus
1. ✓ create bahan gagal ketika deskripsi kosong
1. ✓ create bahan gagal ketika deskripsi terlalu panjang
1. ✓ create bahan gagal ketika nama hanya angka

# PASS  Tests\Feature\BannerTest

***
1. ✓ admin bisa melihat daftar banner
1. ✓ admin bisa melihat detail banner
1. ✓ admin bisa melihat form edit banner
1. ✓ admin bisa update banner dengan file valid
1. ✓ admin tidak bisa update banner dengan file tidak valid
1. ✓ admin tidak bisa update banner tanpa file
1. ✓ admin bisa melihat form create banner
1. ✓ admin bisa menambah banner dengan file valid
1. ✓ admin tidak bisa menambah banner dengan file tidak valid
1. ✓ admin tidak bisa menambah banner tanpa file
1. ✓ admin tidak bisa menambah banner dengan file terlalu besar
1. ✓ admin tidak bisa menambah banner dengan file bukan gambar
1. ✓ admin tidak bisa menambah banner dengan file resolusi rendah
1. ✓ admin tidak bisa melihat banner tanpa login
1. ✓ admin tidak bisa menambah banner tanpa login

# FAIL  Tests\Feature\CustomerTest

***
1. ⨯ customer bisa melihat homepage
1. ⨯ customer bisa melihat collection
1. ⨯ customer bisa melihat about
1. ⨯ customer bisa melihat detail produk
1. ⨯ customer bisa melihat invoice
1. ✓ customer bisa cek invoice dengan kode valid
1. ⨯ customer bisa melihat detail transaksi
1. ✓ customer bisa menambah produk ke cart
1. ⨯ customer bisa melihat cart
1. ✓ customer bisa update cart
1. ✓ customer bisa remove cart
1. ✓ customer bisa melihat form checkout dengan cart kosong
1. ✓ customer bisa melihat form checkout dengan cart valid
1. ⨯ customer bisa simpan checkout dengan cart kosong
1. ⨯ customer bisa simpan checkout dengan cart valid
1. ✓ customer tidak bisa melihat detail produk yang tidak ada
1. ✓ customer tidak bisa cek invoice dengan kode kosong
1. ✓ customer tidak bisa cek invoice dengan kode invalid
1. ✓ customer tidak bisa melihat detail transaksi yang tidak ada
1. ✓ customer tidak bisa menambah produk ke cart dengan produk id tidak ada
1. ✓ customer tidak bisa menambah produk ke cart dengan qty negatif
1. ✓ customer tidak bisa menambah produk ke cart dengan qty nol
1. ✓ customer tidak bisa menambah produk ke cart dengan qty terlalu banyak
1. ✓ customer tidak bisa update cart dengan index tidak ada
1. ✓ customer tidak bisa update cart dengan qty negatif
1. ✓ customer tidak bisa remove cart dengan index tidak ada
1. ✓ customer tidak bisa simpan checkout dengan nama kosong
1. ✓ customer tidak bisa simpan checkout dengan alamat kosong
1. ✓ customer tidak bisa simpan checkout dengan email invalid
1. ⨯ customer tidak bisa simpan checkout dengan telepon invalid
1. ✓ customer tidak bisa simpan checkout dengan metode pembayaran invalid

# FAIL  Tests\Feature\EkspedisiTest

***
1. ⨯ create ekspedisi sukses
1. ✓ create ekspedisi dengan icon sukses
1. ✓ create ekspedisi gagal ketika nama kosong
1. ✓ create ekspedisi gagal ketika status kosong
1. ✓ index ekspedisi menampilkan data
1. ✓ show ekspedisi menampilkan detail
1. ✓ update ekspedisi sukses
1. ✓ update ekspedisi dengan icon baru sukses
1. ✓ update ekspedisi gagal ketika nama kosong
1. ✓ delete ekspedisi sukses
1. ⨯ create ekspedisi gagal ketika nama duplikasi
1. ⨯ create ekspedisi gagal ketika nama karakter khusus
1. ✓ create ekspedisi gagal ketika status bukan 0 atau 1
1. ✓ create ekspedisi gagal ketika icon bukan gambar
1. ✓ create ekspedisi gagal ketika icon terlalu besar

# FAIL  Tests\Feature\FaqTest

***
1. ✓ create faq sukses
1. ✓ create faq gagal ketika pertanyaan kosong
1. ✓ create faq gagal ketika jawaban kosong
1. ✓ index faq menampilkan data
1. ✓ show faq menampilkan detail
1. ✓ update faq sukses
1. ✓ update faq gagal ketika pertanyaan kosong
1. ✓ update faq gagal ketika jawaban kosong
1. ✓ delete faq sukses
1. ⨯ create faq gagal ketika pertanyaan duplikasi
1. ⨯ create faq gagal ketika pertanyaan karakter khusus
1. ✓ create faq gagal ketika pertanyaan terlalu panjang
1. ⨯ create faq gagal ketika jawaban terlalu panjang
1. ✓ create faq gagal ketika pertanyaan hanya spasi

# FAIL  Tests\Feature\KategoriTest

***
1. ✓ create kategori sukses
1. ✓ create kategori gagal ketika nama kosong
1. ✓ create kategori gagal ketika nama terlalu panjang
1. ⨯ create kategori gagal ketika nama duplikasi
1. ⨯ create kategori gagal ketika nama karakter khusus
1. ✓ create kategori gagal ketika nama hanya spasi
1. ⨯ create kategori gagal ketika nama angka saja
1. ✓ index kategori menampilkan data
1. ✓ show kategori menampilkan detail
1. ✓ show kategori gagal ketika kategori tidak ada
1. ✓ update kategori sukses
1. ✓ update kategori gagal ketika nama kosong
1. ✓ update kategori gagal ketika kategori tidak ada
1. ✓ delete kategori sukses
1. ✓ delete kategori gagal ketika kategori tidak ada

# PASS  Tests\Feature\MetodePembayaranTest

***
1. ✓ admin bisa melihat daftar metode pembayaran
1. ✓ admin bisa menambah metode pembayaran
1. ✓ admin tidak bisa menambah metode pembayaran dengan data tidak valid
1. ✓ admin bisa melihat detail metode pembayaran dengan ajax
1. ✓ admin tidak bisa melihat metode pembayaran yang tidak ada
1. ✓ admin bisa update metode pembayaran
1. ✓ admin tidak bisa update metode pembayaran dengan data tidak valid
1. ✓ admin bisa menghapus metode pembayaran
1. ✓ admin tidak bisa menghapus metode pembayaran yang tidak ada
1. ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar duplikasi
1. ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar karakter khusus
1. ✓ admin tidak bisa menambah metode pembayaran dengan nama pembayaran terlalu panjang
1. ✓ admin tidak bisa menambah metode pembayaran dengan atas nama terlalu panjang
1. ✓ admin tidak bisa menambah metode pembayaran dengan status invalid
1. ✓ admin tidak bisa menambah metode pembayaran dengan icon bukan gambar
1. ✓ admin tidak bisa menambah metode pembayaran dengan icon terlalu besar

# FAIL  Tests\Feature\PesananTest

***
1. ✓ admin bisa melihat daftar pesanan
1. ✓ admin bisa melihat detail pesanan
1. ✓ admin bisa update status transaksi dengan data valid
1. ✓ admin tidak bisa update status transaksi dengan data tidak valid
1. ✓ admin bisa export excel semua data
1. ✓ admin bisa export excel dengan filter tanggal
1. ✓ admin bisa export excel hanya start date
1. ✓ admin bisa export excel hanya end date
1. ✓ admin bisa update status transaksi menunggu pembayaran
1. ✓ admin bisa update status transaksi dikemas
1. ✓ admin bisa update status transaksi dikirim
1. ⨯ admin bisa update status transaksi selesai
1. ✓ admin bisa update status transaksi batal
1. ✓ admin tidak bisa update status transaksi tanpa login
1. ✓ admin tidak bisa melihat pesanan tanpa login
1. ✓ admin tidak bisa melihat detail pesanan tanpa login
1. ✓ admin tidak bisa update status transaksi dengan status invalid
1. ✓ admin tidak bisa update status transaksi dengan status kosong
1. ⨯ admin tidak bisa export excel dengan start date invalid
1. ⨯ admin tidak bisa export excel dengan end date invalid
1. ⨯ admin tidak bisa export excel dengan start date lebih besar dari end date
1. ⨯ admin tidak bisa export excel dengan tanggal masa depan

# FAIL  Tests\Feature\ProdukTest

***
1. ✓ create produk minimal fields sukses
1. ✓ create produk gagal ketika nama kosong
1. ✓ create produk gagal ketika harga bukan angka
1. ✓ create produk gagal ketika harga negatif
1. ⨯ create produk gagal ketika harga nol
1. ⨯ create produk gagal ketika stok negatif
1. ✓ create produk gagal ketika diskon negatif
1. ⨯ create produk gagal ketika diskon lebih dari 100
1. ✓ create produk gagal ketika foto utama bukan gambar
1. ✓ create produk gagal ketika foto utama terlalu besar
1. ✓ create produk gagal ketika ukuran id kosong
1. ✓ create produk gagal ketika warna id kosong
1. ⨯ create produk gagal ketika nama produk duplikasi
1. ⨯ create produk gagal ketika nama produk karakter khusus
1. ⨯ create produk gagal ketika deskripsi terlalu panjang
1. ✓ index produk menampilkan data
1. ✓ show produk menampilkan detail
1. ✓ update produk sukses
1. ✓ update produk gagal ketika nama kosong
1. ✓ delete produk sukses
1. ✓ update produk gagal ketika produk tidak ada
1. ✓ show produk gagal ketika produk tidak ada

# FAIL  Tests\Feature\UkuranTest

***
1. ✓ create ukuran sukses
1. ✓ create ukuran gagal ketika tanpa deskripsi
1. ✓ create ukuran gagal ketika nama kosong
1. ✓ create ukuran gagal ketika nama terlalu panjang
1. ✓ index ukuran menampilkan data
1. ✓ show ukuran menampilkan detail
1. ✓ update ukuran sukses
1. ✓ update ukuran gagal ketika nama kosong
1. ✓ update ukuran gagal ketika ukuran tidak ada
1. ✓ delete ukuran sukses
1. ✓ delete ukuran gagal ketika ukuran tidak ada
1. ⨯ create ukuran gagal ketika nama duplikasi
1. ⨯ create ukuran gagal ketika nama karakter khusus
1. ✓ create ukuran gagal ketika deskripsi kosong
1. ⨯ create ukuran gagal ketika deskripsi terlalu panjang
1. ⨯ create ukuran gagal ketika nama hanya angka
1. ✓ show ukuran gagal ketika ukuran tidak ada