# 2CC-Mart

Program simulasi antrean pelanggan dan transaksi sederhana di minimarket berbasis terminal. Proyek ini dibuat sebagai tugas besar mata kuliah **Struktur Data dan Algoritma**.

## Fitur

- Menambahkan pelanggan dan membuat keranjang belanja.
- Menampilkan barang yang tersedia di etalase.
- Menambah, mengubah jumlah, dan mengembalikan barang dari keranjang.
- Menampilkan antrean pada tiga kasir.
- Menampilkan rekomendasi kasir berdasarkan jumlah barang dalam antrean.
- Menyelesaikan transaksi, membatalkan pelanggan, atau mengembalikan pelanggan ke proses belanja.
- Membaca daftar barang, harga, dan stok dari `barang.txt`.

## Teknologi

- Bahasa C
- Terminal Windows (menggunakan `conio.h`, `windows.h`, dan perintah `cls`)
- Struktur data linked list untuk pelanggan dan keranjang belanja

## Menjalankan Program

Program ini ditujukan untuk Windows. Pastikan compiler C seperti GCC MinGW sudah terpasang dan tersedia pada `PATH`.

1. Clone repository dan buka folder proyek:

   ```bash
   git clone https://github.com/KeanuRayhan/TuBesSDA_AntrianMinimarket.git
   cd TuBesSDA_AntrianMinimarket
   ```

2. Kompilasi program:

   ```bash
   gcc Mainkasir.c -o Mainkasir.exe
   ```

   `Mainkasir.c` sudah menyertakan `Bodykasir.c` dan `display.c`, jadi cukup kompilasi file utama tersebut.

3. Jalankan dari folder proyek agar program dapat menemukan `barang.txt`:

   ```bash
   .\Mainkasir.exe
   ```

## Alur Penggunaan

1. Pilih **Masuk** dari menu awal.
2. Tambahkan pelanggan. Program akan memberikan kode pelanggan otomatis.
3. Tambahkan barang ke keranjang, lalu atur atau kembalikan barang bila perlu.
4. Pilih **Selesai belanja** dan tentukan kasir.
5. Dari menu aktivitas pelanggan, selesaikan transaksi atau pilih tindakan lain yang tersedia.

Pilih **Aturan** dari menu awal untuk melihat aturan antrean yang ditampilkan program.

## Data Barang

Daftar barang berada di `barang.txt`. Setiap baris menggunakan format berikut:

```text
nama_barang;harga;stok
```

Contoh:

```text
Sabun;20000;3
```

Nama barang yang dimasukkan saat berbelanja harus cocok dengan daftar yang dikenal program. Nama seperti `Gula_pasir` menggunakan garis bawah.

## Catatan

- Data pelanggan dan keranjang hanya disimpan selama program berjalan; transaksi tidak disimpan ke file.
- Harga dan stok ditampilkan dari file inventaris. Program saat ini berfokus pada simulasi antrean dan keranjang, bukan penghitungan total pembayaran atau pembaruan stok.
- `Mainkasir.exe` yang tersedia di repository dapat dijalankan langsung pada Windows yang kompatibel; kompilasi ulang jika ingin membuat executable dari kode sumber.

## Berkas Proyek

| Berkas | Keterangan |
| --- | --- |
| `Mainkasir.c` | Program utama dan alur menu |
| `Bodykasir.c` | Operasi struktur data pelanggan, antrean, dan barang |
| `Spkasir.h` | Deklarasi struktur data dan fungsi |
| `display.c` | Tampilan menu dan pesan terminal |
| `barang.txt` | Data inventaris barang |
| `Mainkasir.exe` | Executable Windows yang disertakan |

## Kontributor

- Alisha Nara Chandrakirana
- Keanu Rayhan Harits
- Niqa Nabila Nur Ihsani
