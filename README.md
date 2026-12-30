# Modul 4 — Modul dan Package Python

Project ini berisi contoh dan latihan untuk mempelajari **modul**, **package**, dan cara memakai library di Python. Modul bisa dibayangkan sebagai file berisi kumpulan fungsi yang dapat digunakan kembali di program lain.

## Materi yang dipelajari

- **Tipe data dasar**: integer, float, string, dan boolean.
- **Modul bawaan Python**: menggunakan `math` untuk perhitungan dan `datetime` untuk tanggal serta waktu.
- **Modul buatan sendiri**: memisahkan fungsi ke file lain, seperti fungsi kalkulator dalam `matematika.py`.
- **Alias modul**: memberi nama singkat pada modul, misalnya `import matematika as m`.
- **Package**: mengelompokkan modul dalam folder, seperti folder `my_package`.
- **Library tambahan**: menggunakan `requests` untuk mengirim permintaan ke situs web.

## Isi folder

| File atau folder | Kegunaan |
| --- | --- |
| `ContohTipeData.py` | Contoh beberapa tipe data dasar Python. |
| `ImportModul_BuiltIn.py` | Contoh penggunaan modul bawaan `math`. |
| `ImportModul_math.py` | Contoh beberapa fungsi dari modul `math`. |
| `PaketModulBawaan.py` | Contoh penggunaan `math` dan `datetime`. |
| `LatihanImportMath.py` | Latihan akar kuadrat, sinus, dan faktorial. |
| `LatihanImportDateTime.py` | Menampilkan tanggal/waktu dan menghitung selisih tanggal. |
| `matematika.py` | Modul buatan sendiri berisi fungsi tambah, kurang, kali, dan bagi. |
| `AliasingModul.py` | Contoh mengimpor `matematika` dengan alias `m`. |
| `main.py` | Program kalkulator sederhana yang menggunakan `matematika.py`. |
| `my_package/` | Contoh package yang berisi `modul1.py`. |
| `main_package.py` | Contoh mengimpor modul dari `my_package`. |
| `expl.py` | Contoh menghitung pendekatan akar kuadrat dengan metode Newton–Raphson. |
| `InstalPaketPIP.py` | Contoh request web menggunakan library `requests`. |
| `TestRequest.py` | Mengirim request ke API GitHub dan menampilkan status respons. |

## Persiapan

1. Pasang Python 3 jika belum terpasang.
2. Buka terminal atau Command Prompt pada folder project.
3. Untuk menjalankan contoh yang menggunakan `requests`, pasang library tersebut terlebih dahulu:

   ```bash
   python -m pip install requests
   ```

Contoh lainnya menggunakan modul bawaan Python dan tidak membutuhkan instalasi library tambahan.

## Menjalankan contoh

Jalankan file yang ingin dipelajari dengan perintah berikut:

```bash
python NamaFile.py
```

Contoh menjalankan kalkulator:

```bash
python main.py
```

Program kalkulator akan meminta pilihan operasi dan dua angka. Pilih `1` untuk tambah, `2` untuk kurang, `3` untuk kali, atau `4` untuk bagi.

Contoh menjalankan package:

```bash
python main_package.py
```

File latihan tanggal dan matematika meminta masukan melalui terminal. Pastikan memasukkan nilai yang sesuai, seperti tanggal yang benar atau angka yang dapat dihitung.

## Catatan

- Fungsi sinus pada modul `math` menggunakan satuan **radian**. Pada `LatihanImportMath.py`, nilai derajat diubah ke radian terlebih dahulu menggunakan `math.radians()`.
- `TestRequest.py` membutuhkan koneksi internet karena menghubungi API GitHub.
- `InstalPaketPIP.py` menghubungi situs web yang ditentukan di dalam file. Isi respons situs dapat berubah atau tidak tersedia.
- `ContohTipeData.py` hanya membuat variabel contoh, sehingga tidak menampilkan keluaran saat dijalankan.
