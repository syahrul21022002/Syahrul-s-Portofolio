# Portofolio Syahrul Babu Salam

Situs portofolio statis (HTML, CSS, JS murni) untuk GitHub Pages.

## 1. Pasang di GitHub Pages (sekali saja)

1. Daftar/masuk di https://github.com
2. Klik **New repository**. Nama bebas (mis. `portofolio`), pilih **Public**, klik **Create repository**.
3. Klik **uploading an existing file**, lalu seret ke halaman: `index.html`, `.nojekyll`, dan **folder `images`**. Klik **Commit changes**.
   (Jika file `.nojekyll` tidak terlihat di komputer, abaikan saja, situs tetap jalan.)
4. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Alamat situs: `https://USERNAME.github.io/NAMA-REPO/`
   (jika repo bernama `USERNAME.github.io`, alamatnya `https://USERNAME.github.io/`)

## 2. Edit tanpa ngoding

1. Buka situsmu dengan menambahkan `?edit` di ujung alamat, mis. `https://USERNAME.github.io/portofolio/?edit`
   (atau tekan **Ctrl+Shift+E**).
2. Klik teks untuk mengetik. Klik foto untuk mengganti. Klik tombol/link untuk mengubah tujuan link. Tombol **Warna** mengubah warna situs.
3. Klik **Simpan index.html**. File terunduh.
4. Di repo GitHub: **Add file → Upload files**, unggah `index.html` baru (menimpa yang lama), lalu **Commit changes**.
5. Tunggu 1–2 menit, situs ter-update.

Catatan: pengunjung lain yang membuka `?edit` hanya mengubah tampilan di browser mereka sendiri. Situs tidak ikut berubah.

## 3. Struktur

```
index.html   semua teks, gaya (CSS), dan skrip
images/      foto dan logo
.nojekyll    mematikan pemrosesan Jekyll
```
