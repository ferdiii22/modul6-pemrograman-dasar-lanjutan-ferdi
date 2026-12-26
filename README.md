# Modul 6 - Pendekatan Pemrograman dan Pemrograman Berorientasi Objek

Repository ini berisi contoh program untuk materi Modul 6 mata kuliah Pemrograman Dasar Lanjutan. Materi ini memperkenalkan tiga cara menyusun program di Python serta konsep dasar Pemrograman Berorientasi Objek (OOP).

Materi disusun agar mudah dipahami oleh pemula. Jangan khawatir jika istilahnya baru: jalankan contoh satu per satu, lalu coba ubah nilai atau teks di dalam kode.

## Isi Materi

Modul ini membahas:

- pemrograman prosedural;
- pemrograman fungsional;
- pemrograman berorientasi objek (OOP);
- fungsi dan nilai kembalian;
- class dan objek;
- constructor `__init__()`;
- atribut instance dan atribut kelas;
- method;
- contoh penerapan atribut kelas dan method pada data karyawan.

## Struktur File

| File | Materi |
| --- | --- |
| `Prosedural.py` | Contoh penyelesaian masalah dengan prosedur/fungsi dan input pengguna |
| `Fungsional.py` | Contoh pembagian tugas melalui fungsi yang menerima dan mengembalikan nilai |
| `OOP.py` | Contoh class, objek, atribut, constructor, dan method |
| `ProgramManajemenKaryawan.py` | Contoh studi kasus OOP untuk menghitung total gaji karyawan |

## Persiapan

Pastikan Python 3 sudah terpasang. Untuk mengecek:

```bash
python --version
```

Buka folder ini melalui terminal atau VS Code.

## Cara Menjalankan

Contoh menjalankan file dari terminal:

```bash
python Prosedural.py
```

Ganti nama file untuk menjalankan contoh lain:

```bash
python Fungsional.py
python OOP.py
python ProgramManajemenKaryawan.py
```

Beberapa file meminta input. Ketik nilai yang diminta lalu tekan **Enter**.

## 1. Pemrograman Prosedural

Pemrograman prosedural menyusun program dari langkah-langkah atau prosedur. Di Python, prosedur dapat dibuat menggunakan fungsi.

Contoh pada `Prosedural.py`:

```python
def hitung_luas():
    alas = float(input("Masukkan alas: "))
    tinggi = float(input("Masukkan tinggi: "))
    print("Luas =", 0.5 * alas * tinggi)

hitung_luas()
```

Pada contoh di atas, `hitung_luas()` melakukan beberapa pekerjaan sekaligus:

1. meminta input alas;
2. meminta input tinggi;
3. menghitung luas;
4. menampilkan hasil.

Fungsi dapat dipanggil beberapa kali. Karena itu, fungsi ini dipanggil dua kali pada contoh Modul 6.

**Masalah sederhana yang diselesaikan:** menghitung luas segitiga.

**Catatan penting:** hasil luas pada contoh ini langsung dicetak di dalam fungsi, bukan dikembalikan ke pemanggil.

## 2. Pemrograman Fungsional

Istilah pemrograman fungsional di modul ini digunakan untuk menunjukkan pembagian tugas yang lebih jelas melalui fungsi-fungsi kecil.

Contoh pada `Fungsional.py` membagi pekerjaan menjadi:

- fungsi untuk menerima input;
- fungsi untuk menghitung luas.

```python
def input_alas_dan_tinggi():
    alas = float(input("Masukkan alas: "))
    tinggi = float(input("Masukkan tinggi: "))
    return alas, tinggi

def hitung_luas(alas, tinggi):
    return 0.5 * alas * tinggi
```

### Nilai kembalian `return`

`return` mengirim hasil dari fungsi kembali ke bagian program yang memanggilnya.

Contoh:

```python
alas, tinggi = input_alas_dan_tinggi()
luas = hitung_luas(alas, tinggi)
print(luas)
```

Fungsi `input_alas_dan_tinggi()` mengembalikan dua nilai, yaitu alas dan tinggi. Kedua nilai tersebut ditangkap oleh variabel `alas, tinggi`.

Fungsi `hitung_luas(alas, tinggi)` hanya menerima dua nilai, menghitung luas, lalu mengembalikan hasilnya.

Keunggulan pendekatan ini adalah bagian program dapat dipisahkan berdasarkan tugasnya. `hitung_luas()` juga dapat dipakai ulang tanpa perlu meminta input.

## 3. Pemrograman Berorientasi Objek (OOP)

OOP membentuk program dari objek. Objek dibuat berdasarkan cetakan yang disebut **class**.

Contoh pada `OOP.py`:

```python
class Segitiga:
    def __init__(self, alas, tinggi):
        self.alas = alas
        self.tinggi = tinggi

    def get_luas(self):
        return 0.5 * self.alas * self.tinggi
```

Membuat objek:

```python
segitiga1 = Segitiga(5, 10)
segitiga2 = Segitiga(10, 10)
```

Menggunakan method objek:

```python
print(segitiga1.get_luas())
print(segitiga2.get_luas())
```

### Istilah dasar OOP

| Istilah | Penjelasan sederhana |
| --- | --- |
| Class | Cetakan atau rancangan suatu jenis objek |
| Objek | Bentuk nyata yang dibuat dari class |
| Atribut | Data milik objek atau class |
| Method | Fungsi yang berada di dalam class |
| Constructor | Method khusus `__init__()` yang dijalankan saat objek dibuat |
| `self` | Cara objek merujuk pada dirinya sendiri |

### Contoh alur `Segitiga`

Saat baris berikut dijalankan:

```python
segitiga1 = Segitiga(5, 10)
```

Python:

1. membuat objek baru berdasarkan class `Segitiga`;
2. memanggil `__init__()`;
3. menyimpan `5` ke `self.alas`;
4. menyimpan `10` ke `self.tinggi`.

Jadi, `segitiga1.alas` bernilai `5` dan `segitiga1.tinggi` bernilai `10`.

## 4. Studi Kasus Manajemen Karyawan

File `ProgramManajemenKaryawan.py` merupakan contoh OOP yang sedikit lebih lengkap.

### Atribut kelas

```python
class Karyawan:
    bonus_tahunan = 1000000
```

`bonus_tahunan` adalah atribut kelas. Nilai ini milik class dan dapat diakses melalui class atau objek:

```python
Karyawan.bonus_tahunan
```

### Atribut instance

Pada constructor:

```python
def __init__(self, nama, jabatan, gaji):
    self.nama = nama
    self.jabatan = jabatan
    self.gaji = gaji
```

`nama`, `jabatan`, dan `gaji` adalah atribut instance. Setiap objek karyawan dapat memiliki nilai yang berbeda.

Contoh:

```python
karyawan1 = Karyawan("Andi", "Staff", 3000000)
karyawan2 = Karyawan("Budi", "Manager", 5000000)
```

Walaupun berasal dari class yang sama, kedua objek memiliki nama dan gaji masing-masing.

### Method `total_gaji()`

```python
def total_gaji(self, performa_baik):
    if performa_baik:
        return self.gaji + Karyawan.bonus_tahunan
    else:
        return self.gaji
```

Jika performa dianggap baik, gaji pokok ditambah bonus tahunan. Jika tidak baik, gaji yang dikembalikan adalah gaji pokok.

Program meminta data dua karyawan dan performanya:

- ketik `yes` untuk performa baik;
- ketik `no` untuk performa tidak baik.

Karena baris input performa membandingkan teks dengan `'yes'`, huruf besar maupun kecil dapat diterima berkat `.lower()`.

## Perbandingan Singkat

| Pendekatan | Cara berpikir |
| --- | --- |
| Prosedural | Program disusun dari langkah-langkah/prosedur |
| Fungsional | Program dibagi menjadi fungsi kecil dengan input dan hasil yang jelas |
| OOP | Program dibentuk dari class dan objek yang menyimpan data serta perilaku |

Ketiga pendekatan dapat dipakai untuk menyelesaikan masalah yang sama. Pilihannya bergantung pada ukuran program, kebutuhan, dan cara penyelesaian yang dipilih.

## Latihan yang Disarankan

1. Jalankan `Prosedural.py`, lalu ubah nilai input.
2. Jalankan `Fungsional.py` dan identifikasi pembagian antara fungsi input dan fungsi hitung.
3. Pada `OOP.py`, buat objek segitiga ketiga.
4. Tambahkan method baru pada class `Segitiga`, misalnya `get_keliling()` jika sudah mengetahui rumusnya.
5. Pada `ProgramManajemenKaryawan.py`, coba tambah atribut baru seperti `departemen`.
6. Ganti bonus tahunan pada atribut kelas dan lihat pengaruhnya pada semua objek karyawan.

## Hal yang Perlu Diingat

- `def` digunakan untuk membuat fungsi.
- `return` mengembalikan hasil dari fungsi.
- `class` digunakan untuk membuat cetakan objek.
- `__init__()` dijalankan saat objek dibuat.
- `self` menunjukkan bahwa atribut atau method digunakan oleh objek saat ini.
- Atribut instance milik setiap objek.
- Atribut kelas umumnya dibagikan oleh seluruh objek dari class yang sama.

## Lisensi

Repository ini digunakan untuk tujuan pembelajaran. Gunakan dan kembangkan kembali dengan tetap menyertakan sumber materi praktikum yang diberikan dosen.
