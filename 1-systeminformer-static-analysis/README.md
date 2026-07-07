# 🔍 Analisis Statis — System Informer Setup

## Deskripsi

Folder ini berisi hasil analisis statis terhadap file **systeminformer-3.2.25011-release-setup.exe** menggunakan metode **Static Analysis** tanpa menjalankan file tersebut.

Analisis dilakukan untuk mengidentifikasi karakteristik Portable Executable (PE), compiler, linker, digital signature, resource, serta informasi penting lainnya yang terdapat pada executable.

---

## Tujuan Analisis

Adapun tujuan analisis ini adalah:

- Mengidentifikasi format Portable Executable (PE).
- Mengetahui compiler dan linker yang digunakan.
- Mengidentifikasi lingkungan pengembangan (Development Environment).
- Memeriksa digital signature.
- Mengidentifikasi resource yang terdapat pada executable.
- Menganalisis overlay dan entropy.
- Mendokumentasikan hasil analisis statis.

---

## Informasi Binary

| Informasi | Nilai |
|-----------|-------|
| Nama File | systeminformer-3.2.25011-release-setup.exe |
| Jenis File | Portable Executable (PE32) |
| Sistem Operasi | Windows |
| Metode Analisis | Static Analysis |
| Tools | Detect It Easy (DIE) |

---

## Ruang Lingkup Analisis

Analisis dilakukan terhadap beberapa komponen berikut:

- Format PE
- Compiler
- Linker
- Development Environment
- Digital Signature
- Resource
- Overlay
- Entropy

---

## Screenshot

Screenshot hasil analisis disimpan pada folder:

## 📸 Hasil Analisis Detect It Easy

Berikut merupakan hasil identifikasi executable menggunakan Detect It Easy (DIE).
![alt text](image.png)

---

## Laporan Lengkap

Pembahasan lengkap dapat dilihat pada file:

**report.md**

---

## Catatan

Seluruh analisis dilakukan **tanpa menjalankan executable**, sehingga hasil yang diperoleh hanya berasal dari struktur dan metadata file.