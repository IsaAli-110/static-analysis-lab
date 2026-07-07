
# Laporan Static Analysis
# HxD Portable Setup

---

# 1. Pendahuluan

Static Analysis merupakan metode analisis keamanan yang dilakukan dengan memeriksa karakteristik internal suatu file tanpa menjalankan program tersebut.

Pada analisis ini dilakukan pemeriksaan terhadap file executable:

```

hxdportablesetup.exe

```

Menggunakan tools:

- Detect It Easy (DIE)
- PEStudio

Tujuan analisis adalah mengetahui struktur Portable Executable (PE), informasi compiler, library yang digunakan, section, serta metadata file.

---

# 2. Informasi File

| Parameter | Detail |
|-|-|
| Nama File | hxdportablesetup.exe |
| Format | PE32 Executable |
| Platform | Windows |
| Analisis | Static Analysis |

---

# 3. Analisis Menggunakan Detect It Easy

Detect It Easy digunakan untuk melakukan identifikasi awal terhadap executable.

Informasi yang diperiksa:

- Jenis file
- Compiler
- Linker
- Bahasa pemrograman
- Signature

## Hasil Analisis

![DIE Overview](screenshots/overview%20DIE.png)


Berdasarkan hasil Detect It Easy, file dikenali sebagai executable Windows dengan format Portable Executable (PE32).

---

# 4. Analisis Menggunakan PEStudio

PEStudio digunakan untuk melakukan pemeriksaan lebih detail terhadap struktur internal executable.

---

## 4.1 Overview

Overview menampilkan informasi umum file seperti:

- Nama file
- Ukuran file
- Hash
- Metadata executable

![PEStudio Overview](screenshots/overview%20PEStudio.png)

---

# 4.2 Import Analysis

Import digunakan untuk mengetahui fungsi eksternal yang dipanggil oleh executable dari Windows API maupun library lainnya.

![PEStudio Imports](screenshots/pestudio-imports.png)


Hasil import menunjukkan beberapa fungsi yang digunakan oleh executable untuk menjalankan fitur program.

---

# 4.3 Libraries Analysis

Library analysis digunakan untuk mengetahui library eksternal yang digunakan.

![PEStudio Libraries](screenshots/pestudio-libraries.png)


Library yang ditemukan menunjukkan dependensi yang diperlukan agar executable dapat berjalan pada sistem Windows.

---

# 4.4 Section Analysis

Portable Executable memiliki beberapa bagian utama yang disebut section.

Contoh section:

- .text
- .data
- .rdata
- .rsrc

![PEStudio Sections](screenshots/pestudio-sections.png)


Section digunakan untuk menyimpan kode program, data, resource, dan informasi lainnya.

---

# 5. Kesimpulan

Berdasarkan hasil Static Analysis terhadap **hxdportablesetup.exe**, dapat disimpulkan bahwa:

1. File berhasil diidentifikasi sebagai Windows Portable Executable (PE32).
2. Detect It Easy berhasil memberikan informasi compiler dan karakteristik file.
3. PEStudio memberikan informasi mengenai:
   - Overview file
   - Import library
   - Libraries
   - Struktur section
4. Analisis dilakukan tanpa menjalankan file sehingga hanya berfokus pada struktur internal executable.

Static Analysis membantu memahami karakteristik sebuah program sebelum dilakukan pengujian lebih lanjut.

---
