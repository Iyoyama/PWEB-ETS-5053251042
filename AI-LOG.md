Prompt : Bagaimana cara membuat tampilan ringkasan dan filter responsif (rapi di HP maupun layar lebar), serta memastikan baris status pembayaran benar-benar tersembunyi saat memilih pengeluaran?
Jawaban :
- Gunakan CSS Grid untuk `.ringkasan` dengan 2 kolom di layar HP (`1fr 1fr`) dan ubah menjadi 4 kolom (`repeat(4, 1fr)`) di layar lebar menggunakan media query `@media (min-width: 700px)`.
- Pada bagian `.filter`, gunakan 1 kolom di HP agar input pencarian dan dropdown mudah ditekan, lalu ubah menjadi 3 kolom (`2fr 1fr 1fr`) di layar lebar agar kolom pencarian lebih lega.
- Tambahkan aturan global `[hidden] { display: none !important; }` supaya atribut `hidden` pada `#baris-status` tidak tertimpa oleh aturan `label { display: block; }`.
- Tambahkan aksen garis kiri (`.item.pemasukan`, `.item.pengeluaran`, `.item.belum`) dan `.lencana` berwarna kuning lembut agar tagihan belum dibayar langsung terlihat berbeda.
Yang diperbaiki :
dari =>
.blok[hidden]{display:none}
@media(min-width:600px){.ringkasan{grid-template-columns:repeat(4,1fr)}}
menjadi =>
[hidden] {
  display: none !important;
}

.filter {
  display: grid;
  grid-template-columns: 1fr;
  gap: 8px;
  margin-bottom: 12px;
}

@media (min-width: 700px) {
  .ringkasan {
    grid-template-columns: repeat(4, 1fr);
  }

  .filter {
    grid-template-columns: 2fr 1fr 1fr;
  }
}

--------

Prompt : Bagaimana cara memisahkan dropdown kategori antara pemasukan (jasa freelancer PDD) dan pengeluaran agar otomatis berubah saat jenis transaksi diganti?
Jawaban :
- Ubah konstanta `KATEGORI` dari satu array datar menjadi objek dengan dua properti: `pemasukan` (15 jasa kreatif PDD) dan `pengeluaran` (6 kategori biaya).
- Buat fungsi `isiKategoriForm()` untuk mengosongkan lalu mengisi ulang `<select id="kategori">` sesuai nilai `inputJenis.value`.
- Gabungkan pemanggilan `aturBarisStatus()` dan `isiKategoriForm()` ke dalam fungsi `ubahJenis()`, lalu pasang pada listener `change` milik `inputJenis`, di dalam `resetForm()`, dan saat inisialisasi halaman.
- Untuk dropdown `#filter-kategori`, buat `isiFilterKategori()` yang menggabungkan `KATEGORI.pemasukan.concat(KATEGORI.pengeluaran)` agar semua kategori tetap bisa difilter.
Yang diperbaiki :
dari =>
const KATEGORI = ["Proyek", "Makan", "Transportasi", "Internet & Software", "Peralatan", "Lainnya"];

function isiPilihanKategori() {
  KATEGORI.forEach(function (nama) {
    inputKategori.add(new Option(nama, nama));
  });
}

inputJenis.addEventListener("change", aturBarisStatus);
menjadi =>
const KATEGORI = {
  pemasukan: [
    "Jasa Fotografi",
    "Jasa Videografi",
    "Jasa Editing Video Kategori 1",
    "Jasa Editing Video Kategori 2",
    "Jasa Editing Video Kategori 3",
    "Jasa Editing Warna Foto",
    "Jasa Editing Foto Profesional Kategori 1",
    "Jasa Editing Foto Profesional Kategori 2",
    "Jasa Editing Foto Profesional Kategori 3",
    "Jasa Desain Grafis Kategori 1",
    "Jasa Desain Grafis Kategori 2",
    "Jasa Desain Grafis Kategori 3",
    "Jasa Motion Maker 1",
    "Jasa Motion Maker 2",
    "Jasa Motion Maker 3"
  ],
  pengeluaran: [
    "Peralatan & Perawatan",
    "Software & Langganan",
    "Transportasi",
    "Internet & Pulsa",
    "Makan",
    "Lainnya"
  ]
};

function isiKategoriForm() {
  inputKategori.innerHTML = '<option value="">-- Pilih kategori --</option>';
  KATEGORI[inputJenis.value].forEach(function (nama) {
    inputKategori.add(new Option(nama, nama));
  });
}

function ubahJenis() {
  aturBarisStatus();
  isiKategoriForm();
}

function isiFilterKategori() {
  const semuaKategori = KATEGORI.pemasukan.concat(KATEGORI.pengeluaran);
  semuaKategori.forEach(function (nama) {
    filterKategori.add(new Option(nama, nama));
  });
}

inputJenis.addEventListener("change", ubahJenis);

--------

Prompt : Bagaimana agar data transaksi KasLepas tetap tersimpan meskipun halaman di-refresh atau browser ditutup?
Jawaban :
- Gunakan `localStorage` dengan satu kunci tetap `KUNCI_STORAGE = "transaksi-kaslepas"`.
- Saat menyimpan di `simpanData()`, ubah array `transaksi` menjadi string JSON memakai `JSON.stringify(transaksi)`.
- Saat memuat di `muatData()`, ambil teks dari `localStorage`, lalu ubah kembali menjadi array dengan `JSON.parse(teks)`.
- Bungkus proses `muatData()` dengan `try/catch` agar jika data di `localStorage` rusak, aplikasi tidak error dan mulai dari array kosong `[]`.
- Panggil `simpanData()` setiap kali terjadi perubahan data (tambah transaksi, hapus transaksi, tandai lunas, dan impor JSON).
Yang diperbaiki :
dari =>
const KUNCI = "kasFreelanceTransaksi";
let transaksi = [];

function muatData() {
  try {
    const mentah = localStorage.getItem(KUNCI);
    transaksi = mentah ? JSON.parse(mentah) : [];
    if (!Array.isArray(transaksi)) transaksi = [];
  } catch (e) { transaksi = []; }
}
function simpanData() { localStorage.setItem(KUNCI, JSON.stringify(transaksi)); }
menjadi =>
const KUNCI_STORAGE = "transaksi-kaslepas";
let transaksi = [];

function simpanData() {
  // array objek -> teks JSON
  localStorage.setItem(KUNCI_STORAGE, JSON.stringify(transaksi));
}

function muatData() {
  // teks JSON -> array objek (dipanggil sekali saat halaman dibuka)
  try {
    const teks = localStorage.getItem(KUNCI_STORAGE);
    transaksi = teks ? JSON.parse(teks) : [];
  } catch (err) {
    transaksi = []; // data rusak -> mulai kosong, tidak error
  }
}

--------

Prompt : Bagaimana cara menghitung ringkasan saldo, pemasukan, pengeluaran, dan piutang klien agar tagihan yang belum dibayar tidak masuk ke pemasukan?
Jawaban :
- Pisahkan perhitungan menggunakan helper `jumlahkan(daftarTransaksi)` yang memakai `reduce()` agar kode lebih ringkas dan mudah dibaca.
- Hitung `pemasukan` hanya dari transaksi dengan `t.jenis === "pemasukan"` dan `t.status !== BELUM`.
- Hitung `pengeluaran` dari transaksi dengan `t.jenis === "pengeluaran"`.
- Hitung `piutang` dari transaksi dengan `t.status === BELUM`, sehingga `saldo` dihitung sebagai `pemasukan - pengeluaran`.
- Saat tombol "Tandai lunas" diklik, `tandaiLunas(id)` cukup mengubah `t.status = LUNAS`, menyimpan ke `localStorage`, lalu memanggil `render()` tanpa membuat transaksi duplikat.
Yang diperbaiki :
dari =>
function hitungRingkasan() {
  let masuk = 0, keluar = 0, piutang = 0, jumlahPiutang = 0;
  transaksi.forEach((t) => {
    if (t.jenis === "pengeluaran") keluar += t.nominal;
    else if (t.status === "belum dibayar") { piutang += t.nominal; jumlahPiutang++; }
    else masuk += t.nominal;
  });
  return { masuk, keluar, saldo: masuk - keluar, piutang, jumlahPiutang };
}
menjadi =>
function jumlahkan(daftarTransaksi) {
  return daftarTransaksi.reduce(function (total, t) {
    return total + t.nominal;
  }, 0);
}

function hitungRingkasan() {
  // Pemasukan hanya yang sudah lunas; tagihan belum dibayar = piutang
  const pemasukan = jumlahkan(
    transaksi.filter(function (t) {
      return t.jenis === "pemasukan" && t.status !== BELUM;
    })
  );
  const pengeluaran = jumlahkan(
    transaksi.filter(function (t) {
      return t.jenis === "pengeluaran";
    })
  );
  const piutang = jumlahkan(
    transaksi.filter(function (t) {
      return t.status === BELUM;
    })
  );

  return { pemasukan, pengeluaran, saldo: pemasukan - pengeluaran, piutang };
}

--------

Prompt : Bagaimana cara menambahkan fitur filter jenis, kategori, dan pencarian catatan sekaligus merender daftar dengan aman dari input HTML serta memakai event delegation?
Jawaban :
- Buat fungsi `ambilTransaksiTampil()` yang memfilter berdasarkan `filterJenis`, `filterKategori`, dan kata kunci `filterKata` (case-insensitive pada `catatan`), lalu mengurutkan dari tanggal dan `id` terbaru.
- Karena `renderDaftar()` merangkai elemen menggunakan `li.innerHTML`, bungkus teks dari pengguna (`t.kategori` dan `t.catatan`) dengan helper `escapeHtml()` agar tidak dieksekusi browser sebagai kode HTML.
- Daripada memasang `onclick` pada setiap tombol `Hapus` dan `Tandai lunas`, tambahkan atribut `data-aksi` dan `data-id`, lalu tangani semuanya melalui satu event listener `daftar.addEventListener("click", klikDaftar)`.
Yang diperbaiki :
dari =>
const aksi = document.createElement("div");
aksi.className = "aksi";
if (belum) {
  const l = document.createElement("button");
  l.textContent = "Tandai lunas";
  l.onclick = () => tandaiLunas(t.id);
  aksi.appendChild(l);
}
const h = document.createElement("button");
h.className = "hapus";
h.textContent = "Hapus";
h.onclick = () => hapusTransaksi(t.id);
aksi.appendChild(h);
menjadi =>
function escapeHtml(teks) {
  const div = document.createElement("div");
  div.textContent = teks;
  return div.innerHTML;
}

// di dalam renderDaftar():
const tombolLunas = adalahPiutang
  ? '<button data-aksi="lunas" data-id="' + t.id + '">Tandai lunas</button>'
  : "";

li.innerHTML =
  "<div>" +
    "<strong>" + escapeHtml(t.kategori) + "</strong>" + lencana +
    "<small>" + t.tanggal + catatan + "</small>" +
  "</div>" +
  '<div class="kanan">' +
    '<span class="nominal">' + tanda + " " + formatRupiah(t.nominal) + "</span>" +
    tombolLunas +
    '<button data-aksi="hapus" data-id="' + t.id + '">Hapus</button>' +
  "</div>";

// satu listener untuk semua tombol di daftar (event delegation)
function klikDaftar(event) {
  const aksi = event.target.dataset.aksi;
  const id = Number(event.target.dataset.id);

  if (aksi === "hapus") hapusTransaksi(id);
  if (aksi === "lunas") tandaiLunas(id);
}

daftar.addEventListener("click", klikDaftar);

--------

Prompt : Bagaimana cara memvalidasi form transaksi supaya semua pesan kesalahan tampil rapi di halaman (bukan alert) karena form memakai atribut `novalidate`?
Jawaban :
- Gunakan `<ul id="pesan-error" class="error"></ul>` di atas tombol Simpan pada `index.html` supaya setiap kesalahan bisa ditampilkan sebagai satu butir daftar.
- Di `script.js`, buat fungsi `validasi(data)` yang mengumpulkan pesan ke array `error` apabila tanggal kosong, kategori belum dipilih, atau nominal tidak lebih dari 0 (`!(data.nominal > 0)`).
- Buat fungsi `tampilkanError(daftarError)` untuk mengisi elemen `<li>` secara aman dengan `textContent`.
- Di `tambahTransaksi(event)`, hentikan penyimpanan dengan `if (error.length > 0) return;` jika validasi gagal.
Yang diperbaiki :
dari =>
<p id="error" class="error" role="alert"></p>

// app.js (versi awal)
function validasiForm(v) {
  const salah = [];
  if (!v.tanggal) salah.push(["tanggal", "Tanggal wajib diisi."]);
  if (!v.nominal || v.nominal <= 0) salah.push(["nominal", "Nominal harus lebih dari 0."]);
  if (v.jenis === "pemasukan" && !v.klien) salah.push(["klien", "Nama klien wajib diisi untuk pemasukan."]);
  return salah;
}
menjadi =>
<ul id="pesan-error" class="error"></ul>

// script.js
function validasi(data) {
  const error = [];
  if (!data.tanggal) error.push("Tanggal wajib diisi.");
  if (!data.kategori) error.push("Kategori wajib dipilih.");
  if (!(data.nominal > 0)) error.push("Nominal wajib diisi dan harus lebih dari 0.");
  return error;
}

function tampilkanError(daftarError) {
  pesanError.innerHTML = "";
  daftarError.forEach(function (pesan) {
    const li = document.createElement("li");
    li.textContent = pesan;
    pesanError.appendChild(li);
  });
}

--------

Prompt : Bagaimana cara menambahkan fitur backup ekspor dan impor data JSON agar pengguna bisa menyimpan atau memindahkan riwayat transaksi?
Jawaban :
- Tambahkan section `Backup Data` di `index.html` berisi tombol `#tombol-ekspor` dan `<label class="tombol-file">` yang membungkus `<input type="file" id="input-impor" accept=".json,application/json" hidden>`.
- Untuk ekspor, ubah array `transaksi` menjadi `Blob` bertipe `application/json`, buat tautan unduh sementara `backup-kaslepas.json` lewat `URL.createObjectURL(blob)`, klik secara otomatis, lalu bersihkan dengan `URL.revokeObjectURL(link.href)`.
- Untuk impor, baca isi file dengan `FileReader`, parse JSON di dalam `try/catch`, pastikan hasilnya array dan setiap item lolos `dataValid(t)`, lalu minta konfirmasi dengan `confirm()` sebelum mengganti data.
- Kosongkan kembali `inputImpor.value = ""` agar file yang sama dapat dipilih ulang bila diperlukan.
Yang diperbaiki :
dari =>
<!-- Belum ada fitur backup di versi awal (index.html) -->
menjadi =>
<section class="kotak">
  <h2>Backup Data</h2>
  <div class="backup">
    <button type="button" id="tombol-ekspor">Ekspor JSON</button>
    <label class="tombol-file">Impor JSON
      <input type="file" id="input-impor" accept=".json,application/json" hidden>
    </label>
  </div>
  <p id="pesan-impor" class="info-kecil"></p>
</section>

// script.js
function ekspor() {
  const blob = new Blob([JSON.stringify(transaksi, null, 2)], { type: "application/json" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = "backup-kaslepas.json";
  link.click();
  URL.revokeObjectURL(link.href);
}

function dataValid(t) {
  return (
    typeof t === "object" && t !== null &&
    typeof t.id === "number" &&
    typeof t.tanggal === "string" &&
    (t.jenis === "pemasukan" || t.jenis === "pengeluaran") &&
    typeof t.kategori === "string" &&
    typeof t.nominal === "number" && t.nominal > 0
  );
}

--------

Prompt : Kenapa daftar transaksi tidak muncul setelah perubahan terakhir di `script.js`? (Temuan pengecekan kode saat ini)
Jawaban :
- Di dalam fungsi `renderDaftar()` pada `script.js` baris 166–167, properti `.length` pada pengecekan `tampil.length === 0` terhapus sehingga menimbulkan `SyntaxError: Unexpected token '==='`.
- Karena `SyntaxError` terjadi saat parsing file, seluruh `script.js` gagal dijalankan sehingga data dari `localStorage`, dropdown kategori, dan daftar transaksi tidak ikut ter-render.
- Kembalikan kode tersebut menjadi `if (tampil.length === 0) {`.
Yang diperbaiki :
dari =>
if (tampil.
   === 0) {
  daftar.innerHTML = '<li class="kosong">Belum ada transaksi.</li>';
  return;
}
menjadi =>
if (tampil.length === 0) {
  daftar.innerHTML = '<li class="kosong">Belum ada transaksi.</li>';
  return;
}

---------

Catatan: Entri `Prompt` di atas disusun berdasarkan struktur kode akhir (`index.html`, `style.css`, `script.js`) serta riwayat commit Git pada repositori ini (`faa1daa` hingga `8b1bcbf`). Silakan sesuaikan kalimat `Prompt` jika perlu agar cocok dengan riwayat percakapan asli yang kamu kirimkan.
