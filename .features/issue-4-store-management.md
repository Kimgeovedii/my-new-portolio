# Issue 4: Branch Management (Khusus Super Admin)

## 🎯 Objektif

Halo tim! Task ini berfokus ke _dashboard admin_, spesifiknya untuk manajemen **Toko (Branch)**. Aplikasi kita punya banyak cabang toko, nah kita butuh halaman di mana **Super Admin** bisa menambah toko baru, mengatur lokasinya, dan menugaskan siapa admin (Store Admin) yang jaga toko tersebut.

**Catatan PM:** Perhatikan _Role-Based Access Control_ (RBAC). Jangan sampai user biasa atau Store Admin bisa ngakses halaman ini! Cek _middleware/guard_ yang sudah ada.

## 📋 Detail Requirement

1. **Branch CRUD**:
   - Super Admin bisa melihat daftar semua toko (bikin tampilannya pakai Data Table ber-pagination).
   - Super Admin bisa Membuat, Memperbarui (Edit), dan Menghapus toko.
   - (Validasi Penting): Hapus toko biasanya butuh _approval dialog_ (konfirmasi "Apakah Anda yakin?"). Jangan bisa kehapus cuma gara-gara salah klik.
2. **Branch Location**:
   - Saat bikin/edit toko, Super Admin harus menentukan titik koordinat lokasi (Latitude & Longitude) toko tersebut secara detail (misal via map picker atau input koordinat). Data ini yang bakal dipakai di Issue 1!
3. **Assign Store Admin**:
   - Super Admin bisa milih _user_ (yang role-nya Store Admin) dan menempatkannya (assign) untuk mengelola toko tertentu.
4. **Branch Schedule (Jadwal Operasional Toko)**:
   - Toko butuh jadwal buka/tutup! Super Admin harus bisa mengatur jadwal operasional per hari untuk toko tersebut.
   - Harus terdapat fungsi CRUD untuk mendaftarkan jam buka dan jam tutup toko sesuai dengan enumerasi hari (Senin - Minggu).
5. **Security**:
   - Akses API maupun Halaman Frontend fitur ini mutlak hanya untuk role `SUPER_ADMIN`.
   - Store Admin apalagi User biasa dilarang keras masuk sini.

---

## 🛠 Aturan Coding & Struktur Folder

### Backend (Express + Prisma)

**Target Database Schema (`schema.prisma`):**
- `Branch`: Tabel utama untuk menyimpan entitas toko dan koordinat geografisnya (`latitude`, `longitude`).
- `BranchSchedule`: Tabel untuk menyimpan jadwal operasional per hari dengan format jam (HH:mm) dan tipe enumerasi `DayName`.
- `Employee`: Untuk mencari daftar Super Admin/Store Admin.
- `User`: Berkaitan dengan `Employee` untuk mendapatkan profil admin.

- **Cek Folder Ini:**
  ```text
  src/features/Branch/ (Bisa digabung dengan module Branch sebelumnya, tapi bedakan routernya)
  ├── controllers/Branch-admin.controller.ts
  ├── service/Branch-admin.service.ts
  └── routers/Branch-admin.router.ts
  ```
- **Langkah Pengerjaan Backend:**
  1. Pastikan Prisma Schema untuk `Branch` berelasi dengan tabel `User` (sebagai adminnya).
  2. Cek `middleware/auth.middleware.ts`. Harusnya ada _guard_ untuk ngecek role (misal `requireRole('SUPER_ADMIN')`). Gunakan middleware ini di `Branch-admin.router.ts`.
  3. Endpoint `GET /api/admin/Branchs` wajib mengimplementasikan **Pagination, Filtering (cari nama toko), dan Sorting**. Sesuai standar, proses ini WAJIB di server (Database query), bukan sekadar lempar semua data ke Frontend lalu di-slice pakai JS!
  4. Buat sub-router/controller untuk menangani **Branch Schedule**. Buat endpoint `POST /api/admin/branches/:branchId/schedules` dll. Validasi ketat format jam (harus string `"HH:mm"`) dengan Zod!
  5. Endpoint hapus toko, pastikan kalau toko dihapus, apa yang terjadi dengan produk/stok di dalamnya? (Terapkan _Soft Delete_ atau _Cascade_, bahas ini di diskusi tim jika belum _clear_).

### Frontend (Next.js 16 + Zustand + Tailwind 4)

**Target Endpoint API:**
- `GET /api/admin/branches?page=&limit=&search=`: Menarik daftar cabang/toko beserta *server-side pagination*.
- `POST /api/admin/branches`, `PUT /api/admin/branches/:id`, `DELETE /api/admin/branches/:id`: Operasi mutasi Branch.
- `GET /api/admin/branches/:branchId/schedules`, `POST`, `PUT`, `DELETE`: Operasi CRUD Jadwal Branch.
- `GET /api/admin/employees?role=STORE_ADMIN`: Menarik daftar calon admin toko untuk ditampilkan di komponen Dropdown/Select *Assign Admin*.

- **Cek Folder Ini:**
  ```text
  src/app/(admin)/dashboard/Branchs/
  src/features/Branch-management/
  ├── components/
  │   ├── BranchTable.tsx
  │   ├── BranchFormModal.tsx
  │   ├── AssignAdminDropdown.tsx
  │   └── BranchScheduleModal.tsx
  ├── service/Branch-admin.service.ts
  ├── types/Branch-admin.types.ts
  └── validations/Branch-admin.schema.ts
  ```
- **Langkah Pengerjaan Frontend:**
  1. Buat UI berupa Tabel Data modern (gunakan Shadcn `Table`).
  2. Terapkan _server-side pagination_ dengan mengirimkan param `?page=1&limit=10` ke API, lalu render hasilnya.
  3. Buat _Form Modal_ yang bersih (pakai Shadcn `Dialog`) untuk form Add/Edit Branch. Gunakan Formik & Yup. Taruh skema Yup di dalam folder `validations/`.
  4. Sediakan modal/halaman khusus (`BranchScheduleModal`) saat melihat detil toko untuk mengatur jadwal operasional toko per harinya.
  5. Untuk Assign Branch Admin, sediakan Dropdown/Select (Shadcn `Select` atau `Combobox`) yang melist nama-nama user dengan role Branch Admin yang aktif.
  6. Lindungi _route_ di sisi frontend. Cek apakah ada logic di `middleware.ts` Next.js atau HOC (_Higher Order Component_) yang bisa me-redirect user jika bukan Super Admin.

---

## ✅ Acceptance Criteria (Syarat Selesai)

**Backend:**
- [ ] Terdapat API CRUD untuk toko (Branch) yang HANYA bisa diakses oleh role `SUPER_ADMIN`.
- [ ] Endpoint GET toko (*list*) sudah diimplementasikan dengan *Server-Side Pagination*, *Filtering*, dan *Sorting*.
- [ ] Terdapat API CRUD terpisah/menyatu untuk mengelola `BranchSchedule` lengkap dengan validasi formating waktu `HH:mm`.
- [ ] Pembuatan/Pembaruan toko berhasil menyimpan titik koordinat Longitude & Latitude.
- [ ] Terdapat API untuk meng-*assign* user (role Branch Admin) ke toko tertentu.

**Frontend:**
- [ ] Terdapat halaman `/dashboard/Branchs` yang diproteksi *route middleware* (hanya untuk Super Admin).
- [ ] Tabel toko menggunakan Shadcn Table dan sukses memunculkan data *pagination* yang diproses langsung dari backend.
- [ ] Modal *Add/Edit Branch* terintegrasi sempurna dengan input koordinat lokasi dan Dropdown untuk *assign* Branch Admin.
- [ ] Tersedia fitur UI/Modal untuk manajemen *Branch Schedule* (menambahkan jam buka/tutup berdasarkan hari).
- [ ] Terdapat *Confirmation Dialog* sebelum Super Admin menghapus toko.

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
