# Persona dan Permasalahan
Persona yang saya dapatkan adalah pekerja lepas (freelancer), khususnya di bidang kreatif / PDD (fotografi, videografi, editing video/foto, desain grafis, dan motion maker) yang penghasilannya datang per proyek dan sering mengalami klien terlambat membayar.

Permasalahan yang sering dialami freelancer adalah sulit membedakan uang yang benar-benar sudah diterima dengan uang yang masih berupa tagihan klien. Jika tagihan yang belum dibayar langsung dihitung sebagai pemasukan, saldo terlihat besar padahal uangnya belum ada di tangan. Sebaliknya, jika tagihan tidak dicatat sama sekali, freelancer mudah lupa berapa total piutang yang masih harus ditagih.

Untuk mengatasi permasalahan tersebut, saya membuat website **KasLepas** (`index.html`, `style.css`, `script.js`), yaitu aplikasi pencatatan keuangan berbasis web yang memungkinkan pengguna mencatat pemasukan dan pengeluaran, memantau saldo, menyaring serta mencari riwayat transaksi, dan melakukan backup/restore data dalam format JSON.

Fitur khas dari web ini adalah status pembayaran `"lunas"` atau `"belum dibayar"` yang muncul khusus saat pengguna memilih jenis transaksi **Pemasukan**. Tagihan berstatus `"belum dibayar"` tidak dihitung sebagai pemasukan maupun saldo, melainkan masuk ke kartu **Piutang klien**. Setelah tombol **Tandai lunas** diklik, status tagihan berubah menjadi `"lunas"`, sehingga nilainya otomatis berpindah ke pemasukan dan menambah saldo.

# Rancangan Struktur Data
Semua transaksi disimpan dalam satu array bernama `transaksi` sebagai satu-satunya sumber kebenaran (*single source of truth*). Tagihan klien juga berada di array yang sama dan dibedakan oleh properti `status` (hanya ada pada transaksi `pemasukan`).

```js
const data = {
  id: Date.now(),
  tanggal: inputTanggal.value,
  jenis: inputJenis.value,
  kategori: inputKategori.value,
  nominal: Number(inputNominal.value), // disimpan sebagai ANGKA
  catatan: inputCatatan.value.trim()
};
if (data.jenis === "pemasukan") {
  data.status = inputStatus.value; // "lunas" atau "belum dibayar"
}
```

Kategori dipisahkan berdasarkan jenis transaksi di dalam objek konstanta `KATEGORI` (`script.js`):
- `pemasukan`: 15 kategori jasa kreatif PDD (seperti `Jasa Fotografi`, `Jasa Videografi`, `Jasa Editing Video Kategori 1–3`, `Jasa Editing Warna Foto`, `Jasa Editing Foto Profesional Kategori 1–3`, `Jasa Desain Grafis Kategori 1–3`, dan `Jasa Motion Maker 1–3`).
- `pengeluaran`: 6 kategori biaya operasional (`Peralatan & Perawatan`, `Software & Langganan`, `Transportasi`, `Internet & Pulsa`, `Makan`, `Lainnya`).

Data disimpan secara persisten di `localStorage` dalam format JSON dengan kunci `KUNCI_STORAGE = "transaksi-kaslepas"` melalui fungsi `simpanData()` dan `muatData()`.

Aturan perhitungan ringkasan pada `hitungRingkasan()`:
- Pemasukan = total transaksi `jenis === "pemasukan"` dengan `status !== "belum dibayar"` (hanya yang sudah lunas)
- Pengeluaran = total transaksi `jenis === "pengeluaran"`
- Piutang klien = total transaksi dengan `status === "belum dibayar"`
- Saldo = Pemasukan - Pengeluaran

# Keputusan Desain
1. **Satu array `transaksi` tanpa duplikasi saat tagihan dilunasi**
   Saat tombol **Tandai lunas** diklik, fungsi `tandaiLunas(id)` hanya mengubah `t.status = LUNAS` pada objek yang sudah ada, lalu memanggil `simpanData()` dan `render()`. Saya memilih cara ini daripada membuat transaksi pemasukan baru karena menyalin data berisiko membuat satu proyek tercatat dua kali dan mengacaukan total ringkasan.

2. **Dropdown kategori dan kolom status yang menyesuaikan jenis transaksi**
   Kolom status pembayaran (`#baris-status`) hanya relevan untuk `pemasukan`, sehingga disembunyikan memakai atribut `hidden` dan aturan CSS `[hidden] { display: none !important; }`. Fungsi `ubahJenis()` juga mengisi ulang dropdown `#kategori` dari `KATEGORI[inputJenis.value]` agar kategori jasa tidak bercampur dengan kategori pengeluaran.

3. **Filter hanya mengubah daftar transaksi, bukan ringkasan**
   Listener pada `#filter-kata`, `#filter-jenis`, dan `#filter-kategori` hanya memanggil `renderDaftar()`, sedangkan `renderRingkasan()` selalu menghitung seluruh isi array `transaksi`. Tujuannya agar pengguna tetap melihat kondisi keuangan keseluruhan saat sedang mencari atau menyaring riwayat tertentu.

4. **Keamanan input (`escapeHtml`) dan event delegation (`klikDaftar`)**
   Karena `renderDaftar()` membangun elemen `<li>` lewat `innerHTML`, teks dari pengguna (`t.kategori` dan `t.catatan`) dibersihkan terlebih dahulu dengan fungsi `escapeHtml()` agar tidak dibaca browser sebagai tag HTML. Untuk aksi tombol **Tandai lunas** dan **Hapus**, saya memakai atribut `data-aksi` dan `data-id` dengan satu listener pada `<ul id="daftar">`.

5. **Tampilan mobile-first responsif (`style.css`)**
   Pada layar kecil, kartu `.ringkasan` disusun 2 kolom dan area `.filter` disusun 1 kolom. Pada layar lebar (`@media (min-width: 700px)`), `.ringkasan` berubah menjadi 4 kolom dan `.filter` menjadi 3 kolom (`2fr 1fr 1fr`). Setiap item transaksi juga diberi garis tepi kiri berwarna (hijau untuk pemasukan lunas, merah untuk pengeluaran, kuning untuk piutang belum dibayar) plus lencana `"Belum dibayar"`.

6. **Backup dan restore data lewat JSON**
   Fitur ekspor (`ekspor()`) mengunduh isi `transaksi` sebagai file `backup-kaslepas.json` menggunakan `Blob` dan `URL.createObjectURL()`. Fitur impor (`impor()`) membaca file dengan `FileReader`, memvalidasi struktur setiap item lewat `dataValid(t)`, dan meminta konfirmasi dengan `confirm()` sebelum menimpa data yang ada.

# Bug dan Kendala yang Ditemui
## Kendala 1: Validasi Form Tidak Bisa Mengandalkan Validasi Bawaan Browser
Karena `<form id="form-transaksi" novalidate>` menonaktifkan validasi bawaan HTML, form tetap bisa dikirim saat tanggal kosong, kategori belum dipilih, atau nominal bernilai `0` / negatif.

Solusinya adalah menambahkan fungsi `validasi(data)` dan `tampilkanError(daftarError)` di `script.js`. Pesan kesalahan ditampilkan sebagai daftar di elemen `<ul id="pesan-error" class="error"></ul>` pada halaman (bukan `alert()`), dan penyimpanan dihentikan dengan `return` bila `error.length > 0`.

```js
function validasi(data) {
  const error = [];
  if (!data.tanggal) error.push("Tanggal wajib diisi.");
  if (!data.kategori) error.push("Kategori wajib dipilih.");
  if (!(data.nominal > 0)) error.push("Nominal wajib diisi dan harus lebih dari 0.");
  return error;
}
```

## Kendala 2: Dropdown Kategori Awal Mencampur Pemasukan dan Pengeluaran
Pada versi sebelumnya (sebelum commit `c04b608`), konstanta `KATEGORI` hanya berupa satu array datar (`["Proyek", "Makan", "Transportasi", "Internet & Software", "Peralatan", "Lainnya"]`). Akibatnya, semua pilihan kategori tampil sekaligus baik saat mencatat pemasukan maupun pengeluaran.

Solusinya adalah memecah `KATEGORI` menjadi objek `{ pemasukan: [...], pengeluaran: [...] }`, menambahkan `isiKategoriForm()` yang dipanggil oleh `ubahJenis()` setiap kali `#jenis` berubah (serta saat form direset), dan membuat `isiFilterKategori()` agar dropdown filter tetap memuat seluruh kategori.

## Kendala 3: Potensi Error Saat Membaca `localStorage` atau File Impor JSON
Jika isi `localStorage` rusak atau pengguna mengunggah file JSON yang bukan hasil backup KasLepas, `JSON.parse()` akan melempar error dan menghentikan aplikasi.

Solusinya adalah membungkus `muatData()` dengan `try/catch` (jatuh kembali ke array kosong `[]`) serta membungkus `impor()` dengan `try/catch` ditambah validasi `Array.isArray(data) && data.every(dataValid)`. Jika file tidak valid, pesan muncul di `<p id="pesan-impor" class="info-kecil"></p>`. Catatan perbaikan lanjutan: `muatData()` saat ini belum menambahkan pengecekan `Array.isArray(transaksi)` dan `dataValid(t)` belum memeriksa validitas nilai `status` pada pemasukan.

## Kendala 4: Error Sintaks `tampil. === 0` di `renderDaftar()` (`script.js` baris 166–167)
Saat pemeriksaan file `script.js` di working tree saat ini, ditemukan potongan kode yang terpotong pada fungsi `renderDaftar()`:

```js
if (tampil.
   === 0) {
  daftar.innerHTML = '<li class="kosong">Belum ada transaksi.</li>';
  return;
}
```

Karena properti `.length` hilang, browser akan mengeluarkan `SyntaxError` sehingga seluruh `script.js` gagal dijalankan. Perbaikannya adalah mengembalikan baris tersebut menjadi `if (tampil.length === 0) {`.

*(Catatan kecil lain pada kode saat ini: contoh objek di komentar `script.js` baris 40 masih menulis `kategori: "Proyek"`, belum mengikuti daftar kategori jasa kreatif PDD terbaru.)*
