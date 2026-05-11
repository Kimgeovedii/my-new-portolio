# Issue 1: Homepage & Location-based Store Selection

## 🎯 Objektif
Halo bro! Di task ini, kita mau bikin halaman utama yang nggak cuma cantik secara visual (harus *mobile-first*), tapi juga pintar. Web kita harus bisa minta izin akses lokasi dari user, lalu secara otomatis menampilkan produk-produk dari **toko yang paling dekat** dengan lokasi user tersebut.

**Ingat:** Sebagian kode mungkin udah kamu atau tim buat. Jangan langsung bikin dari awal! Cek dulu komponen atau API yang udah ada, lalu *adjust* supaya memenuhi requirement di bawah ini.

## 📋 Detail Requirement
1. **Homepage UI**:
   - **Navigation bar**: Ada menu-menu utama dan nampilin jumlah barang di *cart* (keranjang).
   - **Hero section**: Berisi banner promosi atau info umum dalam bentuk *carousel*.
   - **Maps section**: Terdapat visualisasi peta interaktif (misal menggunakan Leaflet atau Google Maps) yang menunjukkan lokasi *branch* atau toko terdekat dari posisi user.
   - **Product list**: Menampilkan daftar produk (ingat, stok dan barang yang muncul harus dari toko terdekat).
   - **Footer**: Info tambahan.
2. **Location-based Logic**:
   - Saat pertama kali user buka web, munculkan *prompt* untuk minta izin lokasi (longitude & latitude).
   - Gunakan koordinat itu buat nge-hit API backend untuk cari toko terdekat.
   - Kalau user **nolak** ngasih lokasi, fallback/arahkan data ke toko utama (default store).
   - Kalau jarak user ke toko terdekat ternyata di luar jangkauan maksimal, kasih pesan UI yang ramah, contoh: "Maaf, layanan kami belum menjangkau lokasi kamu. Silakan pilih lokasi lain."

---

## 🛠 Aturan Coding & Struktur Folder

### Backend (Express + Prisma)
Patokan kita: `Router` -> `Controller` -> `Service` -> `Repository`.

**Target Database Schema (`schema.prisma`):**
- `Branch`: Untuk melakukan query lokasi toko terdekat menggunakan fungsi matematis Latitude & Longitude.
- `products` & `branch_inventories`: Untuk menampilkan daftar produk dan stok real-time sesuai dengan Branch (toko) yang terpilih.

*   **Cek Folder Ini:**
    ```text
    src/features/store/
    ├── controllers/store.controller.ts
    ├── service/store.service.ts
    ├── repositories/store.repository.ts
    ├── routers/store.router.ts
    └── validation/store.validation.ts
    ```
*   **Langkah Pengerjaan Backend:**
    1. Cek `store.repository.ts`. Apakah sudah ada fungsi untuk nge-query toko terdekat? (Bisa pakai *Haversine formula* di query Prisma/PostgreSQL). Kalau udah ada, tinggal perbaiki jika kurang pas.
    2. Pastikan ada endpoint `GET /api/stores/nearest` yang nerima `lat` dan `lng` di query params.
    3. Validasi parameter `lat` & `lng` pakai **Zod** di `store.validation.ts`. Jangan taruh logic validasi murni di Controller!
    4. Pastikan Controller cuma parsing request, lalu panggil method di `store.service.ts` (business logic).
    5. Response wajib pakai utilitas `apiResponse.ts` kita: `{ success: true, message: "...", data: {...} }`.

### Frontend (Next.js 16 + Zustand + Tailwind 4)
Patokan kita: `Component` -> `Hook` -> `Service (Zustand)` -> `Repository` -> `apiFetch` -> `Backend`.

**Target Endpoint API:**
- `GET /api/stores/nearest?lat={lat}&lng={lng}`: Mengambil data toko terdekat berdasarkan koordinat user.
- `GET /api/products?branchId={id}`: Mengambil daftar produk berdasarkan toko tersebut.

*   **Cek Folder Ini:**
    ```text
    src/features/home/
    ├── components/
    │   ├── HeroCarousel.tsx
    │   ├── ProductList.tsx
    │   ├── LocationPrompt.tsx
    │   └── NearestStoreMap.tsx
    ├── hooks/useNearestStore.ts
    ├── service/home.service.ts      # Zustand buat simpan state lokasi & data toko
    ├── repository/home.repository.ts # Buat panggil API via apiFetch
    ├── types/home.types.ts
    └── validations/home.schema.ts    # Skema validasi Yup
    ```
*   **Langkah Pengerjaan Frontend:**
    1. Buka `src/app/(main)/page.tsx`. Lihat kode yang udah ada, pastikan struktur layout-nya rapi.
    2. Buat/cek custom hook `useNearestStore.ts` yang isinya memanggil `navigator.geolocation.getCurrentPosition`. 
    3. Data lokasi yang didapat simpan ke dalam Zustand di `home.service.ts`.
    4. Tampilkan komponen UI. Gunakan Shadcn UI (`src/components/ui/`). Kalau butuh button atau dialog, ketik `npx shadcn@latest add button dialog`.
    5. Jangan lupa taruh semua skema validasi frontend di folder `validations/` menggunakan Yup, sesuai pattern coding style kita.
    5. Styling **WAJIB** pakai Tailwind CSS 4. Kasih animasi transisi ringan pakai `framer-motion` di Hero Carousel supaya terlihat estetik dan premium.

---

## ✅ Acceptance Criteria (Syarat Selesai)

**Backend:**
- [ ] Tersedia endpoint `GET /api/stores/nearest` yang menerima query `lat` & `lng` dan mengembalikan data toko terdekat.
- [ ] Terdapat validasi input (Zod) untuk memastikan tipe data `lat` dan `lng` sesuai.
- [ ] Endpoint memberikan respons *graceful fallback* (mengirim toko utama) jika parameter lokasi kosong/tidak valid.

**Frontend:**
- [ ] Browser memunculkan *prompt* izin lokasi otomatis saat Homepage pertama kali diakses.
- [ ] Jika izin lokasi diberikan, UI merender daftar produk sesuai stok dari toko terdekat (hasil pemanggilan API).
- [ ] Terdapat seksi Maps (Peta) yang berhasil me-render lokasi *branch* terdekat secara visual.
- [ ] Jika izin lokasi ditolak, UI menampilkan daftar produk dari toko default (utama) tanpa ada error / *crash*.
- [ ] UI Homepage (Hero Carousel, Product List, Map) harus sudah *responsive* (mobile-first) menggunakan Tailwind CSS 4.
- [ ] Terdapat penanganan *existing code* sehingga tidak merusak fitur lain.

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
