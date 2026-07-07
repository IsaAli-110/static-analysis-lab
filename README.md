# 🔍 Static Analysis Lab

> Static analysis of Windows Portable Executable (PE) files without executing the binaries.

![Status](https://img.shields.io/badge/Status-Completed-success)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Format](https://img.shields.io/badge/Format-PE32-orange)
![Analysis](https://img.shields.io/badge/Analysis-Static-red)

---

## 📖 Overview

This repository contains the results of a **static analysis** conducted on two Windows Portable Executable (PE) files. The objective is to inspect executable metadata, compiler information, installer framework, digital signatures, and other binary characteristics **without executing the files**.

---

## 🎯 Objectives

- Understand the structure of Windows Portable Executable (PE) files.
- Identify compiler and linker information.
- Analyze installer frameworks.
- Examine executable metadata.
- Document the static analysis process and findings.

---

## 📦 Analyzed Binaries

| No | Binary | Description |
|:--:|--------|-------------|
| 1 | **System Informer Setup** | Windows system monitoring utility installer |
| 2 | **HxD Portable Setup** | Portable Hex Editor installer |

---

## 🛠 Tools Used

- Detect It Easy (DIE)
- PEStudio *(optional)*
- Strings *(optional)*
- VirusTotal *(Hash Lookup)*

---

## 📁 Repository Structure

```text
static-analysis-lab
│
├── README.md
├── docs
│   └── tools.md
│
├── 1-systeminformer-static-analysis
│   ├── README.md
│   ├── report.md
│   ├── binaries
│   └── screenshots
│
└── 2-hxd-static-analysis
    ├── README.md
    ├── report.md
    ├── binaries
    └── screenshots
```

---

## 📊 Analysis Summary

| Binary | Compiler | Linker | Format |
|---------|----------|--------|--------|
| System Informer Setup | Microsoft Visual C++ | Microsoft Linker | PE32 |
| HxD Portable Setup | Embarcadero Delphi | Turbo Linker | PE32 |

---

## 📌 Analysis Method

The analysis includes:

- Portable Executable (PE) identification
- Compiler and linker detection
- Installer framework identification
- Digital signature inspection
- Resource analysis
- Overlay detection
- Binary metadata inspection

> **Note:** No binary was executed during this analysis.

---

## 📚 References

- Microsoft Portable Executable (PE) Format
- Detect It Easy (DIE)
- PEStudio Documentation

---

## 👨‍💻 Author

**Isa Ali**
