# 🧮 Pertemuan 10: Event Handling Lanjutan & Aplikasi Kalkulator (LKP 5B)

Folder ini berisi hasil pengerjaan **Lembar Kerja Praktikum (LKP) 5B** untuk mata kuliah Pemrograman Berbasis Platform, yaitu **Aplikasi Kalkulator JavaFX** dengan *multiple event handler*, manajemen *state*, dan validasi *division by zero*.

## 🎯 Tujuan Praktikum
1. Menyusun tata letak tombol kalkulator secara presisi menggunakan `GridPane`, `VBox`, dan `BorderPane`.
2. Menerapkan *multiple event handler* menggunakan perulangan dan ekspresi lambda.
3. Mengelola *state* kalkulator (`operand1`, `operator`, `newNumber`) pada operasi aritmetika (`+`, `-`, `×`, `÷`), desimal (`.`), negasi (`±`), dan reset (`C`).
4. Menerapkan validasi *division by zero* agar aplikasi tidak *crash* dan menampilkan pesan `"Error: div by 0"`.

## 📂 Struktur Proyek
```text
lpk-5b/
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
    ├── 01-penjumlahan.png
    ├── 02-div-by-zero.png
    ├── 03-perkalian-desimal.png
    └── 04-reset-clear.png
```

## 🚀 Cara Menjalankan
Pastikan **JDK 21** dan **Apache Maven** sudah terinstal, lalu jalankan perintah berikut pada direktori `lpk-5b`:

```bash
mvn clean javafx:run
```

## 🧪 Skenario Pengujian
1. `12 + 8 =` → hasil **`20`**
2. `7 ÷ 0 =` → tampil **`Error: div by 0`** (tidak *crash*)
3. `3.5 × 2 =` → hasil **`7`**
4. `C` → reset layar ke **`0`**
