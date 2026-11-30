---
name: pixel-video-explainer
description: Gunakan untuk membuat atau merevisi video edukasi vertikal 25–30 detik bergaya game pixel retro, dari hook visual, narasi Inggris suara A dari Qwen3-TTS, musik dan efek arcade, hingga storyboard dan perakitan MP4 setelah bahan disetujui.
---

# Video edukasi pixel untuk penonton awam

Mulai dari satu pertanyaan yang bisa dijawab lewat aksi di layar. Pilih objek sehari-hari yang bisa diikuti dari awal sampai akhir. Dalam [*The Runaway Seat*](./ex-3-runaway-seat.mp4), kursi B7 yang kabur menarik perhatian. Perjalanan kursi itu kemudian menjelaskan bagaimana dua HP membaca catatan yang sama, tetapi hanya satu pemesanan yang berhasil. Untuk topik lain, pilih objek dan lelucon yang lahir dari mekanismenya sendiri.

## Durasi dan urutan produksi

**Video final wajib berdurasi minimal 25 detik dan maksimal 30 detik.** Hitung sejak frame pertama hook sampai gambar dan bunyi terakhir, termasuk CTA dan ekor audio.

Kerjakan seluruh produksi di komputer lokal. Buat VO bahasa Inggris dengan **Qwen3-TTS VoiceDesign (suara A)** dan simpan WAV mentah di arsip episode. Ikuti dua tahap persetujuan di bawah ini.

**Riset topik sebelum menulis skrip.** Saat pengguna memberi topik, rumuskan pertanyaan yang ingin dijawab penonton. Pelajari cara kerjanya dari sumber primer yang relevan, seperti dokumentasi resmi, penelitian asli, atau data dari pihak yang mengukurnya.

- Telusuri satu contoh konkret dari tindakan awal sampai hasilnya. Periksa bagian mana yang berlaku umum dan mana yang bergantung pada produk, versi, atau kondisi tertentu. Untuk topik database, misalnya, telusuri apa yang terjadi sejak pemain menekan Save sampai skornya muncul lagi saat game dibuka.
- Cocokkan setiap klaim utama dengan bagian sumber yang mendukungnya. Untuk angka yang ingin dipakai, cek satuan, tanggal, dan apa yang diukur. Jika sumber berbeda, periksa konteksnya dan persempit klaim hingga akurat.
- Cari video bertopik sama atau mirip di **TikTok, Instagram Reels, dan YouTube Shorts**. Coba kata kunci yang menyebut topik dan pertanyaan awam yang ingin dijawab. Telusuri juga pustaka pribadi proyek, termasuk referensi `ex-*.mp4`, episode di `outputs/`, serta skrip dan storyboard terdahulu di `arsip/`. Jika pencarian di suatu platform tidak menemukan contoh relevan atau videonya tidak bisa diputar, catat hasil pencariannya dan gunakan materi yang bisa diperiksa untuk perbandingan.
- Tonton video yang relevan. Catat pertanyaan pembuka, contoh atau analogi yang dipakai, cara visual menjelaskan mekanismenya, dan jawaban yang didapat penonton. Bandingkan dengan episode sendiri, lalu pilih sudut yang memberi penonton sesuatu yang berbeda. Misalnya, jika contoh database yang ditemukan berfokus pada penyimpanan skor game, episode baru bisa mengikuti perubahan alamat pengiriman saat pelanggan mengedit pesanannya. Dasarkan penjelasan mekanismenya pada sumber primer.
- Simpan catatan ringkas di `arsip/<nama-episode>/` berisi fakta dan sumbernya, tautan video pembanding atau path relatif untuk referensi lokal, serta satu kalimat tentang perbedaan ide episode ini dari contoh yang diperiksa. Mulai menulis skrip setelah sudut cerita dipilih dan urutan sebab-akibat, kondisi berlakunya, serta klaim utamanya didukung bukti.

**Persetujuan 1 — skrip tertulis.** Serahkan teks VO, dari hook sampai CTA, dalam bahasa Inggris sederhana. Tunggu persetujuan pengguna sebelum membuat keempat bahan produksi. Jika pengguna meminta revisi, ajukan kembali skrip yang sudah diperbaiki.

**Persetujuan 2 — bahan produksi.** Setelah skrip disetujui, siapkan empat bahan berikut secara berurutan untuk satu review bersama.

1. **Voice-over mentah.** Serahkan WAV asli suara A dari Qwen3-TTS. WAV ini hanya berisi narasi dari skrip yang disetujui.
2. **BGM dan sound effect.** Serahkan musik chiptune dan efek arcade sebagai dua trek terpisah yang masing-masing bisa diputar.
3. **Audio gabungan VO + BGM.** Serahkan satu file audio berisi narasi dan musik dari hook sampai akhir CTA. Gunakan file ini untuk menilai pacing dan kejernihan narasi di atas musik. SFX ditinjau lewat trek terpisah pada butir 2.
4. **Storyboard.** Serahkan panel visual bertiming yang mengikuti audio VO + BGM. Cantumkan potongan skrip, caption, rencana gerak, dan waktu masuk SFX pada panel terkait.

**Berhenti setelah menyerahkan keempat bahan dan minta persetujuan pengguna.** Jika ada revisi, perbarui bahan yang terdampak, serahkan kembali, lalu tunggu jawaban. Perakitan gambar dan audio menjadi video, termasuk render pratinjau atau ekspor MP4, baru boleh dimulai setelah pengguna secara eksplisit menyetujui keempat bahan dan semua revisi selesai. Setelah MP4 final diperiksa, siapkan caption unggahan beserta hashtag seperti pada bagian 7.

## Lokasi file produksi

- `outputs/` khusus untuk MP4 final yang sudah diperiksa dan siap diunggah.
- Simpan semua bahan produksi sejak awal di `arsip/<nama-episode>/`, termasuk skrip, VO, BGM, SFX, audio gabungan, storyboard, file kerja, preview, dan versi revisi. Jika caption unggahan dan hashtag disimpan sebagai file, taruh juga di folder arsip episode.

## Pelajari tiga video contoh sebelum mulai

Sebelum menulis skrip atau menggambar storyboard, tonton ketiga video lokal. Setiap kali meninjaunya, periksa narasi, musik, dan efek suara langsung dari trek audio file, lalu cocokkan waktunya dengan aksi di layar. Lakukan review tanpa mengirim suara ke speaker atau headphone laptop pengguna.

- **Visual pixel dan audio.** Perhatikan benturan sekitar detik 0,4, lalu ikuti bagaimana *rewind*, zoom, dan label pixel membawa mata dari benjolan ke jaringan di bawah kulit. Dengarkan denyut musik retro saat efek pendek menandai aksi dan nada naik atau turun mengikuti perubahan bentuk. Terapkan hubungan antara gerak dan bunyi itu pada objek di topik baru. [Tonton contoh visual pixel dan audio](./ex-1-pixel-video.mp4)
- **Skrip, pacing, dan CTA.** Dengarkan bagian sekitar detik 19–26. Bak cepat penuh, jadi dibuat pipa, tapi cairannya masih membawa kotoran. Tiap akibat langsung memberi alasan untuk kalimat berikutnya. Di akhir, penonton melihat hasilnya sebelum mendengar pertanyaan “Habis ini mau kita bongkar apa?” Pakai ritme dan urutan itu dalam naskah Inggris berdurasi 25–30 detik. [Tonton contoh skrip, pacing, dan CTA](./ex-2-septic-tank.mp4)
- **Hasil final yang disetujui.** Putar [*The Runaway Seat*](./ex-3-runaway-seat.mp4) untuk menilai hasil rakitan utuh. Di detik 0,85, B7 sudah mendarat di HP sebelah dan cap `BOOKED` mengunci leluconnya. Setelah rewind, lihat detik 17,11 saat status benar-benar berubah bersamaan dengan nada konfirmasi. Dengarkan apakah kata Evie tetap jelas di atas musik, lalu perhatikan bagaimana “Two taps, one ticket” menjawab hook sebelum CTA masuk.

## 1. Style dan aturan visual

- Buat animasi **9:16, 1080 × 1920, 30 fps**. Gambar sprite, ekspresi, properti, dan label pada grid pixel yang konsisten. Ukuran kerja **216 × 384** bisa diperbesar tepat 5× dengan *nearest-neighbor* agar tepi pixel tetap tajam.
- Perlihatkan perubahan yang dijelaskan. Saat narator menyebut akibatnya, penonton perlu melihat objek bergerak, jalur bercabang, atau status berganti. Pakai zoom ke bagian dalam, rewind, atau gerak lambat saat itu membantu penonton mengikuti penyebabnya.
- Ukur koordinat dari pojok kiri atas. Pada master 1080 × 1920, jaga **objek dan label penting di x=120–780, y=300–1220**. Tempatkan seluruh kotak caption, termasuk bayangan atau alasnya, di **x=140–760, y=1000–1180**. Sisakan ruang di atas caption untuk aksi utama. Latar boleh memenuhi layar.
- Tulis caption Inggris dalam potongan frasa yang mengikuti ucapan, maksimal dua baris. Gunakan huruf pixel kontras dan sorot kata penting saat diucapkan. Periksa keterbacaan pada ukuran HP. Margin di atas adalah patokan produksi lintas TikTok, Reels, dan Shorts. Posisi tombol dan deskripsi bisa berbeda saat unggah.

## 2. Hook dan CTA

- **Mulai aksinya di detik pertama.** Dalam 1–5 detik, penonton harus melihat hal yang lucu atau mengejutkan dan memahami apa yang bikin penasaran, bahkan saat suara dimatikan. Dalam 0,85 detik pertama pada contoh B7, kaki muncul dari kursi, kursi berlari, lalu mendarat di HP sebelah. Evie bereaksi, *“Did my seat just… run away?!”*
- Hubungkan lelucon dengan jawaban. Sesudah rewind, tunjukkan mekanisme yang membuat kejadian pembuka masuk akal. Kembali ke objek awal untuk memperlihatkan hasilnya. *“Two taps, one ticket”* bekerja karena tiketnya terlihat.
- Setelah jawaban terasa selesai, beri satu CTA singkat yang mudah dijawab, misalnya *“What should we peek inside next?”* Hitung CTA dalam durasi total 25–30 detik.

## 3. Skrip, voice-over, dan pacing

- Dari hook sampai CTA, tulis untuk penonton awam yang baru belajar bahasa Inggris. Pilih kata sehari-hari seperti *save*, *keep*, dan *find*. Pakai kalimat pendek dan aktif, satu ide per kalimat. Pilih lelucon yang terlihat di layar agar penonton bisa ikut tertawa tanpa harus mengenal slang atau idiom.
- Kalau istilah teknis penting untuk topiknya, tunjukkan dulu apa yang terjadi, lalu beri nama. Misalnya, saat nama dan skor muncul dalam satu baris, narator bisa bilang, *“The game saves your name and score together. That’s one record.”*
- Susun tiap kalimat sebagai akibat atau jawaban atas kalimat sebelumnya. Di video B7, kedua HP melihat kursi hijau karena keduanya membaca satu catatan. Melihat kursi belum memesannya, jadi perebutan kursi baru terjadi saat kedua orang mengetuk tombol.
- Mulai dengan **sekitar 65–70 kata**. Arahkan tempo sekitar **150 kata/menit**, lalu ukur durasi sampai akhir CTA. Jika narasi perlu dipotong atau diubah, ajukan skrip revisi untuk disetujui sebelum membuat take baru.
- Buat suara A dengan **Qwen3-TTS-12Hz-1.7B-VoiceDesign**. Konfigurasi yang sudah diuji memakai GGUF `Q4_K_M` untuk model dan tokenizer, `qwentts.cpp` versi `2edb35f` di CPU melalui WSL, bahasa `English`, dan seed `32`. Simpan keluaran asli sebagai WAV PCM mono 24 kHz di arsip episode. Catat model, kuantisasi, seed, dan arahan suara yang dipakai untuk take terpilih. [Model resmi](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-VoiceDesign) · [Bobot GGUF](https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF) · [Runtime lokal](https://github.com/ServeurpersoCom/qwentts.cpp)
- Mulai dengan arahan yang dipakai untuk take *Who Rolled a Four?* yang disetujui. Pertahankan karakter suara A yang cerah, spontan pada hook, akrab saat menjelaskan, dan jahil pada punchline. [Sampel A](./arsip/tes-tts-zoe/qwen-cerah.wav) · [Acuan skrip penuh · 25,20 detik](./arsip/tes-tts-zoe/qwen-a-who-rolled-a-four-revisi.wav)

  > Young adult woman, American English, bright and warm voice, medium-high pitch, clear consonants. Start with genuine surprise and a tiny comic hesitation. Settle into a friendly, matter-of-fact explanation at a measured conversational pace, about 150 words per minute. Leave a short natural beat after each sentence. Finish with a playful smile. Clean dry close-mic narration, one voice only.

- Periksa take mentah dari hook sampai CTA sebelum membuat mix. Cocokkan kata dan pelafalan dengan skrip, terutama nama teknis, lalu bandingkan artikulasi dan karakter dengan acuan. Jika VO terdengar bergema, dobel, atau robotik, buat take baru.
- Atur durasi pada salinan VO mentah dengan menambah atau merapatkan bagian hening antarkalimat. Jaga gelombang suara, tempo, dan pitch setiap kata. Jika durasi masih meleset setelah jeda terasa alami, buat take baru dengan arahan tempo yang disesuaikan. Pada uji awal, suara terdengar berlapis setelah tempo seluruh VO diperlambat.
- Ambil waktu kata dari **salinan setelah penyuntingan**, misalnya dengan `faster-whisper` lokal dan `word_timestamps=True`. Cocokkan transkripsi dengan skrip, lalu dengarkan sambungan jeda dan bagian yang meragukan pada audio. Simpan jumlah frame serta waktu kata dalam satu timeline episode. Untuk aksi yang mengikuti kata tertentu, pakai `round(detik × 30)` sebagai indeks frame sejak nol. Gunakan penanda yang sama untuk storyboard, caption, animasi, dan SFX. [Contoh penanda adegan dan bunyi](./arsip/semantic-search/kerja/cue_sheet.py)

## 4. BGM dan sound effect

- **BGM.** Sintesis musik instrumental di Python lokal. Susun motif empat birama dengan acuan **148 BPM**. Hitung waktu tiap ketukan sebagai `60 / BPM` detik. Gunakan nada *square* pendek untuk melodi, *triangle* untuk bass, pulsa sinus yang turun frekuensinya untuk kick, dan *noise* pendek untuk perkusi. Sisakan ruang pada gag pembuka dan turunkan musik bertahap di akhir CTA. Sesuaikan melodi dengan objek episode. [Fungsi Python untuk membuat nada dan menempatkannya di trek stereo](./arsip/apa-itu-html/kerja/audio/render.py)
- Pasangkan efek dengan kejadian yang punya arti. Dua *ping* serupa bisa menunjukkan dua HP membaca nilai yang sama. Nada konfirmasi baru berbunyi saat catatan benar-benar berubah. Beri respons yang berbeda ketika upaya kedua gagal. Tempelkan efek pada aksi visualnya.
- **SFX.** Buat daftar aksi beserta frame masuknya di timeline. Untuk tiap aksi, pilih bentuk gelombang, frekuensi atau urutan nada, durasi, dan volume. Beri awal dan akhir bunyi yang halus untuk mencegah klik. Contoh dari *Semantic Search*: saat bot terangkat, frekuensi *triangle* naik dari 150 ke 630 Hz selama 0,18 detik. Saat kartu hasil muncul di frame 606, mainkan nada MIDI 65, 69, dan 77 dengan jarak antarnada 0,078 detik. Untuk dua aksi yang menjalankan proses yang sama, ulangi motif bunyinya. [Resep bunyi per aksi](./arsip/semantic-search/kerja/score.py)
- Simpan **VO, BGM, dan SFX sebagai trek terpisah**. Pada review kedua, putar audio VO + BGM untuk menilai keseimbangan saat narator berbicara. Pada mix B7, versi yang disetujui menurunkan **hanya BGM sebesar 6 dB** dari mix awal. Gunakan hasil itu sebagai acuan kejernihan. Jika memakai trek yang sudah diturunkan, pertahankan gain tersebut.
- **Berkas audio.** Siapkan dua buffer stereo berisi hening di Python. Pada 48 kHz dan 30 fps, panjang masing-masing kanal adalah `jumlah_frame × 1600` sampel. Tempatkan tiap efek mulai dari sampel `frame_masuk × 1600` per kanal, lalu tulis `bgm.wav` dan `sfx.wav` sebagai WAV PCM. Dengan begitu kedua trek dimulai dari waktu nol dan bunyi jatuh pada frame yang ditandai di storyboard.
- **Mix dan pemeriksaan.** Ukur VO yang sudah dirapikan dan BGM dengan filter FFmpeg `loudnorm=print_format=json`. Baca `input_i` (LUFS) dan `input_tp` (dBTP). Sebagai titik awal, *Semantic Search* membidik VO −16,5 LUFS dengan puncak maksimal −2,6 dBTP, lalu mengatur BGM 16 LU di bawah level VO aktual. Gabungkan VO dan BGM dengan `amix=inputs=2:duration=first:normalize=0` menjadi `vo-dan-bgm.wav`. Putar SFX terpisah untuk review. Periksa durasi ketiga WAV, dengarkan hook, frasa terpelan, dan CTA, lalu ukur puncak mix. Acuan mix review episode ini di bawah −1 dBTP. Jika narasi baru terdengar berlapis setelah masuk mix, periksa VO secara terpisah dan pastikan mix memakai satu jalur VO. Setelah persetujuan kedua, masukkan trek SFX satu kali saat render final dan periksa kembali puncak serta kejernihan narasi pada MP4.

## 5. Storyboard

- Ambil batas adegan dari ucapan narator pada audio VO + BGM. Untuk setiap adegan, catat **waktu masuk–keluar, kutipan VO, pose atau gerakan, caption yang terlihat, dan titik masuk SFX**. Delapan adegan cukup untuk contoh B7; sesuaikan jumlahnya dengan perubahan yang benar-benar perlu terlihat.
- Gambarkan beberapa pose hook agar arah gerak dan timing lelucon bisa dinilai sebelum animasi dibuat. Untuk bagian penjelasan, perlihatkan kondisi sebelum, tindakan pemicu, dan hasil sesudahnya. Jika penonton harus membedakan dua pelaku atau dua jalur, pertahankan warna dan arahnya antarpanel.
- Gambar sprite dengan Python/Pillow di kanvas 216 × 384. Susun lembar storyboard dari pose sprite itu dan penanda timeline. Pakai kembali fungsi gambar, palet, dan koordinat yang sama saat menganimasikan panel yang sudah disetujui. [Contoh gambar sprite](./arsip/semantic-search/kerja/pixel_art.py) · [Contoh penyusunan panel](./arsip/semantic-search/kerja/board.py)
- Jika timing VO berubah saat review, perbarui audio VO + BGM, lalu sesuaikan caption, panel, dan efek yang terdampak. Jika hanya waktu efek yang berubah, perbarui trek SFX dan penandanya di storyboard.

## 6. Merakit semua menjadi satu video

- Setelah persetujuan kedua, rakit video di komputer lokal menggunakan audio VO + BGM dan storyboard yang telah disetujui. Animasikan gerakan antarpanel, pasang caption pada frasa yang diucapkan, lalu masukkan trek SFX sesuai penanda aksi di storyboard.
- Gambar satu frame untuk setiap indeks pada timeline. Gerakkan sprite melewati pose yang disetujui, bulatkan posisinya ke piksel utuh, lalu gambar caption maksimal dua baris dan sorot kata aktif. Contohnya, pada *Semantic Search*, bingkai hasil dan nada konfirmasi masuk bersama di frame 606 (20,20 detik). Tentukan frame aksi tiap episode dari rekamannya sendiri. Kirim urutan frame RGB ke FFmpeg lokal pada 30 fps dan simpan video bisu 216 × 384 secara lossless, misalnya dengan `libx264rgb -crf 0`. [Contoh animasi per frame](./arsip/semantic-search/kerja/animate.py)

Contoh perintah render lokal di bawah memakai tiga berkas dengan durasi dan waktu mulai yang sama. Jalankan dari folder kerja episode dan sesuaikan nama berkas. Input audio pertama adalah mix VO + BGM yang sudah disetujui. Input audio kedua adalah trek SFX penuh yang sudah diberi jeda sesuai timeline. Filter `amix` menjumlahkan kedua trek satu kali dan mempertahankan level mix review.

```sh
ffmpeg -i picture.mp4 -i vo-dan-bgm.wav -i sfx.wav -filter_complex "[0:v]scale=1080:1920:flags=neighbor:out_color_matrix=bt709,format=yuv420p,setsar=1[v];[1:a][2:a]amix=inputs=2:duration=first:normalize=0[a]" -map "[v]" -map "[a]" -c:v libx264 -preset fast -crf 16 -profile:v high -level:v 4.1 -colorspace bt709 -color_trc bt709 -color_primaries bt709 -r 30 -c:a aac -b:a 256k -ar 48000 -ac 2 -movflags +faststart final-cek.mp4
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,nb_frames,sample_rate,channels,start_time,duration -of json final-cek.mp4
```

- Pada MP4 hasil render, cocokkan jumlah frame video dengan timeline dan durasi kedua trek dengan akhir CTA. Periksa satu frame sebelum dan tepat pada aksi utama sambil mencocokkannya dengan kata serta bunyi penanda. Putar mix final untuk memeriksa apakah SFX menutupi narasi atau menimbulkan distorsi. Setelah lolos pemeriksaan, simpan MP4 dengan nama topik di `outputs/`.
- Render dan ekspor secara lokal sebagai **MP4 H.264, 1080 × 1920, 30 fps, audio AAC stereo 48 kHz**. Putar file hasil ekspor. Cek apakah gag terbaca dalam detik pertama, kata dan efek jatuh pada perubahan yang tepat, caption masuk area aman, musik memberi ruang untuk narasi, serta CTA dan suku kata terakhir selesai sebelum gambar berakhir.
- Ukur durasi MP4 hasil ekspor. Pada 30 fps, **750–900 frame** memenuhi batas 25–30 detik. Pastikan audio dan gambar berakhir bersama. Pada acuan 26,1 detik, keduanya berakhir di frame ke-783. Jika ekspor berada di luar batas, sesuaikan durasi dan periksa kembali sebelum menyerahkannya. Serahkan MP4 yang bisa diputar atau diunduh. Jika pratinjau di aplikasi sosial belum diperiksa, sebutkan saat menyerahkan hasil.

## 7. Siapkan deskripsi unggahan dan hashtag

Serahkan satu blok teks siap salin bersama MP4 final. Tulis caption unggahan dalam bahasa Inggris sederhana. Buka dengan pertanyaan atau lelucon yang terlihat di video, lalu jelaskan singkat apa yang akan dipahami penonton. Jika memakai CTA, selaraskan dengan pertanyaan penutup video. Taruh hashtag di baris terakhir dan pilih yang menggambarkan topik, contoh, atau gaya visual episode.

**Contoh unggahan untuk *High Score Sleepover***

> Where does your high score sleep when you close the game? 🎮 This game saves your name and score in a file. Next time you play, it uses your name to find your score. What should we open next?
>
> #Databases #GameDev #PixelArt #TechExplained

## Contoh tertulis untuk topik lain

### Ritsleting jaket — satu contoh dari hook sampai CTA

Dua baris gigi ritsleting mengatup dan membentuk senyum jahil. Bagaimana satu tarikan bisa menyatukan semua gigi itu?

**Contoh VO · 65 kata**

> Wait, did my jacket just grin at me? Watch the slider. Inside, two channels meet like a Y. Pull it up and the channels guide the two rows of teeth together. Each tooth slips between two on the other side. Pull it back down and a wedge pushes the rows apart. There goes the smile! What should we open next, a pen or a stapler?

**Rancangan storyboard.** Buka dengan senyum jaket dan satu bunyi *zip*. Saat narator menyebut “like a Y”, masuk ke penampang kepala ritsleting. Beri warna berbeda pada dua baris gigi supaya pertemuannya terbaca. Mainkan tiga klik pendek saat tiga gigi berturut-turut masuk ke celahnya. Balik arah gerak saat narator mengatakan “back down”, lalu kembali ke jaket tepat ketika senyumnya buyar. Tetapkan waktu potongan setelah take VO tersedia.

### Gema — biarkan bunyi memulai lelucon

Karakter pixel berteriak “Hello!” ke ujung aula kosong. “Hello!” terdengar lagi dan ia menoleh mencari orang lain. Narator bertanya, *“Who said that back?”* Kamera mengikuti satu denyut suara sampai ke dinding, lalu kembali ke telinga karakter. Ulangi teriakan yang sama dengan volume lebih pelan tepat saat denyut pantul tiba. Payoff-nya *“That was you!”* CTA-nya *“Where have you heard an echo?”*

### Antrean printer — tunjukkan akibat dari satu tindakan tambahan

Di detik pertama, tiga salinan gambar kucing yang sama meluncur dari printer dan menutupi muka pemiliknya. Narator bereaksi, *“I only drew one cat!”* Putar balik ke tiga klik tombol Print. Setiap klik menambahkan satu pekerjaan ke antrean. Saat printer menyelesaikan satu pekerjaan, satu kartu keluar dari antrean bersamaan dengan satu lembar kertas. Tiga klik bernada sama membantu penonton menghitung. Bunyi rol menandai setiap lembar yang keluar. Tutup dengan *“One drawing, three print jobs. Which button should we peek inside next?”*
