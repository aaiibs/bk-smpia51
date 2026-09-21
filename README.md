# Catatan & Laporan Bimbingan Konseling
**SMP Islam Al Azhar 51 IIBS Karanganyar**

Laman internal untuk mencatat layanan BK (input oleh guru BK), membacanya
(pimpinan dan guru/karyawan sesuai hak akses), serta mencetak laporan PDF
untuk orang tua murid.

Isi repo:

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh laman web (satu berkas, siap di-hosting di GitHub Pages) |
| `Code.gs` | Backend Google Apps Script — berisi kode akses, **hanya untuk Apps Script, jangan diunggah ke GitHub** |
| `Ttd.gs` | TTD & stempel digital Kepala Sekolah — **hanya untuk Apps Script, jangan diunggah ke GitHub** |
| `.gitignore` | Menjaga `Code.gs` dan `Ttd.gs` agar tidak ikut ter-commit |

Yang diunggah ke GitHub cukup **`index.html`** dan `README.md`.

---

## Apa itu kode akses?

Kode akses adalah **kata sandi bersama per peran**. Tidak ada akun per orang:
semua guru BK memakai satu kode yang sama, semua pimpinan satu kode, dan semua
guru/karyawan satu kode. Kodenya Anda tentukan sendiri di `Code.gs`:

```js
var AKSES = {
  'kode-untuk-guru-bk':   { role: 'bk',       nama: 'Guru BK' },
  'kode-untuk-pimpinan':  { role: 'pimpinan', nama: 'Pimpinan Sekolah' },
  'kode-untuk-guru':      { role: 'guru',     nama: 'Guru / Karyawan' }
};
```

Saat masuk, pengguna memilih peran lalu mengetik kodenya. Server memeriksa
kode itu dan menentukan apa saja yang boleh dilihat. Kode dibagikan lewat
jalur pribadi (bukan grup besar), dan sebaiknya diganti tiap semester atau
bila ada yang keluar.

## Peran & hak akses

| Peran | Bisa melihat | Bisa mengubah | Cetak PDF |
|---|---|---|---|
| **Guru BK** | seluruh data termasuk narasi konseling | ya (tambah, ubah, hapus) | ya |
| **Pimpinan Sekolah** | seluruh data termasuk narasi konseling | tidak | ya |
| **Guru / Karyawan** | ringkasan saja — kolom *Hasil Layanan* dan *Hasil Follow up* disembunyikan | tidak | tidak |

Penyaringan narasi dilakukan **di sisi server** (Apps Script), bukan hanya
disembunyikan di tampilan. Jadi peran Guru/Karyawan memang tidak pernah
menerima isi narasinya.

---

## Status pemasangan (21 Sep 2026)

* Backend terpasang di proyek Apps Script **"BK SMPIA 51 - Backend"** milik
  alifrohman@aaiibs.sch.id, di-deploy sebagai Aplikasi web (akses: Siapa saja).
* URL sudah tertanam di `index.html`. Tinggal unggah `index.html` ke GitHub.
* Catatan: proyek harus milik akun yang men-deploy. Script yang terikat ke
  spreadsheet milik orang lain (mis. milik Pak Putut) tidak bisa di-deploy
  oleh editor — itu penyebab error "tidak memiliki izin".
* Bila `Code.gs` diubah: **Terapkan → Kelola deployment → ✎ → Versi: Versi
  baru → Terapkan** agar URL tetap sama.

## Pemasangan (sekali saja, ±15 menit)

### 1. Pasang backend

1. Buka spreadsheet BK → menu **Ekstensi → Apps Script**.
2. Hapus isi `Code.gs` bawaan, tempel seluruh isi `Code.gs` dari repo ini.
3. Ubah bagian **KONFIGURASI** di baris atas:
   * `SECRET` — ganti dengan kalimat acak panjang milik Anda sendiri.
   * `AKSES` — ganti ketiga kode akses. Contoh bawaan **wajib diganti**.
4. **Deploy → New deployment → Web app**
   * *Execute as*: **Me**
   * *Who has access*: **Anyone**
   * Klik **Deploy**, lalu izinkan akses saat diminta.
5. Salin URL yang berakhiran `/exec`.
6. Tambah berkas kedua: klik **+** di samping *Files* → **Script** → beri nama
   `Ttd`, lalu tempel isi `Ttd.gs`. Setelah itu **Deploy → Manage deployments →
   Edit → Version: New version → Deploy** agar perubahan aktif.

   TTD dan stempel hanya dikirim server kepada pengguna yang login sebagai
   Guru BK atau Pimpinan. Guru/Karyawan tidak pernah menerimanya.

> Uji cepat: di editor Apps Script pilih fungsi `tesBaca` lalu **Run**.
> Pada Log akan muncul jumlah catatan yang berhasil dibaca.

Saat pertama dijalankan, script menambahkan empat kolom bantu di spreadsheet
(`Status`, `Konselor`, `ID`, `Diperbarui`). Kolom lama tidak diubah dan format
tanggal tetap ditulis gaya Indonesia (`21 September 2026`).

### 2. Pasang laman web

1. Buka `index.html`, cari baris:
   ```js
   const APPS_SCRIPT_URL = '';
   ```
   Isi dengan URL `/exec` tadi.
2. Sekalian lengkapi blok `SEKOLAH` di bawahnya — nama kepala sekolah dan
   guru BK dipakai pada blok tanda tangan laporan PDF.
3. Unggah `index.html` ke repo GitHub Anda.
4. **Settings → Pages → Branch: main / root → Save.**
5. Laman terbit di `https://<user>.github.io/<repo>/`.

> Tanpa `APPS_SCRIPT_URL`, laman tetap terbuka dalam **mode contoh** memakai
> tiga catatan fiktif — berguna untuk mendemokan tampilan tanpa menyentuh
> data asli.

---

## Isi laman

**Dasbor** — jumlah catatan, murid terlayani, kasus dalam pemantauan dan yang
selesai; sebaran per kelas, bidang layanan, tren bulanan, serta daftar
"Perlu Perhatian" (kasus belum selesai dan murid dengan kasus berulang).

**Data Kasus** — pencarian bebas plus filter kelas, bidang, dan status. Klik
satu baris untuk membuka detail lengkap; dari situ guru BK bisa mengubah,
menghapus, atau mencetak satu catatan. Tersedia juga unduh CSV.

**Input Catatan** — form lengkap mengikuti kolom spreadsheet, tersimpan
langsung ke sheet. Status kasus terisi otomatis bila dikosongkan.

**Laporan & PDF** — tiga jenis laporan:
* *Laporan Individu Murid* — seluruh sesi satu murid, berkop sekolah dan
  blok tanda tangan. Inilah yang diserahkan ke orang tua.
* *Rekap per Kelas*
* *Rekap Periode* — seluruh kasus dalam rentang tanggal.

Pilihan **Ringkas / Penuh** menentukan apakah narasi konseling ikut dicetak.
Untuk orang tua gunakan **Ringkas**; narasi lengkap sesi konseling umumnya
tidak diserahkan mentah-mentah.

Cetak PDF memakai dialog cetak peramban — pilih tujuan **"Save as PDF"**.
Tidak ada pustaka tambahan, jadi laman tetap ringan dan tidak bergantung CDN
pihak ketiga.

---

## Catatan penting tentang kerahasiaan

* **Jangan pernah menaruh data murid di dalam repo.** Semua data tetap di
  spreadsheet; `index.html` hanya berisi kode.
* Jika repo GitHub bersifat **public**, siapa pun bisa membaca kode — termasuk
  URL Apps Script. Karena itu kode akses menjadi satu-satunya penjaga. Lebih
  aman: **jadikan repo private**, atau hosting di ranah sekolah sendiri.
* Kode akses sebaiknya dibedakan per peran dan diganti tiap tahun pelajaran.
* Sesi login berlaku 12 jam, lalu harus masuk ulang.

---

## Menyesuaikan warna

Semua warna ada di satu blok di awal `index.html`:

```css
--navy:#0B2B54;   /* biru dongker */
--gold:#C9A227;   /* kuning emas  */
```

Ubah nilainya, seluruh laman dan lembar cetak ikut menyesuaikan. Logo saat ini
memakai monogram "51"; ganti dengan `<img src="logo.png">` bila ingin memakai
logo resmi sekolah.
