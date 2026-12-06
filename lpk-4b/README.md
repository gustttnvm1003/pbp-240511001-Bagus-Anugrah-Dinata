# 🍃 Pertemuan 7: Integrasi Database MongoDB Atlas (LKP 4B)

Folder ini berisi hasil pengerjaan **Lembar Kerja Praktikum (LKP) 4B** untuk mata kuliah Pemrograman Berbasis Platform, yaitu **Integrasi RESTful API Express.js dengan MongoDB Atlas** menggunakan ODM **Mongoose**.

## 🎯 Tujuan Praktikum
1. Menghubungkan server Express.js ke database cloud **MongoDB Atlas** menggunakan Mongoose dan variabel lingkungan (`.env`).
2. Mendefinisikan *Schema* dan *Model* Mongoose lengkap dengan validasi dan *timestamps* otomatis (`createdAt`, `updatedAt`).
3. Mengimplementasikan endpoint CRUD asinkron (`async/await`) dengan penanganan error (`try-catch`) dan HTTP status code yang tepat.
4. Memastikan data tersimpan secara permanen (persisten meskipun server di-*restart*).

## 📂 Struktur Proyek
```text
lpk-4b/
├── .env                  # Variabel lingkungan (JANGAN di-commit ke Git)
├── .env.example          # Template konfigurasi environment
├── .gitignore            # Mengabaikan node_modules/ dan .env
├── package.json
├── server.js             # Entry point server & koneksi MongoDB
├── models/
│   └── Item.js           # Schema & Model Mongoose untuk collection items
├── routes/
│   └── items.js          # Modular Express Router untuk CRUD /api/items
├── README.md
└── screenshots/
    ├── 01-get-all.png
    ├── 02-get-by-id.png
    ├── 03-post-create.png
    ├── 04-put-update.png
    ├── 05-delete-item.png
    └── 06-mongodb-collection.png
```

## 🛠️ Cara Instalasi & Konfigurasi
1. Masuk ke direktori proyek dan pasang dependensi:
   ```bash
   cd lpk-4b
   npm install
   ```
2. Salin `.env.example` menjadi `.env`, lalu isi `MONGODB_URI` dengan *connection string* MongoDB Atlas Anda:
   ```text
   MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>.mongodb.net/pbp_db
   PORT=3000
   ```
3. Jalankan server:
   ```bash
   npm run dev
   ```
4. Pastikan muncul pesan:
   ```text
   ✅ MongoDB terhubung
   🚀 Server: http://localhost:3000
   ```

---

## 🗄️ Schema Model (`models/Item.js`)
| Field | Tipe | Validasi / Default |
| :--- | :--- | :--- |
| `_id` | `ObjectId` | Dihasilkan otomatis oleh MongoDB |
| `nama` | `String` | Wajib diisi (`required: [true, "Nama wajib diisi"]`) |
| `harga` | `Number` | Wajib diisi, minimum `0` (`min: [0, "Harga tidak boleh negatif"]`) |
| `kategori` | `String` | Default `"umum"` |
| `createdAt` / `updatedAt` | `Date` | Otomatis dari opsi `{ timestamps: true }` |

## 📡 Dokumentasi REST API Endpoints

**Base URL:** `http://localhost:3000`

| Method | Endpoint | Deskripsi | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/api/items` | Mengambil semua item (diurutkan terbaru `createdAt: -1`) | `200 OK`, `500` |
| `GET` | `/api/items/:id` | Mengambil 1 item berdasarkan MongoDB `_id` | `200 OK`, `400`, `404` |
| `POST` | `/api/items` | Membuat dokumen item baru di MongoDB | `201 Created`, `400` |
| `PUT` | `/api/items/:id` | Memperbarui dokumen item dengan validasi aktif (`runValidators: true`) | `200 OK`, `400`, `404` |
| `DELETE` | `/api/items/:id` | Menghapus dokumen item dari MongoDB | `200 OK`, `400`, `404` |
