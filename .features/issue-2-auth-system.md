# Issue 2: User Authentication System

## 🎯 Objektif
Bro, ini adalah jantung dari keamanan aplikasi kita! Kita harus membereskan sistem autentikasi user. Ingat, tanpa akun yang valid dan terverifikasi, user nggak akan bisa masukin barang ke cart atau checkout. 

**Ingat:** Cek dulu kode *auth* yang mungkin sudah ada (seperti JWT setup atau Prisma schema-nya). Kita cuma perlu nambahin atau menyesuaikan *flow* supaya pas dengan *requirement* di bawah.

## 📋 Detail Requirement
1. **User Authorization & Guarding**:
   - Kalau user belum login/terverifikasi nyoba akses halaman `Profile` atau `Cart`, langsung *redirect* ke Homepage.
   - Tombol-tombol krusial (misal: Add to Cart) harus di-*disable* kalau user belum verifikasi email, dan munculin notifikasi (toast/alert).
2. **Registration**:
   - Bisa via Email atau Social Login (Google/FB/dll).
   - Email tidak boleh duplikat (udah terdaftar).
   - Kalau daftar via Email: **jangan minta password di awal**. Cukup email, lalu kirimkan link verifikasi via email.
3. **Email Verification & Set Password**:
   - Link verifikasi hanya berlaku **1 jam** dan cuma bisa dipakai 1x.
   - Di halaman verifikasi ini, user baru diminta bikin password (wajib di-*hash* / enkripsi di DB).
   - Setelah selesai verifikasi dan bikin password, minta user untuk Login.
   - Sediakan fitur "Resend Verification Email" kalau token expired.
4. **Login**:
   - Login pakai Email + Password, atau Social Login.
   - Habis login, kembalikan user ke halaman terakhir sebelum dia login (kalau bisa).
5. **Reset Password**:
   - Halaman 1: Minta email, lalu kirim link reset password. Cuma boleh 1x request dalam jangka waktu tertentu (hindari spam).
   - Halaman 2 (Confirm): Form untuk masukin password baru. (Hanya untuk user yang login via email/password biasa, bukan social login).
6. **Role Management & Separation**:
   - User terbagi menjadi **Customer** (Pembeli) dan **Employee** (Pengelola). Employee terbagi menjadi **Super Admin** dan **Store Admin**.
   - Halaman login dan Endpoint API Login untuk Customer dan Employee **WAJIB DIBEDAKAN**. (Misal: `/login` untuk Customer, `/admin/login` untuk Employee).
   - Satu (1) Email hanya berlaku untuk Satu (1) Role.
7. **Login Redirect & Role Guarding (Middleware)**:
   - Jika **Customer** berhasil login, redirect ke Homepage. Jika **Employee** berhasil login, redirect ke `/dashboard`.
   - **Customer** DILARANG mengakses halaman `/dashboard`. **Employee** DILARANG melakukan transaksi (order).
   - *Catatan Scope Feature 1:* Tugas tim kita hanya **membuat Middleware/Guard**-nya saja (di Express dan Next.js). Implementasi blokade akses di halaman spesifik Feature 2 atau 3 biarkan dieksekusi oleh tim bersangkutan dengan menggunakan middleware buatan kita. Fokus pada pembuatan penjaganya saja!

---

## 🛠 Aturan Coding & Struktur Folder

### Backend (Express + Prisma)
**Target Database Schema (`schema.prisma`):**
- `User`: Menangani autentikasi, pengecekan `role` (Customer/Employee), `emailVerifiedAt` (untuk verifikasi), serta token-token verifikasi/reset password.
- `Token`: Menyimpan sesi aktif (akan di-handle lebih detail di Issue 5, namun login di Issue 2 wajib *insert* ke tabel ini).

*   **Cek Folder Ini:**
    ```text
    src/features/auth/
    ├── controllers/auth.controller.ts
    ├── service/auth.service.ts
    ├── repositories/auth.repository.ts
    ├── routers/auth.router.ts
    ├── validation/auth.validation.ts
    └── utils/token.utils.ts
    ```
*   **Langkah Pengerjaan Backend:**
    1. Cek `auth.repository.ts` dan Prisma schema, pastikan field `isVerified`, `verificationToken`, dan `tokenExpiresAt` sudah ada di tabel User.
    2. Di `auth.service.ts`, buat logic registrasi. Gunakan **Nodemailer** (lihat `src/config/mailer.ts`) untuk kirim email link verifikasi.
    3. Password wajib di-*hash* pakai `bcryptjs`.
    4. Buat endpoint reset password & verify password. Jangan lupa pakai **Zod** (`auth.validation.ts`) buat mastiin format email valid dan password cukup kuat (misal min. 8 karakter).
    5. Pastikan JWT di-generate dengan benar dan kalau butuh blacklist token (logout/reset), catat di Redis.

### Frontend (Next.js 16 + Zustand + Tailwind 4)
**Target Endpoint API:**
- `POST /api/auth/register`: Mendaftar akun baru (Customer).
- `POST /api/auth/login`: Endpoint Login untuk Customer.
- `POST /api/auth/admin/login`: Endpoint Login khusus untuk Employee.
- `POST /api/auth/verify`: Verifikasi email dengan token.
- `POST /api/auth/forgot-password` & `POST /api/auth/reset-password`: Flow reset password.

*   **Cek Folder Ini:**
    ```text
    src/app/
    └── (auth)/
        ├── login/page.tsx            # Login Customer
        ├── register/page.tsx
        ├── verify/page.tsx
        ├── reset-password/page.tsx
        └── employee/
            └── login/page.tsx        # Login Employee
    
    src/features/auth/
    ├── components/
    │   ├── LoginForm.tsx
    │   └── RegisterForm.tsx
    ├── hooks/useAuth.ts
    ├── service/auth.service.ts      # Zustand untuk auth state
    ├── repository/auth.repository.ts # Panggil apiFetch
    └── validations/auth.schema.ts    # Yup validation schema
    ```
*   **Langkah Pengerjaan Frontend:**
    1. Pastikan halaman auth ada di dalam route group `(auth)` agar tidak ter-*render* bersama Sidebar/Navbar utama (main/dashboard). Tempatkan file login Customer di `src/app/(auth)/login/page.tsx`, dan untuk Employee masukkan ke dalam folder `employee` menjadi `src/app/(auth)/employee/login/page.tsx`.
    2. Gunakan **Formik** dan **Yup** (di folder `validations/`) untuk nge-handle form Login, Register, dan Set Password. Jangan nge-handle state form manual!
    3. Buat UI yang clean dan modern. Pake input & button dari Shadcn. Kasih toast notification (bisa pakai `sonner` atau toast Shadcn) buat ngasih tau "Email verifikasi terkirim!".
    4. Cek `middleware.ts` Next.js, pastikan route protection (nge-cek JWT di cookie) berjalan dengan benar untuk halaman-halaman yang butuh *auth*.

---

## ✅ Acceptance Criteria (Syarat Selesai)

**Backend:**
- [ ] Terdapat dua endpoint login terpisah untuk Customer dan Employee.
- [ ] Terdapat endpoint registrasi yang mengirimkan email verifikasi (hanya valid 1 jam) menggunakan Nodemailer.
- [ ] Terdapat endpoint set-password/verify yang mengecek token dan meng-*hash* password baru menggunakan `bcryptjs`.
- [ ] Endpoint login dan reset-password beroperasi normal dengan pengembalian JWT yang tepat.
- [ ] Tersedia Middleware / *Guard* pada API untuk mencegah akses *unauthorized* dan secara ketat membedakan hak akses Customer vs Employee.

**Frontend:**
- [ ] Terdapat halaman login terpisah untuk Customer dan Employee.
- [ ] Redirect login berfungsi sesuai role (Customer -> Homepage, Employee -> Dashboard).
- [ ] Terdapat Route Protection (Middleware Next.js) yang sukses memblokir Customer dari halaman Dashboard.
- [ ] Form registrasi dan login berjalan sempurna, menampilkan *error messages* jika input tidak valid (menggunakan Formik & Yup).
- [ ] Terdapat notifikasi (toast/alert) saat email verifikasi berhasil dikirim.
- [ ] Jika user belum terverifikasi (dari data sesi login/cookie), tombol aksi krusial (seperti *Add to Cart*) di-*disable* dan rute ke `Profile` / `Cart` otomatis me-*redirect* ke Homepage.
- [ ] Integrasi flow registrasi dan login berjalan mulus menggabungkan *existing code* jika ada.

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
