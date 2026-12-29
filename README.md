# Modul 8: Enkapsulasi dalam Python

Project ini berisi contoh dan latihan tentang **enkapsulasi**, salah satu konsep dalam pemrograman berorientasi objek (OOP). Materi disusun untuk membantu pemula memahami cara mengatur data di dalam sebuah class dan mengontrol bagaimana data tersebut dibaca atau diubah.

## Apa yang akan dipelajari?

- Membuat class dan objek.
- Mengenali atribut publik, atribut dengan awalan `_`, dan atribut dengan awalan `__`.
- Menggunakan `@property` dan setter untuk membaca atau mengubah data dengan aturan tertentu.
- Memvalidasi data, misalnya memastikan nilai berada di antara 0 dan 100.
- Menerapkan enkapsulasi pada contoh mahasiswa, nomor telepon, dan rekening bank.
- Melihat hubungan enkapsulasi dengan pewarisan class.

> **Catatan:** Di Python, awalan `_` dan `__` bukan pengunci keamanan yang mutlak. Awalan tersebut memberi petunjuk tentang cara atribut sebaiknya digunakan. Atribut `__nama` diubah namanya oleh Python secara internal (disebut *name mangling*).

## Daftar berkas

| Berkas | Isi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut publik dan atribut berawalan `_`. |
| `AccessModifiers.py` | Perbandingan atribut publik, `_protected`, dan `__private`. |
| `SingleDoubleUnderscore.py` | Contoh akses atribut berawalan satu dan dua garis bawah. |
| `PropertyDecorators.py` | Contoh `@property` dan validasi nilai mahasiswa. |
| `LatihanAccessModifiers.py` | Program interaktif rekening bank dengan deposit dan penarikan. |
| `StudiKasusEnkapsulasi.py` | Validasi nomor telepon dengan property dan setter. |
| `TugasAccessModifiers.py` | Contoh class mahasiswa, pewarisan, dan penggantian method (*overriding*). |

## Persiapan

1. Pasang Python 3 jika belum tersedia.
2. Buka terminal atau PowerShell di folder project ini.
3. Periksa Python sudah bisa digunakan:

   ```text
   python --version
   ```

Jika perintah `python` tidak dikenali di Windows, coba:

```text
py --version
```

Project ini tidak memerlukan instalasi paket tambahan.

## Menjalankan contoh

Jalankan berkas dengan perintah `python`, diikuti nama berkas. Contohnya:

```text
python .\KonsepEnkapsulasi.py
```

Untuk contoh yang meminta masukan, jalankan salah satu berkas berikut dan ikuti petunjuk di terminal:

```text
python .\LatihanAccessModifiers.py
python .\TugasAccessModifiers.py
```

Jika perintah `python` tidak tersedia, gunakan `py` sebagai gantinya, misalnya:

```text
py .\KonsepEnkapsulasi.py
```

## Istilah penting

- **Class** adalah cetak biru untuk membuat objek.
- **Objek** adalah sesuatu yang dibuat dari class.
- **Atribut** adalah data yang disimpan pada objek.
- **Enkapsulasi** mengatur akses ke data dan cara data tersebut diubah.
- **Getter** menyediakan cara untuk membaca data.
- **Setter** menyediakan cara untuk mengubah data, biasanya sambil memeriksa apakah nilai baru valid.
- **Validasi** adalah pemeriksaan untuk memastikan data mengikuti aturan yang ditentukan.

Pada contoh `PropertyDecorators.py`, misalnya, nilai dibatasi dari 0 sampai 100. Jika nilai di luar batas diberikan melalui setter, program menampilkan kesalahan `ValueError`.
