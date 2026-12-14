# 🖥️ Pertemuan 9: Event-Driven Programming & JavaFX (LKP 5A)

Folder ini berisi hasil pengerjaan **Lembar Kerja Praktikum (LKP) 5A** untuk mata kuliah Pemrograman Berbasis Platform, yaitu **Aplikasi JavaFX "Halo, JavaFX!"** (Form Sapaan dengan Validasi Input).

## 🎯 Tujuan Praktikum
1. Memahami konsep *Event-Driven Programming* (Event Source, Event Object, Event Handler).
2. Membangun aplikasi desktop JavaFX berbasis Maven dengan struktur `Stage` → `Scene` → `Node`.
3. Menata komponen UI (`Label`, `TextField`, `Button`) secara rapi dan terpusat menggunakan `VBox`.
4. Mengimplementasikan *event handler* lambda (`setOnAction`) lengkap dengan validasi input kosong dan valid.

## 📂 Struktur Proyek
```text
lpk-5a/
├── pom.xml
├── .gitignore
├── README.md
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── umc/
│                   └── MainApp.java
└── screenshots/
    ├── 01-validasi-kosong.png
    └── 02-input-valid.png
```

## 🚀 Cara Menjalankan
Pastikan **JDK 21** dan **Apache Maven** sudah terinstal, lalu jalankan perintah berikut pada direktori `lpk-5a`:

```bash
mvn clean javafx:run
```

## 🧪 Skenario Pengujian
1. **Validasi Input Kosong:** Biarkan kolom nama kosong → klik tombol **Sapa!** → tampil pesan merah `"Nama tidak boleh kosong!"`.
2. **Input Valid:** Isi `"Budi"` → klik tombol **Sapa!** → tampil pesan biru `"Halo, Budi! Selamat datang di JavaFX."`.
