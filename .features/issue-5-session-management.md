# Issue 5: Multi-Device Session & User Management

## 🎯 Objektif
Halo tim! Karena *Auth System* (Issue 2) sudah cukup padat, kita pisahkan fitur **Manajemen Sesi Multi-Device** ke dalam Issue 5. Di sini, kita ingin memberikan kontrol keamanan lebih kepada user. User (baik Customer maupun Employee) diperbolehkan login dari banyak device secara bersamaan. Tapi, mereka juga harus bisa melihat *list* device yang sedang aktif dan mematikan (logout) sesi device tersebut secara *remote*.

## 📋 Detail Requirement
1. **Multi-Device Login**:
   - Sistem harus mengizinkan satu akun login di berbagai browser atau perangkat (HP, Laptop) tanpa memutus sesi di perangkat lain secara otomatis.
   - Setiap kali user login, sistem menghasilkan `sessionId` yang unik dan menyimpannya.
2. **Active Sessions Dashboard**:
   - Buat halaman/tab khusus (bisa ditaruh di dalam menu Profile) bernama "Perangkat Aktif".
   - Menampilkan daftar device yang sedang login menggunakan akun tersebut.
   - Informasi yang wajib tampil: Jenis Perangkat/OS (misal: Windows, Android), Browser (Chrome, Safari), IP Address, dan Tanggal Login.
   - Tandai device mana yang sedang dipakai saat ini (*Current Device*).
3. **Remote Logout (Revoke Session)**:
   - Di daftar perangkat aktif tersebut, sediakan tombol **"Logout"** untuk setiap device (kecuali *Current Device* atau sediakan juga "Logout All Other Devices").
   - Jika tombol diklik, sesi di device tersebut akan dicabut (token masuk *blacklist*). Sehingga saat user di device tersebut mencoba mengakses halaman web atau memanggil API, mereka akan otomatis ter-logout ke halaman login.

---

## 🛠 Aturan Coding & Struktur Folder

### Backend (Express + Prisma + Redis)
**Target Database Schema (`schema.prisma`):**
- `Token`: Pada schema Prisma kita, informasi *device*, *IP Address*, dan sesi disimpan pada tabel `Token`. Ini yang menjadi tumpuan utama fitur "Session Management" kita.

*   **Cek/Buat Folder Ini:**
    ```text
    src/features/session/ (atau bisa digabungkan di module user/auth, sesuaikan diskusi tim)
    ├── controllers/session.controller.ts
    ├── service/session.service.ts
    ├── routers/session.router.ts
    └── utils/user-agent.parser.ts
    ```
*   **Langkah Pengerjaan Backend:**
    1. Pastikan saat fungsi Login dieksekusi, backend menyimpan informasi sesi ke *Database* (buat tabel `Session` yang berelasi ke `User`) atau ke **Redis**. Simpan atribut `userAgent` dan `ip`.
    2. Modifikasi struktur JWT untuk memuat `sessionId`.
    3. Middleware Auth harus mengecek apakah `sessionId` yang ada di dalam token masih aktif (belum di-*revoke*). Jika sudah di-*revoke*, kembalikan status `401 Unauthorized`.
    4. Buat endpoint `GET /api/sessions/active` untuk mengambil daftar sesi user yang sedang request.
    5. Buat endpoint `DELETE /api/sessions/:sessionId` untuk mencabut (me-revoke) sesi. Agar performa API tetap cepat, gunakan **Redis** untuk mengelola *Blacklist Token/Session*.

### Frontend (Next.js 16 + Zustand + Tailwind 4)
**Target Endpoint API:**
- `GET /api/sessions/active`: Mendapatkan daftar *device* / *token* aktif yang dimiliki oleh *user* tersebut.
- `DELETE /api/sessions/:tokenId`: Mencabut (logout) token/sesi secara spesifik dari daftar perangkat.

*   **Cek/Buat Folder Ini:**
    ```text
    src/features/profile/components/
    ├── ActiveSessions.tsx
    ├── SessionItem.tsx
    └── RevokeSessionDialog.tsx
    ```
*   **Langkah Pengerjaan Frontend:**
    1. Tambahkan tab atau seksi baru di halaman Profil untuk menaruh komponen `ActiveSessions.tsx`.
    2. Buat UI *List* yang menarik (misal pakai *Card* dari Shadcn). Berikan *icon* yang sesuai berdasarkan *User Agent* (contoh: ikon Laptop jika OS Windows/Mac, ikon HP jika Android/iOS).
    3. Buat *Confirmation Dialog* (Shadcn `AlertDialog`) saat user mengklik tombol Logout pada salah satu device.
    4. Tangani respons API. Jika sukses me-revoke, *refresh* data menggunakan state management (Zustand) agar device tersebut hilang dari daftar.

---

## ✅ Acceptance Criteria (Syarat Selesai)

**Backend:**
- [ ] Terdapat API `GET` untuk mengambil daftar sesi/perangkat aktif berdasarkan akun yang sedang login.
- [ ] Terdapat API `DELETE` untuk me-*revoke* (logout) sesi dari perangkat tertentu.
- [ ] Middleware Auth berhasil mendeteksi dan menolak token dari sesi yang sudah di-*revoke* (menggunakan Redis Blacklist).

**Frontend:**
- [ ] User bisa melihat daftar perangkat beserta info OS/Browser, IP, dan Waktu di halaman pengaturan/profil.
- [ ] Menampilkan penanda "Perangkat Saat Ini" (*Current Device*).
- [ ] Terdapat fitur Logout untuk perangkat lain dan daftar akan ter-*refresh* otomatis setelah berhasil.
- [ ] Memiliki konfirmasi sebelum logout perangkat dilakukan.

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
