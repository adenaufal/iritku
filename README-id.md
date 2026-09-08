# Iritku

**Iritku** adalah PWA ringan dan mobile-first untuk pencatatan konsumsi BBM motor dengan *metode full-tank*. Bekerja offline, data tersimpan lokal di perangkat, dan menampilkan efisiensi km/L secara real-time dengan UI bersih dan sederhana.

**Buka aplikasinya:** <https://adenaufal.github.io/iritku/>

## Fitur

- Tambah, edit, dan hapus catatan pengisian: jarak tempuh, liter BBM, tanggal, catatan (opsional).
- Hitung km/L otomatis dengan indikator warna pada kartu riwayat (hijau / kuning / merah).
- Header statistik: rata-rata, terbaik, terburuk, dan total.
- 100% penyimpanan lokal — tanpa akun, tanpa pelacakan, tanpa koneksi internet. Tersedia ekspor CSV.
- Bantuan jarak: buka Google Maps, salin jarak rute, lalu "Tempel & Isi" untuk mengisi kolom jarak.
- Offline-first: bisa diinstal sebagai PWA dengan cache service worker (stale-while-revalidate).
- Dark mode: mengikuti sistem secara default, dengan toggle manual (auto / gelap / terang).

## Metode full-tank

1. Isi tangki sampai penuh.
2. Jalani motor seperti biasa.
3. Isi lagi sampai penuh.
4. Masukkan jarak yang ditempuh dan liter yang masuk — Iritku menghitung km/L.

Dilakukan konsisten, metode ini memberikan tren konsumsi yang akurat per pengisian.

## Cara Pakai

1. Buka aplikasinya (bisa diinstal sebagai PWA di Android/Chrome/Edge desktop).
2. Tap tombol **+** untuk mencatat pengisian.
3. Isi jarak (pakai helper peta untuk menempel jarak dari Google Maps jika perlu), liter BBM, tanggal, dan catatan opsional.
4. Simpan — riwayat dan statistik langsung diperbarui dan tersimpan lokal.
5. Tap kartu untuk edit; tap **🗑** dua kali untuk hapus.

## Data & Privasi

Semua data tersimpan di LocalStorage browser dengan kunci `iritkuData`. Tidak ada data yang dikirim ke server. Menghapus data browser akan menghapus riwayat — gunakan **Ekspor CSV** untuk menyimpan cadangan.

## Pengembangan

- Tanpa build step dan tanpa dependensi: `index.html` + aset statis (`manifest.webmanifest`, `sw.js`, `icon.svg`).
- Jalankan lokal dengan server statis apa pun (mis. `python -m http.server`), atau buka `index.html` langsung — service worker dan prompt instalasi butuh HTTP(S), selebihnya berjalan dari `file://`.
- Untuk reset data lokal, hapus kunci `iritkuData` di DevTools → Application → Storage.

## Batasan

- Jarak harus disalin manual dari Google Maps; tidak ada pengambilan otomatis tanpa API key.
- Pembacaan clipboard butuh gesture pengguna dan izin browser; jika diblokir, tempel manual.
- Tidak ada sinkronisasi cloud (by design — data tetap di perangkatmu).

## Lisensi

[MIT](LICENSE)
