# Issue 3: User Profile, Address & Shipping Cost

## 🎯 Objektif
Di task ini, kita akan ngasih kebebasan buat user untuk mengatur *profile* mereka dan mengelola alamat pengiriman. Karena e-commerce butuh pengiriman barang, kita juga harus bikin sistem perhitungan ongkos kirim berdasarkan alamat yang dipilih user pakai API pihak ketiga (misal: RajaOngkir).

**Catatan PM:** Cek form profile atau tabel address yang mungkin udah pernah dicoding. Kita butuh memastikan ini *support* "Multi-Alamat" dan upload gambar (avatar) dengan benar.

## 📋 Detail Requirement
1. **User Profile**:
   - User bisa lihat detail profil.
   - User bisa *update* nama, password, dan foto profil.
   - **Aturan Upload Foto:** Cuma boleh ekstensi `.jpg`, `.jpeg`, `.png`, `.gif` dengan maksimal *size* **1MB**.
   - Kalau user mengganti Email, email tersebut harus diverifikasi ulang (dikirim link verifikasi lagi) sebelum aktif sepenuhnya.
2. **Manage User Address**:
   - User bisa bikin banyak alamat (multi-alamat).
   - Bisa CRUD (Create, Read, Update, Delete) alamat.
   - User bisa nge-set salah satu alamat menjadi **Alamat Utama**.
3. **Set Shipping Address & Shipping Cost (Koneksi ke Checkout Nanti)**:
   - Saat mau checkout (bisa dites di page simulasi dulu jika Checkout utuh belum ada), user milih alamat. Kalau belum ada alamat, paksa buat alamat baru.
   - Terintegrasi dengan **API RajaOngkir** (atau free API lain) untuk cek ongkir dari toko (Gudang) ke alamat user.
   - Biaya pengiriman harus dicatat/didupikat ke *database* transaksi kita nanti supaya *reliable* (nggak berubah walau API RajaOngkir lagi down/berubah harga).

---

## 🛠 Aturan Coding & Struktur Folder

### Backend (Express + Prisma)
**Target Database Schema (`schema.prisma`):**
- `User`: Untuk *update* informasi personal (nama, `avatar`, pengecekan perubahan `email`).
- `Address`: Untuk operasi CRUD daftar alamat user serta manipulasi *flag* `isPrimary`.

*   **Cek Folder Ini:**
    ```text
    src/features/user/ (untuk Profile)
    src/features/address/ (untuk Alamat)
    src/features/shipping/ (untuk Ongkir API)
    ```
*   **Langkah Pengerjaan Backend:**
    1. Pastikan Prisma schema memiliki tabel `Address` yang berelasi `One-to-Many` dengan `User`. Sediakan field boolean `isPrimary`.
    2. Di endpoint `PUT /api/users/profile`, gunakan library **Multer** untuk handle *file upload*. Pastikan Multer di-config untuk *reject* file di luar format yang diizinkan dan file > 1MB.
    3. Jika update email, generate token baru, update status `isVerified` jadi `false` (atau buat field sementara `pendingEmail`), lalu kirim email.
    4. Buat service `shipping.service.ts` yang khusus nembak endpoint eksternal (RajaOngkir). Simpan API Key di `.env`! Jangan pernah *hardcode* rahasia di dalam kode.

### Frontend (Next.js 16 + Zustand + Tailwind 4)
**Target Endpoint API:**
- `GET /api/users/profile` & `PUT /api/users/profile`: Untuk *fetch* dan *update* profil (termasuk upload file *multipart/form-data* untuk avatar).
- `GET /api/addresses`, `POST /api/addresses`, `PUT /api/addresses/:id`, `DELETE /api/addresses/:id`: Rangkaian endpoint untuk CRUD alamat pengiriman.
- `POST /api/shipping/cost`: Endpoint untuk mengkalkulasi ongkos kirim (memanggil pihak ketiga).

*   **Cek Folder Ini:**
    ```text
    src/app/(main)/profile/
    src/features/profile/
    ├── components/
    │   ├── ProfileForm.tsx
    │   ├── AvatarUpload.tsx
    │   └── AddressList.tsx
    ├── service/profile.service.ts
    └── validations/profile.schema.ts
    ```
*   **Langkah Pengerjaan Frontend:**
    1. Buat halaman `/profile` yang punya *tabs* (misal tab "Informasi Personal" dan tab "Daftar Alamat"). Pakai komponen `Tabs` dari Shadcn.
    2. Gunakan **Formik & Yup** untuk validasi form ganti password dan update profile di *client-side*.
    3. Untuk Avatar Upload, buat UI yang intuitif (klik gambar untuk mengganti). Berikan *error toast* kalau user masukin gambar lebih dari 1MB.
    4. Buat modal/dialog untuk Tambah/Edit Alamat. *Dropdown* Provinsi dan Kota sebaiknya ngambil data dinamis dari API RajaOngkir via Backend kita.

---

## ✅ Acceptance Criteria (Syarat Selesai)

**Backend:**
- [ ] Tersedia API CRUD untuk alamat (Address) dengan dukungan flag `isPrimary`.
- [ ] API upload foto profil (menggunakan Multer) berhasil menolak file dengan format selain JPG/PNG/GIF dan ukuran > 1MB.
- [ ] Jika ada perubahan email, backend mereset flag `isVerified` dan sukses mengirim ulang link verifikasi.
- [ ] Tersedia service yang sukses memanggil API RajaOngkir untuk mengembalikan estimasi harga kirim.

**Frontend:**
- [ ] Halaman `/profile` dapat menampilkan tab "Informasi Personal" dan "Daftar Alamat" dengan baik.
- [ ] Upload Avatar memiliki *preview* UI yang langsung berubah, serta menampilkan *error toast* jika file tidak sesuai standar (> 1MB / salah format).
- [ ] User dapat membuat lebih dari 1 alamat dan menyetel salah satu sebagai alamat utama.
- [ ] Alamat terakhir/satu-satunya tidak bisa dihapus secara tidak sengaja (ada konfirmasi atau diblok).

---

## 🌟 Standardization & Evaluation
Agar mendapatkan penilaian maksimal dari mentor (10 poin evaluasi subjektif), pastikan kalian juga mengimplementasikan standar berikut di setiap fitur:
- **Validasi:** Semua input user WAJIB divalidasi di sisi *Client* (Frontend ditaruh di folder `validations/` dengan Yup/Formik) dan *Server* (Backend dengan Zod). Jika ada input file, validasi ekstensi dan ukuran filenya.
- **Tampilan (UI):** Buatlah desain semenarik mungkin (jangan terlalu sederhana) dan pastikan *Responsive* (nyaman diakses di Mobile maupun Web). Kerapian UI menjadi poin penting penilaian mentor.
- **Pagination, Filtering & Sorting:** Setiap tampilan berbentuk *List* (daftar produk, order, user, dll) WAJIB diproses di server (bukan di-slice di frontend).
- **Clean Code:** 
  - Maksimal baris code per file adalah 200 baris (kalau lebih, wajib di-*refactor*).
  - Penulisan *function* maksimal 15 baris.
  - Bersihkan semua `console.log` dan kode yang tidak terpakai sebelum masuk *production*.
  - Penamaan file harus jelas dan sesuai standar ekstensinya (gunakan `.jsx`/`.tsx` jika ada unsur HTML/React).
- **Inisiatif & Komunikasi:** Sering-sering komunikasi dengan anggota tim lainnya, dan tunjukkan inisiatif dalam pengembangan fitur! Semua proses yang krusial wajib menggunakan *approval confirmation* dari user sebelum diproses.
- **Fokus pada Feature 1 (PENTING!):** DILARANG KERAS mengerjakan fitur atau logic di luar konteks Feature 1 (seperti Feature 2 untuk Produk/Kategori atau Feature 3 untuk Keranjang/Checkout). Biarkan itu dikerjakan oleh anggota tim yang di-assign di fitur tersebut. Pastikan kamu selalu fokus 100% pada objektif Feature 1!
