# 🚀 Pertemuan 6: Back-End dengan Express.js (LKP 4A)

Folder ini berisi hasil pengerjaan **Lembar Kerja Praktikum (LKP) 4A** untuk mata kuliah Pemrograman Berbasis Platform, yaitu **RESTful API Sederhana dengan Express.js** menggunakan penyimpanan *array in-memory*.

## 🎯 Tujuan Praktikum
1. Membangun server HTTP back-end menggunakan Node.js dan Express.js.
2. Mengimplementasikan middleware `express.json()` untuk memproses *request body* berformat JSON.
3. Membuat endpoint RESTful CRUD lengkap (`GET`, `POST`, `PUT`, `DELETE`) beserta validasi input dan HTTP status code yang tepat (`200`, `201`, `400`, `404`).

## 📂 Struktur Proyek
```text
lpk-4a/
├── package.json
├── .gitignore
├── server.js
├── README.md
└── screenshots/
    ├── 01-get-all.png
    ├── 02-get-by-id.png
    ├── 03-post-create.png
    ├── 04-put-update.png
    └── 05-delete-item.png
```

## 🛠️ Cara Instalasi & Menjalankan
1. Masuk ke direktori proyek:
   ```bash
   cd lpk-4a
   ```
2. Pasang dependensi:
   ```bash
   npm install
   ```
3. Jalankan server:
   ```bash
   # Mode development (auto-reload dengan nodemon)
   npm run dev

   # Mode standar
   npm start
   ```
4. Server berjalan di: `http://localhost:3000`

---

## 📡 Dokumentasi REST API Endpoints

**Base URL:** `http://localhost:3000`

| Method | Endpoint | Deskripsi | Status Code |
| :---: | :--- | :--- | :---: |
| `GET` | `/api/items` | Mengambil seluruh daftar item | `200 OK` |
| `GET` | `/api/items/:id` | Mengambil detail 1 item berdasarkan `id` | `200 OK`, `404 Not Found` |
| `POST` | `/api/items` | Menambahkan item baru | `201 Created`, `400 Bad Request` |
| `PUT` | `/api/items/:id` | Memperbarui `nama` dan/atau `harga` item | `200 OK`, `404 Not Found` |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan `id` | `200 OK`, `404 Not Found` |

### 1. Ambil Semua Item (`GET /api/items`)
```bash
curl http://localhost:3000/api/items
```
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": [
    { "id": 1, "nama": "Laptop", "harga": 8000000 },
    { "id": 2, "nama": "Mouse", "harga": 150000 }
  ]
}
```

### 2. Ambil 1 Item (`GET /api/items/:id`)
```bash
curl http://localhost:3000/api/items/1
```
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 8000000 }
}
```
**Response jika tidak ditemukan (`404 Not Found`):**
```json
{
  "sukses": false,
  "pesan": "Item tidak ditemukan"
}
```

### 3. Tambah Item Baru (`POST /api/items`)
```bash
curl -X POST http://localhost:3000/api/items \
  -H "Content-Type: application/json" \
  -d '{"nama": "Keyboard", "harga": 300000}'
```
**Response (`201 Created`):**
```json
{
  "sukses": true,
  "data": { "id": 3, "nama": "Keyboard", "harga": 300000 }
}
```
**Response jika input tidak lengkap (`400 Bad Request`):**
```json
{
  "sukses": false,
  "pesan": "nama dan harga wajib diisi"
}
```

### 4. Perbarui Item (`PUT /api/items/:id`)
```bash
curl -X PUT http://localhost:3000/api/items/1 \
  -H "Content-Type: application/json" \
  -d '{"harga": 7500000}'
```
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 7500000 }
}
```

### 5. Hapus Item (`DELETE /api/items/:id`)
```bash
curl -X DELETE http://localhost:3000/api/items/2
```
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "pesan": "Item berhasil dihapus"
}
```
