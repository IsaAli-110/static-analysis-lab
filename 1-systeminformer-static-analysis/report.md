# Laporan Analisis Statis — System Informer Setup

## 1. Pendahuluan

Static Analysis merupakan teknik analisis terhadap suatu file executable tanpa menjalankan program tersebut. Teknik ini digunakan untuk memperoleh informasi mengenai struktur Portable Executable (PE), compiler, linker, metadata, resource, digital signature, serta karakteristik lain yang terdapat di dalam file.

Pada praktikum ini dilakukan analisis terhadap executable **systeminformer-3.2.25011-release-setup.exe** menggunakan dua tools analisis statis, yaitu **Detect It Easy (DIE)** dan **PEStudio**. Penggunaan dua tools ini bertujuan agar informasi yang diperoleh dapat saling melengkapi dan meningkatkan akurasi hasil analisis.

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
- Mendokumentasikan seluruh hasil analisis.

---

# 3. Lingkungan Analisis

| Komponen | Keterangan |
|----------|------------|
| Sistem Operasi | Windows 11 |
| Metode | Static Analysis |
| Tools Utama | Detect It Easy (DIE), PEStudio |
| Target File | systeminformer-3.2.25011-release-setup.exe |

---

# 4. Informasi Binary

## Hasil Detect It Easy (DIE)


## Screenshot Detect It Easy (DIE)

## Hasil Analisis Detect It Easy (DIE)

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

## Hasil PEStudio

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

Detect It Easy mengidentifikasi bahwa executable dikompilasi menggunakan **Microsoft Visual C/C++ versi 19.41**. Versi compiler ini merupakan bagian dari toolchain **Microsoft Visual Studio 2022**.

Informasi tersebut menunjukkan bahwa aplikasi dibangun menggunakan lingkungan pengembangan modern yang umum digunakan untuk pengembangan aplikasi Windows.

---

# 6. Analisis Linker

Executable menggunakan **Microsoft Linker** yang merupakan linker bawaan Visual Studio.

DIE mengidentifikasi versi **14.41**, sedangkan PEStudio membaca signature linker **14.42**. Perbedaan kecil ini dapat terjadi karena metode identifikasi yang digunakan oleh masing-masing tools. Keduanya tetap menunjukkan bahwa executable berasal dari toolchain Microsoft Visual Studio.

---

# 7. Analisis Bahasa Pemrograman

Detect It Easy mengidentifikasi bahasa pemrograman yang digunakan adalah **C**.

Bahasa C merupakan bahasa yang banyak digunakan untuk pengembangan aplikasi sistem karena memiliki performa tinggi serta akses langsung terhadap Windows API.

---

# 8. Analisis Digital Signature

Executable memiliki **Windows Authenticode 2.0 (PKCS#7)**.

Keberadaan Digital Signature menunjukkan bahwa executable telah ditandatangani secara digital oleh penerbit sehingga integritas file dapat diverifikasi dan membantu memastikan bahwa file tidak mengalami perubahan setelah proses distribusi.

---

# 9. Analisis Resource

Detect It Easy mengidentifikasi adanya resource bertipe **ZIP (Store)**.

Hal tersebut menunjukkan bahwa installer menyimpan file instalasi dalam bentuk terkompresi sehingga ukuran executable menjadi lebih efisien.

Karakteristik seperti ini umum ditemukan pada installer aplikasi Windows.

---

# 10. Analisis Overlay

DIE mendeteksi adanya **Binary (Store)** pada bagian overlay.

Overlay merupakan data tambahan yang berada setelah struktur Portable Executable. Pada installer Windows kondisi ini merupakan hal yang normal karena biasanya digunakan untuk menyimpan data instalasi.

Tidak ditemukan indikasi bahwa overlay digunakan sebagai teknik penyembunyian kode berbahaya.

---

# 11. Analisis Entropy

Detect It Easy memberikan heuristic:

> Generic Section #5 (.rsrc) compressed + High Entropy

Sedangkan PEStudio menunjukkan nilai entropy file sebesar **7.991**.

Nilai entropy yang tinggi menunjukkan bahwa sebagian data di dalam executable telah dikompresi. Pada installer aplikasi kondisi tersebut merupakan karakteristik yang umum karena file instalasi biasanya dikemas dalam bentuk terkompresi.

Oleh karena itu, temuan ini tidak dapat langsung dianggap sebagai indikator malware.

---

# 12. Analisis Metadata

## Screenshot PEStudio

## Screenshot PEStudio

Berikut merupakan hasil analisis metadata menggunakan PEStudio.

![PEStudio Overview](screenshots/pestudio-overview.png)
PEStudio memberikan beberapa metadata tambahan sebagai berikut.

| Metadata | Nilai |
|----------|-------|
| Original File Name | systeminformer-setup.exe |
| Manifest | SystemInformerSetup |
| Debug File | CustomSetupTool.pdb |

Keberadaan metadata tersebut memberikan informasi mengenai proses pembangunan aplikasi dan mempermudah proses identifikasi executable.

---

# 13. Analisis Struktur Executable

Berdasarkan hasil analisis menggunakan PEStudio diperoleh informasi bahwa executable memiliki:

- DOS Header
- Rich Header
- File Header
- Optional Header
- Directories
- Libraries
- Imports
- Resources
- Certificate

Seluruh komponen tersebut merupakan bagian standar dari struktur Portable Executable (PE) pada sistem operasi Windows.

---

# 14. Screenshot Hasil Analisis

## Detect It Easy (DIE)

![Detect It Easy](screenshots/die-overview.png)

---

## PEStudio

![PEStudio](screenshots/pestudio-overview.png)

---

# 15. Ringkasan Hasil

| Komponen | Hasil |
|-----------|--------|
| Format Executable | PE32 |
| Platform | Windows |
| Arsitektur | 32-bit GUI |
| Compiler | Microsoft Visual C/C++ 19.41 |
| Linker | Microsoft Linker |
| IDE | Microsoft Visual Studio 2022 |
| Bahasa | C |
| Digital Signature | Windows Authenticode 2.0 |
| Resource | ZIP |
| Overlay | Binary (Store) |
| Entropy | Tinggi (7.991) |
| Hash SHA-256 | 7612D5E44A5A392AB9F0D1B5B8A79BDA3CDBE19848E8EE9EC23909AAF3DAAD45 |

---

# 16. Kesimpulan

Berdasarkan hasil analisis statis menggunakan Detect It Easy (DIE) dan PEStudio, file **systeminformer-3.2.25011-release-setup.exe** merupakan installer Windows dengan format **Portable Executable (PE32)** yang dikembangkan menggunakan **Microsoft Visual Studio 2022**.

Executable menggunakan **Microsoft Visual C/C++** sebagai compiler dan **Microsoft Linker** sebagai linker. Selain itu ditemukan **Digital Signature Authenticode**, resource bertipe **ZIP**, serta **overlay** yang merupakan karakteristik umum pada installer Windows.

Nilai entropy yang tinggi menunjukkan adanya data yang dikompresi, namun hal tersebut masih sesuai dengan karakteristik installer dan bukan merupakan bukti adanya malware. Berdasarkan hasil analisis statis yang dilakukan, tidak ditemukan indikasi kuat yang menunjukkan bahwa executable memiliki struktur yang mencurigakan.

Perlu diperhatikan bahwa static analysis hanya memberikan informasi mengenai struktur dan metadata file. Untuk mengetahui perilaku executable saat dijalankan diperlukan tahapan **Dynamic Analysis** sebagai pelengkap proses analisis.