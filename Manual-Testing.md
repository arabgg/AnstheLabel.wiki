# Hasil Manual Testing – AnsTheLabel

## 1. Customer (Cust)

| No | Fitur / Modul       | Temuan                                                                                   | Status / Catatan                                               |
|----|-------------------|------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| 1  | Searchbox di menu "Collection" | Pencarian tidak konsisten. Contoh: Produk bernama *"Scarf Hijab Polos"*, saat dicari dengan kata kunci *"Scarf Hijab"* muncul, tapi dengan kata kunci *"Scarf Polos"* tidak muncul. | Perlu perbaikan algoritma search agar mendukung pencarian kata parsial. |
| 2  | Menu "Collection"  | Belum ada fitur **sort** berdasarkan kategori misalnya *Terbaru, Terlaris, Terpopuler, Termurah, Termahal, dan lain sebagainya*. | Fitur sort perlu ditambahkan. |
| 3  | Flow Checkout Produk | Checkout masih error. Produk bisa masuk ke "Daftar Pesanan" di admin, tapi proses checkout tidak selesai dengan benar. | Perlu perbaikan alur checkout. |
| 4  | Voucher           | Pemilihan voucher saat checkout belum bisa digunakan.                                    | Fitur voucher perlu diperbaiki. |
| 5  | Email notifikasi  | Email konfirmasi checkout belum dikirim ke customer.                                      | Sistem email perlu diperiksa dan diaktifkan. |

---

## 2. Admin

| No | Fitur / Modul      | Temuan                                                                                  | Status / Catatan                                               |
|----|------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------|
| 1  | Jenis ekspedisi   | Tidak ada keterangan ukuran maksimal file untuk gambar/icon saat menambahkan ekspedisi. | Perlu ditambahkan info ukuran file maksimum.                  |
| 2  | Jenis ekspedisi   | Fitur hapus jenis ekspedisi belum bisa digunakan.                                       | Perlu perbaikan fitur hapus.                                   |
| 3  | Voucher           | Menambahkan voucher sudah berhasil, tapi voucher belum muncul di halaman customer.     | Sinkronisasi data voucher antara admin dan customer perlu diperbaiki. |
