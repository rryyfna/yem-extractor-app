<div align="center">

# YEM Extractor

Aplikasi Windows untuk mengambil sample dari pack Yamaha Expansion Manager dan file PPF.

Dibuat oleh rryy studios & Tuner Studio.

[**Pesan lewat WhatsApp: 0857-0465-1198**](https://wa.me/6285704651198?text=Halo%2C%20saya%20mau%20YEM%20Extractor)

[Fitur](#fitur) | [Cara pasang](#cara-pasang) | [Cara pakai](#cara-pakai) | [Tombol cepat](#tombol-cepat) | [Batasan](#batasan)

<img src="gambar/overview.png" alt="Jendela YEM Extractor: daftar pack di kiri, voice di tengah, peta zona, piano, daftar sample, dan waveform di kanan" width="900">

</div>

YEM Extractor membuka pack yang ada di Yamaha Expansion Manager, juga file `.ppf`. Isi pack dapat dilihat, didengarkan, lalu disimpan sebagai WAV, SFZ, atau SF2. Yamaha Expansion Manager sendiri tidak menyediakan menu untuk mengeluarkan sample yang sudah dimasukkan ke dalam pack.

## Fitur

### Melihat isi voice

Setiap voice menampilkan MSB, LSB, PC, dan daftar sample yang dipakainya. Untuk tiap sample terlihat letak tutsnya, rentang velocity, root note, dan bagian loop. Sample dapat didengarkan dengan mengklik tuts piano atau namanya di daftar.

<img src="gambar/voice.png" alt="Voice BRASS terbuka, bagian loop pada waveform berwarna biru" width="800">

### Menyimpan sample satuan

Tombol **Save WAV...** menyimpan sample yang sedang dipilih ke satu file WAV. Sample stereo disimpan dalam satu file, dan titik loop ikut tersimpan. Untuk mengambil beberapa sample sekaligus, gunakan tab **Samples**.

<img src="gambar/samples.png" alt="Tab Samples berisi daftar semua sample di dalam pack" width="800">

### Mengekspor voice

Satu voice dapat diekspor ke tiga format. Lebih dari satu format boleh dipilih.

| Format | Hasil |
|---|---|
| **WAV** | Semua sample dalam voice, beserta titik loop |
| **SFZ** | File instrumen untuk sampler, berisi susunan tuts, velocity, tuning, envelope, dan filter |
| **SF2** | Satu file SoundFont untuk setiap voice |

Jika **Name by note** dicentang, file diberi nama menurut voice dan nadanya, misalnya `Kendang_C2_v100.wav`. Jika tidak, nama asli dari pack yang dipakai.

### Mengekspor beberapa pack

Beberapa pack dapat dipilih dan diekspor bersamaan. Hasilnya disimpan dalam folder terpisah untuk setiap pack. Voice yang gagal diekspor akan dilaporkan setelah proses selesai.

<img src="gambar/packs.png" alt="Tiga pack dipilih, tombol di kanan bawah bertuliskan Export 3 packs" width="800">

### Mencari di semua pack

Kolom **Search all packs** mencari nama voice dan sample di seluruh pack. Klik hasil pencarian untuk membukanya.

<img src="gambar/search.png" alt="Hasil pencarian kata rhythm menampilkan lima voice" width="800">

### Menyimpan style, song, multi pad, dan registration

File tersebut tersedia di tab **Other files** jika ada di dalam pack, dan disimpan tanpa perubahan.

## Cara pasang

1. Hubungi kami lewat [WhatsApp](https://wa.me/6285704651198?text=Halo%2C%20saya%20mau%20YEM%20Extractor) untuk mendapatkan file `YEMExtractor-Setup`.
2. Jalankan file tersebut, lalu buka YEM Extractor dari Start Menu.
3. Pada jendela aktivasi, klik **Copy** dan kirim kodenya ke WhatsApp kami.
4. Tempel serial yang Anda terima, lalu klik **AKTIVASI**.

<img src="gambar/activation.png" alt="Jendela aktivasi berisi kode komputer, tombol Copy, dan kolom serial key" width="480">

Aktivasi hanya dilakukan sekali dan tidak memerlukan internet. Satu serial berlaku untuk satu komputer.

## Cara pakai

1. Buka YEM Extractor. Pack dari Yamaha Expansion Manager akan muncul di kolom kiri.
2. Untuk membuka file PPF, klik **Open PPF** atau seret file ke jendela aplikasi.
3. Pilih pack, lalu pilih voice di kolom tengah.
4. Klik tuts atau nama sample untuk mendengarkannya. Centang **Play on select** agar sample langsung diputar saat dipilih.
5. Klik **Save WAV...** untuk menyimpan satu sample, atau pilih format lalu klik **Export** untuk menyimpan seluruh voice.

Tahan Ctrl sambil mengklik untuk memilih beberapa voice atau pack.

## Tombol cepat

| Tombol | Fungsi |
|---|---|
| Spasi | Memutar sample |
| Escape | Menghentikan suara |
| Ctrl+O | Membuka file PPF |
| Ctrl+S | Menyimpan sample yang dipilih |
| Ctrl+E | Mengekspor |
| Ctrl+F | Mencari di pack yang sedang dibuka |
| Ctrl+Shift+F | Mencari di semua pack |
| F5 | Memuat ulang daftar pack |

## Batasan

- Pack `.cpf` yang terenkripsi dan sample terkompresi dari pack resmi Yamaha tidak dapat dibuka.
- File `.ppi` perlu diubah ke PPF terlebih dahulu.
- Suara SFZ dan SF2 tidak persis sama dengan suara di keyboard, karena envelope dan filter hanya berupa pendekatan. Envelope voice Legacy dan S.Art tidak ikut diekspor.
- Voice yang terlalu besar mungkin tidak dapat disimpan sebagai SF2. Gunakan SFZ untuk voice tersebut.
- Aplikasi ini baru tersedia untuk Windows. Versi Mac sedang disiapkan.

## Kontak

Pemesanan dan pertanyaan: WhatsApp [0857-0465-1198](https://wa.me/6285704651198?text=Halo%2C%20saya%20mau%20tanya%20soal%20YEM%20Extractor)
