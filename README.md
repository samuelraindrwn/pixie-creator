# Pixie Creator

Pixie Creator adalah proyek video pendek bergaya game pixel retro tentang teknologi sehari-hari. Setiap episode menjawab satu pertanyaan dalam 25–30 detik. Di *The Runaway Seat*, misalnya, penonton mengikuti kursi B7 dari dua layar HP sampai hanya satu pembeli mendapat tiket.

## Referensi kreatif

- **Skrip dan voice-over — How Come? (YouTube).** Hook video ini mengajak penonton menebak kenapa septic tank seolah nggak pernah penuh. Perhatikan tempo narator saat bak mulai penuh, pipa ditambahkan, lalu muncul masalah baru karena cairan masih membawa kotoran. Setiap kalimat memberi alasan untuk melihat adegan berikutnya. Setelah jawabannya terlihat, CTA “Habis ini mau kita bongkar apa?” mengajak penonton memilih topik selanjutnya. [Channel How Come?](https://www.youtube.com/@howcomeidyt) · [Short asli](https://www.youtube.com/shorts/h7rtIQIk8C4) · [File contoh](./ex-2-septic-tank.mp4)
- **Visual pixel, BGM, dan efek suara — @8bit_sciences (Instagram).** Di `ex-1`, perhatikan benturan sekitar detik 0,4. Efek pendek menandai saat benturan terjadi, lalu gerak mundur dan zoom membawa mata dari permukaan kulit ke bagian dalam. Musik retro menjaga ritme sementara perubahan nada mengikuti perubahan bentuk di layar. [Instagram @8bit_sciences](https://www.instagram.com/8bit_sciences/) · [File contoh](./ex-1-pixel-video.mp4)
- **Contoh episode proyek — The Runaway Seat.** Di sekitar detik 17, kursi B7 berubah status tepat saat nada konfirmasi berbunyi. Tiket yang muncul menjawab pertanyaan pembuka tentang siapa yang berhasil memesan. [Tonton episode B7](./ex-3-runaway-seat.mp4)

## Panduan produksi

Setelah riset dan persetujuan skrip, buat VO bahasa Inggris secara lokal dengan Qwen3-TTS VoiceDesign (suara A). Simpan WAV mentah di arsip episode. Bandingkan artikulasi dan karakter dengan sampel yang disetujui, lalu atur durasi lewat jeda agar tempo tiap kata tetap utuh. Siapkan BGM, SFX, mix VO + BGM, dan storyboard di komputer lokal. Setelah pengguna menyetujui keempat bahan review, animasikan sprite dan caption secara lokal dengan Python/Pillow. Gabungkan gambar dan audio, render MP4 final dengan FFmpeg lokal, lalu periksa hasilnya sebelum menyimpannya di `outputs/`. [Alur persetujuan](./AGENTS.md) · [Cara produksi, render, dan pemeriksaan kualitas](./SKILL.md)

Ketiga video referensi ada di direktori utama. Bahan kerja tiap episode disimpan secara lokal di `arsip/<nama-episode>/`, dan MP4 final di `outputs/`. Git mengabaikan kedua folder tersebut.
