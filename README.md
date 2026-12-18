# Putar Pikir

Website latihan menulis spontan. Tarik tuas untuk dapat topik acak, lalu tulis jawabanmu di kolom yang tersedia.

## Fitur

- Tuas topik acak dengan 30 kategori (170 topik)
- Kolom jawaban dengan penghitung kata
- Panduan metode menjawab per topik (STAR, PREP, PEEL, PPF, MECE, alur cerita) dan tombol untuk menempel kerangka ke jawaban
- Riwayat jawaban (maksimal 30) dan statistik: streak, jumlah jawaban, rata-rata kata
- Kartu quote dan fun fact

Semua data (riwayat dan statistik) tersimpan di browser pengunjung memakai `localStorage`, jadi tidak perlu server atau database.

## Cara menayangkan di GitHub Pages

1. Buat repositori baru di GitHub, misalnya `putar-pikir`.
2. Unggah file `index.html` dan `README.md` ke repositori itu (tombol **Add file > Upload files**, lalu **Commit changes**).
3. Buka **Settings > Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`, kemudian **Save**.
5. Tunggu sekitar satu sampai dua menit. Alamat websitemu akan berbentuk:
   `https://USERNAME.github.io/putar-pikir/`

Kalau memakai Git dari terminal:

```bash
git init
git add .
git commit -m "Putar Pikir"
git branch -M main
git remote add origin https://github.com/USERNAME/putar-pikir.git
git push -u origin main
```

## Fitur AI

Di versi ini, fitur yang membutuhkan AI (chat Teman Pikir, penilaian skor otomatis, topik dari AI, panduan khusus dari AI, dan tombol "Kembangkan jawabanmu") **tidak aktif** dan disembunyikan otomatis. Fitur itu hanya jalan di dalam Claude. Website tetap berfungsi penuh untuk topik acak, kolom jawaban, panduan metode, riwayat, dan statistik.

Kalau mau mengaktifkan AI di GitHub Pages, jangan menaruh API key langsung di `index.html` karena akan terlihat oleh semua orang. Pakai layanan perantara (misalnya Cloudflare Workers atau Vercel Functions) yang menyimpan kuncinya di sisi server.

## Mengubah isi

- **Topik:** edit objek `T` di bagian `<script>` pada `index.html`. Tiap kunci adalah nama kategori, isinya daftar topik.
- **Metode per kategori:** edit objek `MAP` (nama kategori ke nama kerangka) dan `G` (isi panduan tiap kerangka).
- **Quote dan fun fact:** edit array `Q` dan `F`.
- **Warna:** ubah variabel CSS di bagian `:root` pada awal `<style>`.

## Catatan teknis

- Satu file HTML tanpa build tool.
- Font memakai Google Fonts (Fraunces dan DM Sans). Kalau offline, tampilan memakai font bawaan sistem.
