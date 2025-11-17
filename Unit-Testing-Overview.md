| Modul / Menu                       | Status |
|------------------------------------|:------:|
| Auth                               | ✅ Pass |
| Produk                             | ❌ Fail |
| Kategori                           | ❌ Fail |
| Ukuran                             | ❌ Fail |
| Warna                              | ✅ Pass |
| Bahan                              | ✅ Pass |
| Metode Pembayaran                  | ✅ Pass |
| Pesanan                            | ❌ Fail |
| Banner                             | ❌ Fail |
| Voucher                            | ❌ Fail |
| Ekspedisi                          | ❌ Fail |
| Faq                                | ❌ Fail |
| Customer (Landing Page, Checkout)  | ❌ Fail |

PASS  Tests\Feature\AuthTest
  ✓ user bisa melihat halaman login                                                                                                                                                           13.04s  
  ✓ super admin bisa login dan redirect ke admin dashboard                                                                                                                                     6.10s  
  ✓ admin bisa login dan redirect ke produk                                                                                                                                                    0.08s  
  ✓ login gagal dengan username salah                                                                                                                                                          0.09s  
  ✓ login gagal dengan password salah                                                                                                                                                          0.04s  
  ✓ login gagal tanpa recaptcha                                                                                                                                                                0.06s  
  ✓ user bisa melihat form change password                                                                                                                                                     0.69s  
  ✓ user bisa change password sukses                                                                                                                                                           0.51s  
  ✓ change password gagal dengan current password salah                                                                                                                                        0.18s  
  ✓ change password gagal dengan new password kurang dari 6 karakter                                                                                                                           0.20s  
  ✓ change password gagal dengan confirmation tidak sama                                                                                                                                       0.04s  
  ✓ user bisa logout                                                                                                                                                                           0.08s  

   PASS  Tests\Feature\BahanTest
  ✓ create bahan sukses                                                                                                                                                                        4.36s  
  ✓ create bahan gagal ketika nama kosong                                                                                                                                                      0.06s  
  ✓ index bahan menampilkan data                                                                                                                                                               0.58s  
  ✓ show bahan menampilkan detail                                                                                                                                                              0.13s  
  ✓ update bahan sukses                                                                                                                                                                        0.32s  
  ✓ update bahan gagal ketika nama kosong                                                                                                                                                      0.19s  
  ✓ delete bahan sukses                                                                                                                                                                        0.07s  
  ✓ create bahan gagal ketika nama duplikasi                                                                                                                                                   0.08s  
  ✓ create bahan gagal ketika nama karakter khusus                                                                                                                                             0.03s  
  ✓ create bahan gagal ketika deskripsi kosong                                                                                                                                                 0.04s  
  ✓ create bahan gagal ketika deskripsi terlalu panjang                                                                                                                                        0.04s  
  ✓ create bahan gagal ketika nama hanya angka                                                                                                                                                 0.07s  

   PASS  Tests\Feature\BannerTest
  ✓ admin bisa melihat daftar banner                                                                                                                                                           9.29s  
  ✓ admin bisa melihat detail banner                                                                                                                                                           0.15s  
  ✓ admin bisa melihat form edit banner                                                                                                                                                        0.10s  
  ✓ admin bisa update banner dengan file valid                                                                                                                                                 3.81s  
  ✓ admin tidak bisa update banner dengan file tidak valid                                                                                                                                     0.06s  
  ✓ admin tidak bisa update banner tanpa file                                                                                                                                                  0.04s  
  ✓ admin bisa melihat form create banner                                                                                                                                                      0.04s  
  ✓ admin bisa menambah banner dengan file valid                                                                                                                                               0.03s  
  ✓ admin tidak bisa menambah banner dengan file tidak valid                                                                                                                                   0.03s  
  ✓ admin tidak bisa menambah banner tanpa file                                                                                                                                                0.03s  
  ✓ admin tidak bisa menambah banner dengan file terlalu besar                                                                                                                                 0.04s  
  ✓ admin tidak bisa menambah banner dengan file bukan gambar                                                                                                                                  0.04s  
  ✓ admin tidak bisa menambah banner dengan file resolusi rendah                                                                                                                               0.03s  
  ✓ admin tidak bisa melihat banner tanpa login                                                                                                                                                0.06s  
  ✓ admin tidak bisa menambah banner tanpa login                                                                                                                                               0.03s  

   FAIL  Tests\Feature\CustomerTest
  ⨯ customer bisa melihat homepage                                                                                                                                                            14.60s  
  ⨯ customer bisa melihat collection                                                                                                                                                           1.39s  
  ⨯ customer bisa melihat about                                                                                                                                                                0.54s  
  ⨯ customer bisa melihat detail produk                                                                                                                                                        1.65s  
  ⨯ customer bisa melihat invoice                                                                                                                                                              0.46s  
  ✓ customer bisa cek invoice dengan kode valid                                                                                                                                                3.63s  
  ⨯ customer bisa melihat detail transaksi                                                                                                                                                     0.97s  
  ✓ customer bisa menambah produk ke cart                                                                                                                                                      0.12s  
  ⨯ customer bisa melihat cart                                                                                                                                                                 0.62s  
  ✓ customer bisa update cart                                                                                                                                                                  0.05s  
  ✓ customer bisa remove cart                                                                                                                                                                  0.05s  
  ✓ customer bisa melihat form checkout dengan cart kosong                                                                                                                                     0.06s  
  ✓ customer bisa melihat form checkout dengan cart valid                                                                                                                                      0.55s  
  ⨯ customer bisa simpan checkout dengan cart kosong                                                                                                                                           2.33s  
  ⨯ customer bisa simpan checkout dengan cart valid                                                                                                                                            0.08s  
  ✓ customer tidak bisa melihat detail produk yang tidak ada                                                                                                                                   0.64s  
  ✓ customer tidak bisa cek invoice dengan kode kosong                                                                                                                                         0.05s  
  ✓ customer tidak bisa cek invoice dengan kode invalid                                                                                                                                        0.05s  
  ✓ customer tidak bisa melihat detail transaksi yang tidak ada                                                                                                                                0.04s  
  ✓ customer tidak bisa menambah produk ke cart dengan produk id tidak ada                                                                                                                     0.04s  
  ✓ customer tidak bisa menambah produk ke cart dengan qty negatif                                                                                                                             0.05s  
  ✓ customer tidak bisa menambah produk ke cart dengan qty nol                                                                                                                                 0.04s  
  ✓ customer tidak bisa menambah produk ke cart dengan qty terlalu banyak                                                                                                                      0.06s  
  ✓ customer tidak bisa update cart dengan index tidak ada                                                                                                                                     0.03s  
  ✓ customer tidak bisa update cart dengan qty negatif                                                                                                                                         0.02s  
  ✓ customer tidak bisa remove cart dengan index tidak ada                                                                                                                                     0.02s  
  ✓ customer tidak bisa simpan checkout dengan nama kosong                                                                                                                                     0.05s  
  ✓ customer tidak bisa simpan checkout dengan alamat kosong                                                                                                                                   0.06s  
  ✓ customer tidak bisa simpan checkout dengan email invalid                                                                                                                                   0.29s  
  ⨯ customer tidak bisa simpan checkout dengan telepon invalid                                                                                                                                 0.05s  
  ✓ customer tidak bisa simpan checkout dengan metode pembayaran invalid                                                                                                                       0.05s  

   FAIL  Tests\Feature\EkspedisiTest
  ⨯ create ekspedisi sukses                                                                                                                                                                    0.07s  
  ✓ create ekspedisi dengan icon sukses                                                                                                                                                        0.05s  
  ✓ create ekspedisi gagal ketika nama kosong                                                                                                                                                  0.04s  
  ✓ create ekspedisi gagal ketika status kosong                                                                                                                                                0.06s  
  ✓ index ekspedisi menampilkan data                                                                                                                                                           0.24s  
  ✓ show ekspedisi menampilkan detail                                                                                                                                                          0.11s  
  ✓ update ekspedisi sukses                                                                                                                                                                    0.04s  
  ✓ update ekspedisi dengan icon baru sukses                                                                                                                                                   0.06s  
  ✓ update ekspedisi gagal ketika nama kosong                                                                                                                                                  0.06s  
  ✓ delete ekspedisi sukses                                                                                                                                                                    0.16s  
  ⨯ create ekspedisi gagal ketika nama duplikasi                                                                                                                                               0.07s  
  ⨯ create ekspedisi gagal ketika nama karakter khusus                                                                                                                                         0.05s  
  ✓ create ekspedisi gagal ketika status bukan 0 atau 1                                                                                                                                        0.03s  
  ✓ create ekspedisi gagal ketika icon bukan gambar                                                                                                                                            0.03s  
  ✓ create ekspedisi gagal ketika icon terlalu besar                                                                                                                                           0.04s  

   FAIL  Tests\Feature\FaqTest
  ✓ create faq sukses                                                                                                                                                                          0.05s  
  ✓ create faq gagal ketika pertanyaan kosong                                                                                                                                                  0.03s  
  ✓ create faq gagal ketika jawaban kosong                                                                                                                                                     0.03s  
  ✓ index faq menampilkan data                                                                                                                                                                 0.22s  
  ✓ show faq menampilkan detail                                                                                                                                                                0.07s  
  ✓ update faq sukses                                                                                                                                                                          0.06s  
  ✓ update faq gagal ketika pertanyaan kosong                                                                                                                                                  0.05s  
  ✓ update faq gagal ketika jawaban kosong                                                                                                                                                     0.07s  
  ✓ delete faq sukses                                                                                                                                                                          0.06s  
  ⨯ create faq gagal ketika pertanyaan duplikasi                                                                                                                                               0.04s  
  ⨯ create faq gagal ketika pertanyaan karakter khusus                                                                                                                                         0.06s  
  ✓ create faq gagal ketika pertanyaan terlalu panjang                                                                                                                                         0.04s  
  ⨯ create faq gagal ketika jawaban terlalu panjang                                                                                                                                            0.03s  
  ✓ create faq gagal ketika pertanyaan hanya spasi                                                                                                                                             0.06s  

   FAIL  Tests\Feature\KategoriTest
  ✓ create kategori sukses                                                                                                                                                                     0.07s  
  ✓ create kategori gagal ketika nama kosong                                                                                                                                                   0.06s  
  ✓ create kategori gagal ketika nama terlalu panjang                                                                                                                                          0.07s  
  ⨯ create kategori gagal ketika nama duplikasi                                                                                                                                                0.06s  
  ⨯ create kategori gagal ketika nama karakter khusus                                                                                                                                          0.06s  
  ✓ create kategori gagal ketika nama hanya spasi                                                                                                                                              0.06s  
  ⨯ create kategori gagal ketika nama angka saja                                                                                                                                               0.06s  
  ✓ index kategori menampilkan data                                                                                                                                                            0.21s  
  ✓ show kategori menampilkan detail                                                                                                                                                           0.06s  
  ✓ show kategori gagal ketika kategori tidak ada                                                                                                                                              0.05s  
  ✓ update kategori sukses                                                                                                                                                                     0.04s  
  ✓ update kategori gagal ketika nama kosong                                                                                                                                                   0.06s  
  ✓ update kategori gagal ketika kategori tidak ada                                                                                                                                            0.05s  
  ✓ delete kategori sukses                                                                                                                                                                     0.05s  
  ✓ delete kategori gagal ketika kategori tidak ada                                                                                                                                            0.04s  

   PASS  Tests\Feature\MetodePembayaranTest
  ✓ admin bisa melihat daftar metode pembayaran                                                                                                                                                0.24s  
  ✓ admin bisa menambah metode pembayaran                                                                                                                                                      0.07s  
  ✓ admin tidak bisa menambah metode pembayaran dengan data tidak valid                                                                                                                        0.04s  
  ✓ admin bisa melihat detail metode pembayaran dengan ajax                                                                                                                                    0.10s  
  ✓ admin tidak bisa melihat metode pembayaran yang tidak ada                                                                                                                                  0.05s  
  ✓ admin bisa update metode pembayaran                                                                                                                                                        0.10s  
  ✓ admin tidak bisa update metode pembayaran dengan data tidak valid                                                                                                                          0.08s  
  ✓ admin bisa menghapus metode pembayaran                                                                                                                                                     0.05s  
  ✓ admin tidak bisa menghapus metode pembayaran yang tidak ada                                                                                                                                0.07s  
  ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar duplikasi                                                                                                                    0.07s  
  ✓ admin tidak bisa menambah metode pembayaran dengan kode bayar karakter khusus                                                                                                              0.06s  
  ✓ admin tidak bisa menambah metode pembayaran dengan nama pembayaran terlalu panjang                                                                                                         0.05s  
  ✓ admin tidak bisa menambah metode pembayaran dengan atas nama terlalu panjang                                                                                                               0.05s  
  ✓ admin tidak bisa menambah metode pembayaran dengan status invalid                                                                                                                          0.05s  
  ✓ admin tidak bisa menambah metode pembayaran dengan icon bukan gambar                                                                                                                       0.05s  
  ✓ admin tidak bisa menambah metode pembayaran dengan icon terlalu besar                                                                                                                      0.05s  

   FAIL  Tests\Feature\PesananTest
  ✓ admin bisa melihat daftar pesanan                                                                                                                                                          0.28s  
  ✓ admin bisa melihat detail pesanan                                                                                                                                                          0.22s  
  ✓ admin bisa update status transaksi dengan data valid                                                                                                                                       0.08s  
  ✓ admin tidak bisa update status transaksi dengan data tidak valid                                                                                                                           0.09s  
  ✓ admin bisa export excel semua data                                                                                                                                                        10.29s  
  ✓ admin bisa export excel dengan filter tanggal                                                                                                                                              0.16s  
  ✓ admin bisa export excel hanya start date                                                                                                                                                   0.14s  
  ✓ admin bisa export excel hanya end date                                                                                                                                                     0.17s  
  ✓ admin bisa update status transaksi menunggu pembayaran                                                                                                                                     0.08s  
  ✓ admin bisa update status transaksi dikemas                                                                                                                                                 0.08s  
  ✓ admin bisa update status transaksi dikirim                                                                                                                                                 0.08s  
  ⨯ admin bisa update status transaksi selesai                                                                                                                                                 0.42s  
  ✓ admin bisa update status transaksi batal                                                                                                                                                   0.09s  
  ✓ admin tidak bisa update status transaksi tanpa login                                                                                                                                       0.08s  
  ✓ admin tidak bisa melihat pesanan tanpa login                                                                                                                                               0.03s  
  ✓ admin tidak bisa melihat detail pesanan tanpa login                                                                                                                                        0.05s  
  ✓ admin tidak bisa update status transaksi dengan status invalid                                                                                                                             0.07s  
  ✓ admin tidak bisa update status transaksi dengan status kosong                                                                                                                              0.07s  
  ⨯ admin tidak bisa export excel dengan start date invalid                                                                                                                                    0.11s  
  ⨯ admin tidak bisa export excel dengan end date invalid                                                                                                                                      0.07s  
  ⨯ admin tidak bisa export excel dengan start date lebih besar dari end date                                                                                                                  0.08s  
  ⨯ admin tidak bisa export excel dengan tanggal masa depan                                                                                                                                    0.08s  

   FAIL  Tests\Feature\ProdukTest
  ✓ create produk minimal fields sukses                                                                                                                                                        0.42s  
  ✓ create produk gagal ketika nama kosong                                                                                                                                                     0.08s  
  ✓ create produk gagal ketika harga bukan angka                                                                                                                                               0.08s  
  ✓ create produk gagal ketika harga negatif                                                                                                                                                   0.08s  
  ⨯ create produk gagal ketika harga nol                                                                                                                                                       0.38s  
  ⨯ create produk gagal ketika stok negatif                                                                                                                                                    0.38s  
  ✓ create produk gagal ketika diskon negatif                                                                                                                                                  0.07s  
  ⨯ create produk gagal ketika diskon lebih dari 100                                                                                                                                           0.31s  
  ✓ create produk gagal ketika foto utama bukan gambar                                                                                                                                         0.07s  
  ✓ create produk gagal ketika foto utama terlalu besar                                                                                                                                        0.03s  
  ✓ create produk gagal ketika ukuran id kosong                                                                                                                                                0.06s  
  ✓ create produk gagal ketika warna id kosong                                                                                                                                                 0.06s  
  ⨯ create produk gagal ketika nama produk duplikasi                                                                                                                                           0.36s  
  ⨯ create produk gagal ketika nama produk karakter khusus                                                                                                                                     0.35s  
  ⨯ create produk gagal ketika deskripsi terlalu panjang                                                                                                                                       0.37s  
  ✓ index produk menampilkan data                                                                                                                                                              0.60s  
  ✓ show produk menampilkan detail                                                                                                                                                             0.25s  
  ✓ update produk sukses                                                                                                                                                                       0.32s  
  ✓ update produk gagal ketika nama kosong                                                                                                                                                     0.07s  
  ✓ delete produk sukses                                                                                                                                                                       0.07s  
  ✓ update produk gagal ketika produk tidak ada                                                                                                                                                0.05s  
  ✓ show produk gagal ketika produk tidak ada                                                                                                                                                  0.06s  

   FAIL  Tests\Feature\UkuranTest
  ✓ create ukuran sukses                                                                                                                                                                       0.08s  
  ✓ create ukuran gagal ketika tanpa deskripsi                                                                                                                                                 0.05s  
  ✓ create ukuran gagal ketika nama kosong                                                                                                                                                     0.06s  
  ✓ create ukuran gagal ketika nama terlalu panjang                                                                                                                                            0.04s  
  ✓ index ukuran menampilkan data                                                                                                                                                              0.20s  
  ✓ show ukuran menampilkan detail                                                                                                                                                             0.09s  
  ✓ update ukuran sukses                                                                                                                                                                       0.04s  
  ✓ update ukuran gagal ketika nama kosong                                                                                                                                                     0.05s  
  ✓ update ukuran gagal ketika ukuran tidak ada                                                                                                                                                0.07s  
  ✓ delete ukuran sukses                                                                                                                                                                       0.08s  
  ✓ delete ukuran gagal ketika ukuran tidak ada                                                                                                                                                0.04s  
  ⨯ create ukuran gagal ketika nama duplikasi                                                                                                                                                  0.05s  
  ⨯ create ukuran gagal ketika nama karakter khusus                                                                                                                                            0.05s  
  ✓ create ukuran gagal ketika deskripsi kosong                                                                                                                                                0.04s  
  ⨯ create ukuran gagal ketika deskripsi terlalu panjang                                                                                                                                       0.04s  
  ⨯ create ukuran gagal ketika nama hanya angka                                                                                                                                                0.07s  
  ✓ show ukuran gagal ketika ukuran tidak ada                                                                                                                                                  0.04s  

   FAIL  Tests\Feature\VoucherTest
  ⨯ create voucher sukses                                                                                                                                                                      0.04s  
  ✓ create voucher nominal sukses                                                                                                                                                              0.06s  
  ✓ create voucher gagal ketika kode sudah ada                                                                                                                                                 0.10s  
  ✓ create voucher gagal ketika kode kosong                                                                                                                                                    0.03s  
  ✓ create voucher gagal ketika tipe diskon kosong                                                                                                                                             0.03s  
  ✓ create voucher gagal ketika nilai diskon kosong                                                                                                                                            0.03s  
  ✓ create voucher gagal ketika status kosong                                                                                                                                                  0.03s  
  ✓ index voucher menampilkan data                                                                                                                                                             0.24s  
  ✓ show voucher menampilkan detail                                                                                                                                                            0.14s  
  ✓ update voucher sukses                                                                                                                                                                      0.07s  
  ✓ update voucher gagal ketika kode sudah ada                                                                                                                                                 0.07s  
  ✓ update voucher gagal ketika kode kosong                                                                                                                                                    0.06s  
  ✓ delete voucher sukses                                                                                                                                                                      0.05s  
  ⨯ create voucher gagal ketika nilai diskon nol                                                                                                                                               0.06s  
  ⨯ create voucher gagal ketika nilai diskon nominal nol                                                                                                                                       0.03s  
  ✓ create voucher gagal ketika tanggal berakhir sebelum mulai                                                                                                                                 0.03s  
  ✓ create voucher gagal ketika min transaksi negatif                                                                                                                                          0.03s  
  ✓ create voucher gagal ketika usage limit negatif                                                                                                                                            0.05s  

   PASS  Tests\Feature\WarnaTest
  ✓ create warna sukses                                                                                                                                                                        0.05s  
  ✓ create warna gagal ketika kode hex kosong                                                                                                                                                  0.03s  
  ✓ create warna gagal ketika nama warna kosong                                                                                                                                                0.04s  
  ✓ create warna gagal ketika kode hex terlalu panjang                                                                                                                                         0.05s  
  ✓ index warna menampilkan data                                                                                                                                                               0.23s  
  ✓ show warna menampilkan detail dengan ajax                                                                                                                                                  0.12s  
  ✓ show warna redirect ke index ketika non ajax                                                                                                                                               0.07s  
  ✓ update warna sukses                                                                                                                                                                        0.07s  
  ✓ update warna gagal ketika kode hex kosong                                                                                                                                                  0.07s  
  ✓ delete warna sukses                                                                                                                                                                        0.06s  
  ✓ delete warna gagal ketika warna tidak ada                                                                                                                                                  0.05s  
  ✓ create warna gagal ketika kode hex duplikasi                                                                                                                                               0.05s  
  ✓ create warna gagal ketika kode hex format salah                                                                                                                                            0.06s  
  ✓ create warna gagal ketika kode hex tanpa hash                                                                                                                                              0.05s  
  ✓ create warna gagal ketika kode hex karakter invalid                                                                                                                                        0.06s  
  ✓ create warna gagal ketika nama warna duplikasi                                                                                                                                             0.07s  
  ✓ create warna gagal ketika nama warna karakter khusus                                                                                                                                       0.06s

Produk:

1.	create_produk_gagal_ketika_harga_nol()
Test ingin memastikan:
harga = 0
validasi harus gagal, seharusnya validasinya 'harga' => 'required|numeric|min:1'
harus redirect 302 + session berisi error pada harga

Tapi kenyataannya:
Kamu POST payload harga=0
Controller tidak menganggap itu salah
Tidak ada error validasi
Tidak ada session()->get('errors')
Maka test berkata "Session is missing expected key [errors]"

2. create_produk_gagal_ketika_stok_negatif()
Test ingin memastikan:
stok_produk = -5
Validasi harus gagal, seharusnya validasinya 'stok_produk' => 'required|integer|min:0'
Harus redirect 302 + session berisi error pada stok_produk

Tapi kenyataannya:
Kamu POST payload stok_produk = -5
Controller tidak menganggap itu salah
Tidak ada error validasi
Tidak ada session()->get('errors')
Maka test berkata: "Session is missing expected key [errors]"

3. create_produk_gagal_ketika_diskon_lebih_dari_100()
Test ingin memastikan:
diskon = 150 (lebih dari 100)
Validasi harus gagal, seharusnya validasinya 'diskon' => 'required|integer|min:0|max:100',
Harus redirect 302
Session harus memiliki error pada diskon

Tapi kenyataannya:
Kamu POST payload diskon = 150
Controller tidak menganggap itu salah
Tidak ada error validasi
Tidak ada session()->get('errors')
Maka test berkata: "Session is missing expected key [errors]"

4. create_produk_gagal_ketika_nama_produk_duplikasi()
Test ingin memastikan:
Sudah ada 1 produk di database
Kamu kirim POST dengan nama_produk yang sama
Validasi harus gagal, seharusnya validasinya 'nama_produk' => 'required|string|unique:t_produk,nama_produk,' . $id . ',produk_id',
Harus redirect 302
Session harus memiliki error nama_produk

Tapi kenyataannya:
Kamu POST nama_produk yang duplikat
Controller tidak mengenal itu sebagai kesalahan
Tidak ada validasi unique
Tidak ada error di session → session()->get('errors') kosong
Test gagal dengan: "Session is missing expected key [errors]"

5. create_produk_gagal_ketika_nama_produk_karakter_khusus()
Test ingin memastikan:
nama_produk berisi karakter khusus → 'Hijab@#$%^&*()'
Validasi harus gagal, seharusnya validasinya 'nama_produk' => 'required|string|max:255|regex:/^[a-zA-Z0-9\s]+$/'
Harus redirect (302)
Session harus memiliki error untuk nama_produk

Tetapi kenyataannya:
Controller tidak melakukan validasi regex atau sanitasi pada nama_produk
Laravel menganggap string itu valid
Tidak ada error validasi
Tidak ada session errors
Sehingga error: "Session is missing expected key [errors]"

6. create_produk_gagal_ketika_deskripsi_terlalu_panjang()
Test ingin memastikan bahwa:
deskripsi diberikan teks sangat panjang (lebih dari batas yang seharusnya)
Validasi harus gagal, seharusnya validasinya 'deskripsi' => 'required|string|max:1000',
Response harus redirect (302)
Session harus memiliki errors['deskripsi']

Tetapi kenyataannya:
Controller tidak memberikan aturan max: untuk field deskripsi
Laravel menganggap deskripsi panjang → valid
Tidak ada error validasi
Tidak ada session errors
Karena itu muncul error:
Session is missing expected key [errors]
```