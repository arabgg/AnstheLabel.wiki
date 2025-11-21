<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Rekap Hasil Testing Aplikasi</h1>
<p>Dokumen ini berisi rangkuman hasil pengujian fitur aplikasi yang telah dilakukan menggunakan automated testing (Feature Test). Tujuan utama dokumen ini adalah memberikan gambaran yang jelas kepada tim developer mengenai modul mana yang <strong>bermasalah (Fail)</strong> dan bagian mana yang sudah <strong>berjalan baik (Pass)</strong>.</p>
<hr>
<h2>📊 Ringkasan Status Modul</h2>

Modul / Menu | Status
-- | --
Auth | ⚠️ Fail
Produk | ⚠️ Fail
Kategori | ⚠️ Fail
Ukuran | ⚠️ Fail
Warna | ⚠️ Fail
Bahan | ⚠️ Fail
Metode Pembayaran | ⚠️ Fail
Pesanan | ⚠️ Fail
Banner | ✅ Pass
Voucher | ⚠️ Fail
Ekspedisi | ⚠️ Fail
FAQ | ⚠️ Fail
Admin | ✅ Pass
Stok | ✅ Pass
Customer (Landing & Checkout) | ⚠️ Fail


<p>✅ = Semua test lulus<br>
⚠️ = Terdapat test yang gagal</p>
<hr>
<h2>🔍 Detail Hasil Testing per Modul</h2>
<blockquote>
<p>Klik pada setiap modul untuk melihat detail test yang gagal.</p>
</blockquote>
<hr>
<h3>🔐 Auth</h3>
<ul>
<li>
<p>super admin bisa login dan redirect ke admin dashboard</p>
</li>
<li>
<p>admin bisa login dan redirect ke produk</p>
</li>
<li>
<p>login gagal dengan username salah</p>
</li>
<li>
<p>login gagal dengan password salah</p>
</li>
<li>
<p>login gagal tanpa recaptcha</p>
</li>
<li>
<p>user bisa logout</p>
</li>
</ul>
<hr>
<h3>📦 Produk</h3>
<ul>
<li>
<p>create produk gagal ketika harga nol</p>
</li>
<li>
<p>create produk gagal ketika stok negatif</p>
</li>
<li>
<p>create produk gagal ketika diskon lebih dari 100</p>
</li>
<li>
<p>create produk gagal ketika nama produk duplikasi</p>
</li>
<li>
<p>create produk gagal ketika nama produk karakter khusus</p>
</li>
<li>
<p>create produk gagal ketika deskripsi terlalu panjang</p>
</li>
</ul>
<hr>
<h3>🗂️ Kategori</h3>
<ul>
<li>
<p>create kategori gagal ketika nama duplikasi</p>
</li>
<li>
<p>create kategori gagal ketika nama karakter khusus</p>
</li>
<li>
<p>create kategori gagal ketika nama angka saja</p>
</li>
</ul>
<hr>
<h3>📏 Ukuran</h3>
<ul>
<li>
<p>create ukuran gagal ketika nama duplikasi</p>
</li>
<li>
<p>create ukuran gagal ketika nama karakter khusus</p>
</li>
<li>
<p>create ukuran gagal ketika deskripsi terlalu panjang</p>
</li>
<li>
<p>create ukuran gagal ketika nama hanya angka</p>
</li>
</ul>
<hr>
<h3>🎨 Warna</h3>
<ul>
<li>
<p>kode hex duplikasi</p>
</li>
<li>
<p>kode hex format salah</p>
</li>
<li>
<p>kode hex tanpa hash</p>
</li>
<li>
<p>kode hex karakter invalid</p>
</li>
<li>
<p>nama warna duplikasi</p>
</li>
<li>
<p>nama warna karakter khusus</p>
</li>
</ul>
<hr>
<h3>🧵 Bahan</h3>
<ul>
<li>
<p>nama duplikasi</p>
</li>
<li>
<p>nama karakter khusus</p>
</li>
<li>
<p>deskripsi terlalu panjang</p>
</li>
<li>
<p>nama hanya angka</p>
</li>
</ul>
<hr>
<h3>💳 Metode Pembayaran</h3>
<ul>
<li>
<p>kode bayar duplikasi</p>
</li>
<li>
<p>kode bayar karakter khusus</p>
</li>
</ul>
<hr>
<h3>📑 Pesanan</h3>
<ul>
<li>
<p>update status transaksi selesai</p>
</li>
<li>
<p>export excel dengan start date invalid</p>
</li>
<li>
<p>export excel dengan end date invalid</p>
</li>
<li>
<p>export excel dengan start date lebih besar dari end date</p>
</li>
<li>
<p>export excel dengan tanggal masa depan</p>
</li>
</ul>
<hr>
<h3>🎟️ Voucher</h3>
<ul>
<li>
<p>nilai diskon nol</p>
</li>
</ul>
<hr>
<h3>🚚 Ekspedisi</h3>
<ul>
<li>
<p>create ekspedisi sukses</p>
</li>
<li>
<p>nama duplikasi</p>
</li>
<li>
<p>nama karakter khusus</p>
</li>
</ul>
<hr>
<h3>❓ FAQ</h3>
<ul>
<li>
<p>pertanyaan duplikasi</p>
</li>
<li>
<p>pertanyaan karakter khusus</p>
</li>
<li>
<p>jawaban terlalu panjang</p>
</li>
</ul>
<hr>
<h3>🛒 Customer (Frontend &amp; Checkout)</h3>
<ul>
<li>
<p>melihat homepage</p>
</li>
<li>
<p>melihat collection</p>
</li>
<li>
<p>melihat about</p>
</li>
<li>
<p>melihat detail produk</p>
</li>
<li>
<p>melihat invoice</p>
</li>
<li>
<p>melihat detail transaksi</p>
</li>
<li>
<p>melihat cart</p>
</li>
<li>
<p>melihat form checkout dengan cart valid</p>
</li>
<li>
<p>simpan checkout cart kosong</p>
</li>
<li>
<p>simpan checkout cart valid</p>
</li>
<li>
<p>input telepon invalid</p>
</li>
<li>
<p>menggunakan voucher pada checkout</p>
</li>
<li>
<p>tidak bisa menggunakan voucher invalid</p>
</li>
<li>
<p>checkout dengan produk habis stok</p>
</li>
</ul>
<hr>
<h2>✅ Modul yang Sudah Stabil</h2>
<ul>
<li>
<p>Banner → Semua test PASS, tidak ditemukan error ✅</p>
</li>
<li>
<p>Admin → Semua test PASS, kontrol akses dan dashboard berjalan baik ✅</p>
</li>
<li>
<p>Stok → Semua test PASS, filter &amp; hak akses valid ✅</p>
</li>
</ul>
<hr>
<h2>🎯 Rekomendasi Prioritas Perbaikan</h2>
<ol>
<li>
<p>🔴 <strong>Customer &amp; Checkout</strong> – Berdampak langsung ke user experience</p>
</li>
<li>
<p>🔴 <strong>Auth &amp; Produk</strong> – Berpengaruh pada akses dan data utama</p>
</li>
<li>
<p>🟠 <strong>Pesanan &amp; Pembayaran</strong> – Risiko pada proses transaksi</p>
</li>
<li>
<p>🟡 <strong>Master Data (Kategori, Ukuran, Warna, Bahan)</strong> – Validasi input belum ketat</p>
</li>
</ol>
<hr>
<blockquote>
<p>📌 Dokumen ini siap digunakan di GitHub Wiki. Jika ingin ditambahkan kolom <em>severity</em>, <em>root cause</em>, atau <em>link ke issue</em>, silakan beri tahu.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>