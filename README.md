# Pilih Yang Mana?

Life simulation sederhana. Kamu lahir, memilih satu dari dua ikhtiar di tiap tahap hidup, menerima takdir yang datang tanpa diminta, lalu wafat. Saat itulah kamu ditanya: untuk apa umur, ilmu, harta, dan tubuhmu dipakai.

Panjang umur bukan ukuran. Penjahat bisa berumur panjang dan pahlawan bisa wafat muda, tapi catatan hati mereka berbeda.

## Cara main

Buka `index.html` di browser. Tidak perlu build, server, atau koneksi internet (selain font Google, yang punya cadangan font sistem).

- Pilih dengan klik, atau tekan tombol `1` / `2`.
- Kartu bertanda **Takdir** tidak punya pilihan. Kamu hanya menekan *Terima*.
- Kartu bertanda **Ikhtiar** punya dua opsi. Pilihanmu mengubah bar dan bisa membuka cabang baru.
- Setelah wafat, tekan *Hidup lagi*. Tiap hidup tercatat sebagai satu titik di grafik umur melawan karma (disimpan di browser).

## Cara kerjanya

| Konsep | Isi |
|---|---|
| **Takdir** | Ditulis saat lahir: ajal (6–95 tahun), jodoh (usia 19–35, atau tidak di dunia), wafatnya orang tua, keluarga asal, bekal akal dan badan. Selama hidup datang juga kabar acak (18 pasang nikmat dan ujian) yang hanya bisa diterima. |
| **Ikhtiar** | Dua pilihan per tahap, dari sekitar 65 kartu. Jejak yang dinyalakan satu pilihan membuka kartu lain (dompet yang diambil saat kecil, ajakan mencopet saat remaja, dan seterusnya). |
| **Titipan** | Tiga bar: fisik, harta, ilmu. Naik dan turun oleh ikhtiar dan takdir. |
| **Hati** | Karma tersembunyi. Selama hidup hanya terasa sebagai kata (lapang, tenang, biasa saja, gelisah, keras) dan bekerja sebagai hoki: peluang takdir berupa nikmat = 50% + 40% × tanh(karma ÷ 30). Angkanya baru dibuka saat mati. |
| **Doa** | Kartu doa membuat takdir berikutnya lebih mungkin nikmat, dan kalau tetap ujian, dampaknya separuh. Tidak mengubah ajal. |
| **Berkah umur** | Pilihan yang menyambung silaturahmi memperkecil langkah usia, jadi ada lebih banyak pilihan di umur yang sama. Ajal tetap. |
| **Hisab** | Saat mati kamu ditanya empat hal: umur, ilmu, harta (dari mana dan ke mana), dan tubuh. Yang dihitung bukan banyaknya, tapi untuk apa dipakai. |

Tidak ada jalur dari keadaan (kuat, kaya, berilmu) menuju kematian. Ajal tetap datang di usia yang tertulis.

## Dasar

Kerangkanya mengikuti hadis empat pertanyaan:

> “Tidak akan bergeser kaki seorang hamba pada hari kiamat sampai ia ditanya tentang umurnya, untuk apa ia habiskan; tentang ilmunya, untuk apa ia amalkan; tentang hartanya, dari mana ia dapatkan dan ke mana ia belanjakan; dan tentang tubuhnya, untuk apa ia gunakan.” (HR. At-Tirmidzi)

Dua mekanik lain berpijak pada hadis tentang doa yang menolak qadar (HR. At-Tirmidzi) dan silaturahmi yang memanjangkan umur (HR. Bukhari dan Muslim).

> Ini simulasi yang menyederhanakan, bukan fatwa dan bukan penilaian yang sebenarnya. Karma dan hisab di sini hanya angka permainan tentang manfaat bagi sesama. Untuk urusan akidah, rujuklah guru yang kamu percaya.

## Isi repo

Seluruh game ada di satu file, `index.html` (HTML, CSS, dan JavaScript tanpa dependensi). Data kartu ada di array `CARDS`, kabar takdir di `FATE`, dan logika di fungsi `newLife`, `nextCard`, `choose`, dan `die`.

Menambah kartu: tambahkan satu baris di `CARDS`.

```js
{id:'contoh',n:'Judul kartu',a:[20,60],q:'Pertanyaan yang tampil.',
 o:[{t:'Pilihan A',k:3,h:-5,r:'Hasil yang tampil sesudahnya.'},
    {t:'Pilihan B',h:5,r:'...'}]}
```

`a` = rentang usia, `k` = karma, `s`/`h`/`i` = fisik/harta/ilmu, `j` = jariyah, `need`/`not` = jejak yang disyaratkan atau dilarang, `set`/`del` = jejak yang dinyalakan atau dihapus, `am` = ilmu dibagikan, `sil` = silaturahmi, `doa` = berdoa.
