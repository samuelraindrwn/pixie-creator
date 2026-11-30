# Panduan produksi video pixel

Proyek ini membuat video edukasi pendek bergaya game pixel retro untuk penonton awam. **Setiap episode membahas teknologi.** Mulai dari satu pertanyaan tentang teknologi yang penonton pakai sehari-hari. Pilih satu objek yang bisa mereka ikuti dari hook sampai jawabannya.

Misalnya, “Kenapa dua HP bisa menampilkan kursi kosong yang sama, tapi cuma satu orang mendapat tiket?” Ikuti kursi B7 dari layar kedua HP sampai satu pemesanan dikonfirmasi. Untuk episode tentang antrean printer, ikuti satu gambar kucing dari klik *Print* sampai kertas keluar. Pilih aksi yang memperlihatkan cara kerja teknologi, lalu perkenalkan istilah teknis setelah penonton melihat prosesnya.

## Referensi proyek

Ikuti [SKILL.md](./SKILL.md) untuk detail produksi, termasuk koordinat area aman dan pengaturan audio. Sebelum menulis skrip atau membuat storyboard, tonton ketiga referensi berikut dengan suara aktif.

- [ex-1-pixel-video.mp4](./ex-1-pixel-video.mp4) memberi acuan untuk gerak sprite, zoom, rewind, dan efek suara yang menandai aksi.
- [ex-2-septic-tank.mp4](./ex-2-septic-tank.mp4) memberi acuan untuk tempo narasi, urutan sebab-akibat, dan pertanyaan penutup.
- [ex-3-runaway-seat.mp4](./ex-3-runaway-seat.mp4) adalah acuan final yang disetujui untuk episode teknologi. Perhatikan kapan status kursi berubah, kapan nada konfirmasi berbunyi, dan bagaimana tiket menjawab hook.

## Alur kerja

1. **Riset topik dan video sejenis.** Baca dokumentasi resmi dan sumber primer yang relevan. Periksa fakta, angka beserta konteksnya, dan urutan sebab-akibat pada satu contoh nyata. Cari video bertopik serupa di ketiga platform (TikTok, Instagram Reels, dan YouTube Shorts) serta di pustaka proyek, termasuk referensi `ex-*.mp4`, episode final di `outputs/`, serta skrip dan storyboard di `arsip/`. Bandingkan pertanyaan pembuka, contoh, dan cara tiap video menjelaskan prosesnya. Pilih sudut cerita yang memberi penonton jawaban atau pengalaman visual berbeda, misalnya dengan menelusuri bagian proses yang belum diperlihatkan. Di `arsip/<nama-episode>/`, catat sumber tiap klaim, tautan video atau path relatif bahan lokal yang ditelaah, serta apa yang membedakan ide terpilih. Mulai menulis skrip setelah sudut cerita jelas dan sumber mendukung penjelasan beserta kondisi berlakunya.
2. **Persetujuan 1 — skrip tertulis.** Tulis sekitar 65–70 kata dalam bahasa Inggris sederhana untuk video 25–30 detik. Buka dengan aksi yang mengundang pertanyaan pada detik pertama, jelaskan penyebabnya, tunjukkan hasilnya, lalu tutup dengan satu CTA. Serahkan teks lengkapnya untuk direview. Jika ada revisi, ajukan kembali skripnya. Tunggu persetujuan pengguna sebelum membuat VO, musik, efek, atau storyboard.
3. **Siapkan bahan dari skrip yang disetujui.** Buat VO bahasa Inggris secara lokal dengan Qwen3-TTS VoiceDesign (suara A). Simpan WAV mentah di arsip episode. Bandingkan karakter dan artikulasi dengan [acuan VO](./SKILL.md#3-skrip-voice-over-dan-pacing). Buat ulang take yang terdengar bergema, dobel, atau robotik. Atur durasi lewat jeda sambil mempertahankan tempo tiap kata. Buat trek BGM dan trek SFX terpisah. Untuk audio review, gabungkan hanya VO dan BGM. Buat panel storyboard mengikuti audio itu dan tandai waktu adegan, gerak, caption, serta titik masuk SFX.
4. **Persetujuan 2 — serahkan bahan, lalu berhenti.** Batasi paket review pada (1) VO mentah suara A, (2) BGM dan SFX sebagai trek terpisah, (3) satu file audio VO + BGM, dan (4) storyboard visual bertiming. Minta persetujuan pengguna dan tunggu jawabannya. Jika ada revisi, serahkan kembali bahan yang diperbarui dan tunggu persetujuan atas versi terbaru.
5. **Rakit di komputer lokal setelah pengguna secara eksplisit menyetujui keempat bahan dan semua revisi selesai.** Mulai animasi antarpanel, pemasangan caption, perakitan gambar dan suara, render pratinjau, serta ekspor MP4 final pada tahap ini. Tambahkan SFX yang disetujui ke audio VO + BGM pada titik masuk dalam storyboard. Gunakan grid pixel yang konsisten dan caption kontras maksimal dua baris di area aman. Selaraskan perubahan status di layar dengan kata dan bunyi yang menjelaskannya.
6. **Periksa hasil ekspor, lalu simpan MP4 final di `outputs/`.** Gunakan H.264 vertikal 1080 × 1920, 30 fps, dan AAC stereo 48 kHz. Periksa keterbacaan hook dan caption pada ukuran HP, kejernihan narasi di atas musik, serta sinkronisasi gambar dan suara sampai akhir CTA. Simpan episode baru dengan nama yang sesuai topiknya agar [hasil B7](./outputs/runaway-seat.mp4) tetap tersedia.

## Lokasi file produksi

Gunakan `outputs/` hanya untuk MP4 final yang siap diunggah. Simpan semua bahan lain di `arsip/<nama-episode>/`, termasuk skrip, trek audio, storyboard, preview, revisi, dan file teks caption beserta hashtag.
