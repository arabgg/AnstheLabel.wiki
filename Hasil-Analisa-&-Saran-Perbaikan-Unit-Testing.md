<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Rekap Analisa QA &amp; Perbaikan Validasi</h1>
<p>Dokumen ini merupakan hasil rekap dan analisa kegagalan pada proses automated testing. Ditujukan untuk tim developer agar dapat dengan mudah memahami penyebab utama, dampak, dan solusi yang direkomendasikan.</p>
<hr>
<h2>📌 Ringkasan Umum Masalah</h2>
<p>Sebagian besar kegagalan test disebabkan oleh:</p>
<ul>
<li>
<p>Validasi yang tidak lengkap / terlalu longgar</p>
</li>
<li>
<p>Tidak adanya rule <code inline="">unique</code></p>
</li>
<li>
<p>Tidak ada filter format input (regex)</p>
</li>
<li>
<p>Session tidak mengandung <code inline="">errors</code></p>
</li>
<li>
<p>Response tidak sesuai ekspektasi test (JSON / status HTTP)</p>
</li>
</ul>
<hr>
<h1>🔐 AuthTest</h1>
<h2>❗ Masalah Utama</h2>
<h3>1. Route Login Tidak Ditemukan</h3>
<p>Error:</p>
<pre><code>Route [post.login] not defined
</code></pre>
<p>Test memanggil:</p>
<pre><code class="language-php">route('post.login')
</code></pre>
<p>Namun route tersebut tidak ada di <code inline="">web.php</code>.</p>
<h3>2. Logout Tidak Menghapus Session</h3>
<p>User masih dianggap login setelah logout.</p>
<h2>✅ Solusi</h2>
<p>Tambahkan route login:</p>
<pre><code class="language-php">Route::post('/login', [AuthController::class, 'login'])-&gt;name('post.login');
Route::get('/login', [AuthController::class, 'showLoginForm'])-&gt;name('login');
</code></pre>
<p>Perbaiki logout:</p>
<pre><code class="language-php">public function logout(Request $request)
{
    Auth::logout();
    $request-&gt;session()-&gt;invalidate();
    $request-&gt;session()-&gt;regenerateToken();
    return redirect('/home');
}
</code></pre>
<hr>
<h1>🛍️ ProdukTest</h1>
<h3>❗ Masalah</h3>
<p>Session tidak memiliki <code inline="">errors</code> karena validasi tidak menangkap data invalid.</p>
<p>Contoh kasus yang lolos padahal seharusnya gagal:</p>
<ul>
<li>
<p>Harga = 0</p>
</li>
<li>
<p>Stok negatif</p>
</li>
<li>
<p>Diskon &gt; 100</p>
</li>
<li>
<p>Nama duplikat</p>
</li>
<li>
<p>Karakter khusus</p>
</li>
</ul>
<h3>✅ Solusi Validasi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_produk' =&gt; 'required|unique:t_produk,nama_produk|regex:/^[a-zA-Z0-9\s]+$/',
  'harga' =&gt; 'required|numeric|min:1',
  'stok_produk' =&gt; 'required|integer|min:0',
  'diskon' =&gt; 'nullable|numeric|min:0|max:100',
  'deskripsi' =&gt; 'required|max:255',
]);
</code></pre>
<hr>
<h1>📂 KategoriTest</h1>
<h3>❗ Masalah</h3>
<p>Nama kategori duplikat dan format invalid masih lolos.</p>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_kategori' =&gt; [
    'required',
    'unique:m_kategori,nama_kategori',
    'regex:/^[A-Za-z\s]+$/'
  ],
]);
</code></pre>
<hr>
<h1>📏 UkuranTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_ukuran' =&gt; [
    'required',
    'unique:m_ukuran,nama_ukuran',
    'regex:/^[A-Za-z\s]+$/'
  ],
  'deskripsi' =&gt; 'nullable|max:255',
]);
</code></pre>
<hr>
<h1>🎨 WarnaTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_warna' =&gt; [
    'required',
    'unique:m_warna,nama_warna',
    'regex:/^[A-Za-z\s]+$/'
  ],
  'kode_hex' =&gt; [
    'required',
    'unique:m_warna,kode_hex',
    'regex:/^#([A-Fa-f0-9]{6})$/'
  ],
]);
</code></pre>
<hr>
<h1>🧱 BahanTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_bahan' =&gt; [
    'required',
    'max:100',
    'unique:m_bahan,nama_bahan',
    'regex:/^[A-Za-z\s]+$/'
  ],
  'deskripsi' =&gt; 'nullable|max:255',
]);
</code></pre>
<hr>
<h1>💳 MetodePembayaranTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_pembayaran' =&gt; 'required|max:100',
  'kode_bayar' =&gt; [
    'required',
    'unique:t_metode_pembayaran,kode_bayar',
    'regex:/^[A-Z0-9\-]+$/'
  ],
]);
</code></pre>
<hr>
<h1>📦 PesananTest</h1>
<h2>Update Status Transaksi</h2>
<p>Error 500 karena transaksi null / tidak return JSON.</p>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'status_transaksi' =&gt; 'required|in:menunggu,dikirim,selesai,dibatalkan'
]);
</code></pre>
<p>(Tambahkan handling transaksi null + return JSON status 200)</p>
<hr>
<h1>🎟️ VoucherTest</h1>
<h3>❗ nilai_diskon = 0 masih lolos</h3>
<h3>✅ Solusi</h3>
<pre><code class="language-php">'nilai_diskon' =&gt; 'required|numeric|gt:0'
</code></pre>
<hr>
<h1>🚚 EkspedisiTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'nama_ekspedisi' =&gt; [
    'required',
    'unique:m_ekspedisi,nama_ekspedisi',
    'regex:/^[A-Za-z\s]+$/'
  ],
]);
</code></pre>
<hr>
<h1>❓ FaqTest</h1>
<h3>✅ Solusi</h3>
<pre><code class="language-php">$request-&gt;validate([
  'pertanyaan' =&gt; [
    'required',
    'unique:m_faq,pertanyaan',
    'regex:/^[A-Za-z0-9\s\?\.\,]+$/'
  ],
  'jawaban' =&gt; 'required|max:500'
]);
</code></pre>
<hr>
<h2>✅ Summary Status</h2>

Modul | Penyebab Utama | Status Solusi
-- | -- | --
Auth | Route & session | ✅ Fixable
Produk | Validasi tidak lengkap | ✅ Fixable
Kategori | Unique & regex | ✅ Fixable
Ukuran | Regex & max | ✅ Fixable
Warna | Unique & HEX format | ✅ Fixable
Bahan | Validasi longgar | ✅ Fixable
Metode Pembayaran | Duplikasi & format | ✅ Fixable
Pesanan | Response & validasi | ✅ Fixable
Voucher | Diskon 0 diterima | ✅ Fixable
Ekspedisi | No unique + regex | ✅ Fixable
FAQ | Validasi lemah | ✅ Fixable


<hr>
<p>📎 <strong>Catatan:</strong><br>
Dokumen ini siap langsung digunakan untuk GitHub Wiki (.md). Anda dapat menyalin seluruh isi ke halaman wiki repository untuk dokumentasi QA internal.</p></body></html><!--EndFragment-->
</body>
</html>