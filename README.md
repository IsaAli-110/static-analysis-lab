# 🔍 Static Analysis Lab

Repository ini berisi hasil **analisis statis (Static Analysis)** terhadap dua file **Portable Executable (PE)** Windows tanpa mengeksekusi file tersebut. Analisis dilakukan untuk memahami struktur executable, compiler, linker, installer framework, serta karakteristik file menggunakan tools reverse engineering.

## 🎯 Objectives

- Memahami struktur Portable Executable (PE).
- Mengidentifikasi compiler dan linker yang digunakan.
- Menganalisis metadata executable.
- Mengidentifikasi installer framework dan digital signature.
- Mendokumentasikan hasil analisis statis.

## 📦 Analyzed Binaries

| No | Binary | Type | Status |
|----|--------|------|--------|
| 1 | System Informer Setup | Windows Installer | ✅ |
| 2 | HxD Portable Setup | Windows Installer | ✅ |

## 🛠 Tools

- Detect It Easy (DIE)
- PEStudio *(optional)*
- Strings *(optional)*
- VirusTotal *(hash lookup, optional)*

## 📂 Repository Structure

```text
static-analysis-lab/
│
├── README.md
├── docs/
├── 1-systeminformer-static-analysis/
└── 2-hxd-static-analysis/
```

## 📋 Analysis Summary

| Binary | Compiler | Linker | Format |
|---------|----------|--------|--------|
| System Informer Setup | Microsoft Visual C++ | Microsoft Linker | PE32 |
| HxD Portable Setup | Embarcadero Delphi | Turbo Linker | PE32 |

## 📖 Notes

Analisis dilakukan **secara statis**, sehingga file tidak pernah dijalankan selama proses analisis. Informasi diperoleh dari metadata Portable Executable (PE), compiler, linker, installer framework, dan karakteristik binary lainnya.

## 👨‍💻 Author

Isa Ali