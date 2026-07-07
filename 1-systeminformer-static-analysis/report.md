# Laporan Analisis Statis — System Informer Setup

# 1. Pendahuluan

Static Analysis merupakan teknik analisis terhadap suatu file executable tanpa menjalankan program tersebut. Teknik ini digunakan untuk memperoleh informasi mengenai struktur Portable Executable (PE), compiler, linker, metadata, resource, digital signature, serta karakteristik lain yang terdapat di dalam file.

Pada praktikum ini dilakukan analisis terhadap executable **systeminformer-3.2.25011-release-setup.exe** menggunakan dua tools analisis statis, yaitu **Detect It Easy (DIE)** dan **PEStudio**. Penggunaan kedua tools tersebut bertujuan untuk memperoleh informasi yang lebih lengkap mengenai struktur internal executable.

---

# 2. Tujuan

Tujuan dari analisis statis ini adalah:

- Mengidentifikasi format Portable Executable (PE).
- Mengetahui compiler dan linker yang digunakan.
- Mengidentifikasi bahasa pemrograman.
- Mengetahui Development Environment.
- Memeriksa Digital Signature.
- Mengidentifikasi resource yang terdapat pada executable.
- Mengidentifikasi overlay.
- Menganalisis nilai entropy.
- Mengidentifikasi metadata file.
- Menganalisis struktur section.
- Mengidentifikasi library dan imported functions.
- Mendokumentasikan seluruh hasil analisis.

---

# 3. Lingkungan Analisis

| Komponen | Keterangan |
|----------|------------|
| Sistem Operasi | Windows 11 |
| Metode | Static Analysis |
| Tools | Detect It Easy (DIE), PEStudio |
| Target File | systeminformer-3.2.25011-release-setup.exe |

---

# 4. Informasi Binary

## Hasil Analisis Detect It Easy (DIE)

Berikut merupakan hasil identifikasi executable menggunakan Detect It Easy (DIE).

![Detect It Easy](screenshots/die-overview.png)

| Informasi | Hasil |
|-----------|-------|
| Format Executable | PE32 |
| Target Operating System | Windows 7 |
| Arsitektur | 32-bit GUI |
| Compiler | Microsoft Visual C/C++ 19.41 |
| Linker | Microsoft Linker 14.41 |
| Bahasa | C |
| IDE | Microsoft Visual Studio 2022 (17.11) |
| Digital Signature | Windows Authenticode 2.0 (PKCS#7) |
| Resource | ZIP |
| Overlay | Binary (Store) |
| Heuristic | High Entropy pada Section #5 (.rsrc) |

---

## Hasil Analisis PEStudio

Berikut merupakan informasi metadata executable berdasarkan hasil analisis menggunakan PEStudio.

![PEStudio Overview](screenshots/pestudio-overview.png)

| Informasi | Hasil |
|-----------|-------|
| Nama File | systeminformer-3.2.25011-release-setup.exe |
| Ukuran File | 23.750.192 bytes |
| Entropy | 7.991 |
| Versi | 3.2.25011.2103 |
| Deskripsi | System Informer - Setup |
| SHA-256 | 7612D5E44A5A392AB9F0D1B5B8A79BDA3CDBE19848E8EE9EC23909AAF3DAAD45 |
| Entry Point | 0x000020A40 (.text) |
| Linker Signature | Microsoft Linker 14.42 |

---

# 5. Analisis Compiler

Detect It Easy mengidentifikasi bahwa executable dikompilasi menggunakan **Microsoft Visual C/C++ versi 19.41**. Compiler tersebut merupakan bagian dari toolchain **Microsoft Visual Studio 2022**.

Hal ini menunjukkan bahwa executable dibangun menggunakan lingkungan pengembangan modern yang umum digunakan untuk pengembangan aplikasi Windows.

---

# 6. Analisis Linker

Executable menggunakan **Microsoft Linker**.

Detect It Easy mengidentifikasi linker versi **14.41**, sedangkan PEStudio membaca **Microsoft Linker 14.42**. Perbedaan kecil tersebut dapat terjadi karena metode identifikasi yang digunakan oleh masing-masing tools.

Kedua hasil tersebut tetap menunjukkan bahwa executable berasal dari toolchain Microsoft Visual Studio.

---

# 7. Analisis Bahasa Pemrograman

Detect It Easy mengidentifikasi bahasa pemrograman yang digunakan adalah **C**.

Bahasa C merupakan bahasa yang banyak digunakan untuk pengembangan aplikasi sistem karena memiliki performa tinggi dan mampu berinteraksi langsung dengan Windows API.

---

# 8. Analisis Digital Signature

Executable memiliki **Windows Authenticode 2.0 (PKCS#7)**.

Keberadaan Digital Signature menunjukkan bahwa executable telah ditandatangani secara digital oleh penerbit sehingga integritas file dapat diverifikasi dan membantu memastikan bahwa file tidak mengalami perubahan setelah proses distribusi.

---

# 9. Analisis Resource

Detect It Easy mengidentifikasi adanya resource bertipe **ZIP (Store)**.

Resource tersebut menunjukkan bahwa installer menyimpan file instalasi dalam bentuk terkompresi. Karakteristik seperti ini umum ditemukan pada installer aplikasi Windows.

---

# 10. Analisis Overlay

Detect It Easy mendeteksi adanya **Binary (Store)** pada bagian overlay.

Overlay merupakan data tambahan yang berada setelah struktur Portable Executable. Pada installer Windows kondisi ini merupakan hal yang normal karena biasanya digunakan untuk menyimpan data instalasi.

Berdasarkan hasil analisis, tidak ditemukan indikasi bahwa overlay digunakan sebagai teknik penyembunyian kode berbahaya.

---

# 11. Analisis Entropy

Detect It Easy memberikan heuristic:

> Generic Section #5 (.rsrc) compressed + High Entropy

Sedangkan PEStudio menunjukkan nilai entropy file sebesar **7.991**.

Nilai entropy yang tinggi menunjukkan bahwa sebagian data di dalam executable telah dikompresi. Pada installer aplikasi Windows kondisi tersebut merupakan karakteristik yang umum sehingga tidak dapat langsung dianggap sebagai indikator malware.

---

# 12. Analisis Metadata

PEStudio memberikan metadata tambahan mengenai executable.

![PEStudio Overview](screenshots/pestudio-overview.png)

| Metadata | Nilai |
|----------|-------|
| Original File Name | systeminformer-setup.exe |
| Manifest | SystemInformerSetup |
| Debug File | CustomSetupTool.pdb |

Metadata tersebut memberikan informasi tambahan mengenai proses pembangunan executable serta mempermudah proses identifikasi file.

---

# 13. Analisis Sections

PEStudio menampilkan beberapa section utama yang terdapat pada executable.

![PEStudio Sections](screenshots/pestudio-sections.png)

| Section | Fungsi |
|----------|--------|
| `.text` | Menyimpan kode program yang dapat dieksekusi. |
| `.rdata` | Menyimpan data yang bersifat read-only seperti string dan konstanta. |
| `.data` | Menyimpan data global yang dapat berubah selama program berjalan. |
| `.didat` | Menyimpan Import Address Table (IAT). |
| `.fptable` | Menyimpan informasi floating-point exception handling. |

Section **.text** merupakan section utama yang berisi kode program.

Nilai entropy pada section **.text** dan **.rdata** berada pada kisaran **6,5**, yang masih merupakan karakteristik normal untuk executable Windows modern.

Berdasarkan struktur section yang diamati, tidak ditemukan section dengan nama yang tidak umum maupun indikasi penggunaan packer tertentu.

---

# 14. Analisis Libraries

PEStudio menunjukkan bahwa executable mengimpor **9 Dynamic Link Library (DLL)** dengan total sekitar **198 imported functions**.

![PEStudio Libraries](screenshots/pestudio-libraries.png)

| Library | Jumlah Import | Fungsi |
|----------|--------------:|--------|
| ntdll.dll | 71 | Native Windows API |
| KERNEL32.dll | 82 | Fungsi dasar sistem operasi Windows |
| user32.dll | 27 | Antarmuka pengguna (GUI) |
| advapi32.dll | 6 | Registry dan keamanan Windows |
| ole32.dll | 6 | OLE dan COM |
| comctl32.dll | 2 | Common Controls |
| comdlg32.dll | 2 | Common Dialog |
| gdi32.dll | 1 | Graphics Device Interface |
| shell32.dll | 1 | Windows Shell |

Library yang digunakan merupakan library standar Windows dan umum ditemukan pada aplikasi desktop maupun installer.

Tidak ditemukan penggunaan library yang tidak umum berdasarkan hasil identifikasi PEStudio.

---

# 15. Analisis Imports

Imports merupakan daftar fungsi Windows API yang digunakan oleh executable.

![PEStudio Imports](screenshots/pestudio-imports.png)

Beberapa imported functions yang berhasil diidentifikasi antara lain:

| Fungsi | Library | Kegunaan |
|---------|---------|----------|
| NtCreateFile | ntdll.dll | Membuat atau membuka file |
| NtQueryDirectoryFile | ntdll.dll | Membaca isi direktori |
| NtCreateKey | ntdll.dll | Membuat registry key |
| NtSetValueKey | ntdll.dll | Menulis registry |
| NtQueryInformationToken | ntdll.dll | Mengambil informasi token keamanan |
| NtOpenProcess | ntdll.dll | Membuka handle suatu proses |

Imported functions tersebut merupakan bagian dari Windows Native API yang umum digunakan oleh installer maupun aplikasi Windows.

Berdasarkan hasil analisis, tidak ditemukan imported function yang secara langsung mengindikasikan aktivitas mencurigakan.

---

# 16. Ringkasan Hasil

| Komponen | Hasil |
|-----------|--------|
| Format Executable | PE32 |
| Compiler | Microsoft Visual C/C++ 19.41 |
| Linker | Microsoft Linker 14.41 |
| IDE | Microsoft Visual Studio 2022 |
| Bahasa | C |
| Digital Signature | Windows Authenticode 2.0 |
| Resource | ZIP |
| Overlay | Binary (Store) |
| Entropy | Tinggi (Compressed Resource) |
| Libraries | 9 DLL |
| Imported Functions | 198 |

---

# 17. Kesimpulan

Berdasarkan hasil analisis statis menggunakan **Detect It Easy (DIE)** dan **PEStudio**, file **systeminformer-3.2.25011-release-setup.exe** merupakan installer Windows dengan format **Portable Executable (PE32)** yang dikembangkan menggunakan **Microsoft Visual Studio 2022**.

Executable dikompilasi menggunakan **Microsoft Visual C/C++** dan menggunakan **Microsoft Linker** sebagai linker. Selain itu ditemukan **Digital Signature Authenticode**, resource bertipe **ZIP**, serta overlay yang merupakan karakteristik umum pada installer Windows.

Hasil analisis juga menunjukkan bahwa executable menggunakan library standar Windows dengan sekitar **198 imported functions** yang berkaitan dengan manajemen file, registry, proses, memori, serta antarmuka pengguna.

Nilai entropy yang tinggi menunjukkan adanya data yang dikompresi, namun karakteristik tersebut masih sesuai dengan executable installer dan bukan merupakan bukti adanya malware.

Perlu diperhatikan bahwa static analysis hanya memberikan informasi mengenai struktur internal executable dan metadata yang tersedia tanpa menjalankan program. Untuk mengetahui perilaku executable saat dieksekusi diperlukan tahapan **Dynamic Analysis** sebagai pelengkap proses analisis.