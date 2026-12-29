# Modul 14: Class Method dan Static Method

Folder ini berisi contoh program Python untuk mempelajari dua jenis method pada class: `@classmethod` dan `@staticmethod`. Materi ini juga membandingkan keduanya dengan method biasa.

## Apa yang Dipelajari?

Dalam Python, **class** adalah cetak biru untuk membuat objek. Method adalah fungsi yang ditulis di dalam class.

- **Method biasa** menerima `self`, yaitu objek yang sedang digunakan. Method ini dapat membaca atau mengubah data milik objek tersebut.
- **Class method** ditandai dengan `@classmethod` dan menerima `cls`, yaitu class itu sendiri. Method ini cocok untuk membaca atau mengubah data yang dipakai bersama oleh class.
- **Static method** ditandai dengan `@staticmethod`. Method ini tidak menerima `self` atau `cls` secara otomatis. Biasanya ia dipakai untuk fungsi bantuan yang berkaitan dengan class, tetapi tidak perlu mengakses data objek atau class.

Contoh bentuk sederhananya:

```python
class Contoh:
    jumlah = 0

    def method_biasa(self):
        return "Method ini bekerja dengan objek"

    @classmethod
    def method_class(cls):
        return cls.jumlah

    @staticmethod
    def method_static(angka):
        return angka * 2
```

Ingat: `self` merujuk ke objek, sedangkan `cls` merujuk ke class.

## Daftar File

| File | Isi |
| --- | --- |
| `ClassMethod.py` | Menghitung jumlah objek `Person` yang dibuat menggunakan data milik class. |
| `CLS_PenggantiSelf.py` | Mengubah data class dan membuat objek melalui class method. |
| `StaticMethod.py` | Contoh operasi penjumlahan yang tidak memerlukan data objek atau class. |
| `PerbedaanStaticMethod_MetodeBiasa.py` | Membandingkan method biasa yang memakai `self` dengan static method. |
| `ClassmethodVSStaticmethod.py` | Melihat class method dan static method berdampingan. |
| `Case_StaticMethod.py` | Memeriksa tahun kabisat dan jumlah hari dalam bulan menggunakan `DateUtils`. |
| `Latihan.py` | Menghitung luas dan keliling beberapa bentuk; menggunakan class method untuk melihat dan mengatur ulang jumlah perhitungan. Program ini meminta input. |
| `StudiKasus.py` | Mengubah konfigurasi bersama seperti mode debug dan tingkat log menggunakan class method. |
| `Tugas.py` | Contoh sederhana perpustakaan dengan validasi ISBN, pencarian, serta daftar buku. |
| `TUGAS2.py` | Versi interaktif contoh perpustakaan dengan menu tambah, cari, tampilkan buku, dan keluar. |

Pada contoh perpustakaan, ISBN diperiksa apakah terdiri dari 13 angka. Pemeriksaan sederhana ini belum memeriksa digit checksum ISBN-13.

## Persiapan dan Cara Menjalankan

Pastikan Python sudah terpasang. Periksa melalui terminal:

```powershell
python --version
```

Masuk ke folder `Modul14_Raihan`, lalu jalankan file yang ingin dipelajari:

```powershell
python ClassMethod.py
```

Ganti `ClassMethod.py` dengan nama file lain, misalnya:

```powershell
python Case_StaticMethod.py
python TUGAS2.py
```

File `Latihan.py` dan `TUGAS2.py` meminta input. Jalankan program melalui terminal agar kamu bisa mengetik pilihan atau nilai saat diminta. Program-program dalam folder ini menggunakan fitur bawaan Python dan tidak memerlukan paket tambahan.

## Saran Belajar

1. Mulai dari `PerbedaanStaticMethod_MetodeBiasa.py` untuk memahami `self`.
2. Baca `ClassMethod.py` dan `CLS_PenggantiSelf.py` untuk melihat penggunaan `cls`.
3. Bandingkan dengan `StaticMethod.py`.
4. Coba jalankan `Case_StaticMethod.py`, `Latihan.py`, lalu `TUGAS2.py`.
5. Ubah nilai atau pilihan input, kemudian amati hasilnya.

Jangan khawatir jika awalnya `self`, `cls`, dan dekorator terasa membingungkan. Fokus dulu pada pertanyaan: method ini bekerja dengan **objek**, **class**, atau **tidak memerlukan keduanya**?
