# Tugas 11 - Front End Dasar (Vue)

## Identitas

- **Nama:** BAIQ ERWINA YOLANDA
- **NIM:** F1D02410039

## Tentang Brew & Bite

Brew & Bite adalah website katalog menu kafe yang dibuat dengan Vue 3 dan Vue Router. Di sini pengunjung bisa melihat menu, memilih kategori, membuka detail menu, dan melihat informasi aplikasi.

Data menu masih disimpan secara lokal dalam array di `src/data/menu.js`, jadi aplikasi ini belum menggunakan backend atau API.

## Cara menjalankan

Pastikan Node.js dan npm sudah terpasang.

1. Clone atau download repository ini, lalu buka folder project di VS Code.
2. Buka terminal di folder yang berisi `package.json`.
3. Install dependency:
   ```bash
   npm install
   ```
4. Jalankan aplikasi:
   ```bash
   npm run dev
   ```
5. Buka alamat yang muncul di terminal. Biasanya `http://localhost:5173`.

Untuk mengecek build production:

```bash
npm run build
```

Jika berhasil, Vite akan membuat folder `dist/`.

## Halaman dan route

| Route              | Halaman     | Keterangan                                                                |
| ------------------ | ----------- | ------------------------------------------------------------------------- |
| `/`                | Beranda     | Sambutan, hero, menu pilihan, dan link ke daftar menu                     |
| `/menu`            | Daftar Menu | Menampilkan 8 menu, menggunakan `v-for` dan `:key`, serta filter kategori |
| `/menu/:id`        | Detail Menu | Menampilkan detail menu berdasarkan ID di URL                             |
| `/tentang`         | Tentang     | Identitas pembuat, jumlah menu, info aplikasi, dan daftar route           |
| `/:pathMatch(.*)*` | 404         | Halaman untuk route yang tidak tersedia                                   |

## Screenshot aplikasi

### 1. Beranda

![Beranda Brew & Bite](screenshot/1.beranda.png)

### 2. Daftar menu

![Daftar menu Brew & Bite](screenshot/2.menu.png)

### 3. Detail menu

![Detail menu Brew & Bite](screenshot/3.detailmenu.png)

### 4. Halaman About

![About Brew & Bite](screenshot/4.about.png)

### 5. Detail menu yang tidak ditemukan

![Detail menu kosong](screenshot/5.detailmenukosong.png)

### 6. Halaman 404

![Halaman 404](screenshot/6.hal404.png)

### 7. Build berhasil

![Build berhasil](screenshot/7.runbuild.png)

## Yang sudah dicoba

- Navigasi antar halaman melalui menu navbar.
- Membuka daftar menu dan memilih kategori.
- Membuka detail menu berdasarkan ID.
- Mengakses ID menu yang tidak tersedia (`/menu/999`).
- Membuka route yang tidak dikenal untuk melihat halaman 404.
- Menjalankan `npm run build`.

## Sedikit penjelasan

- **`RouterLink`** dipakai untuk navigasi melalui Vue Router, sehingga halaman berpindah tanpa reload penuh seperti link biasa.
- **`v-for` dan `:key`** dipakai untuk menampilkan daftar menu secara dinamis.
- **`route.params.id`** mengambil ID dari URL. Nilainya berupa string, jadi diubah ke angka dengan `Number()` sebelum dicocokkan dengan ID pada data menu.

## Penggunaan AI

Saya menggunakan ChatGPT sebagai bantuan saat merancang ide, dan menyusun beberapa bagian kode. Kode dan hasilnya saya jalankan sendiri, lalu saya cek navigasi, filter, halaman detail, route yang tidak ditemukan, serta proses build. Saya juga memperbaiki konfigurasi project ketika menemukan error saat menjalankannya.

## Kendala

Saat pertama dijalankan, Vite belum bisa memproses file `.vue` karena konfigurasi plugin Vue belum tersedia. Kendala tersebut diperbaiki dengan memasang `@vitejs/plugin-vue` dan menambahkan konfigurasi `vite.config.js`, lalu menjalankan ulang project.
