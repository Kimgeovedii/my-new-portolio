# 🛒 Alfatihah Online Grocery — Feature 1 Presentation

> **Project:** Final Project Purwadhika — Online Grocery Web Application  
> **Team Feature:** Feature 1 — User Foundation & Store Infrastructure  
> **Tech Stack:** Next.js 16 + Express.js 5 + Prisma 7 + PostgreSQL + Redis + Tailwind CSS 4

---

## 📌 Gambaran Umum Project

**Alfatihah Online Grocery** adalah aplikasi e-commerce berbasis web untuk belanja kebutuhan sehari-hari secara online. Aplikasi ini memiliki sistem **multi-branch** (banyak cabang toko) yang memungkinkan pengiriman dari toko terdekat ke lokasi pelanggan.

### Arsitektur Aplikasi

```
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                         │
│          Next.js 16 + Tailwind CSS 4               │
│   Component → Hook → Service (Zustand) → Repository│
│                    → apiFetch → Backend             │
└──────────────────────┬──────────────────────────────┘
                       │ REST API
┌──────────────────────▼──────────────────────────────┐
│                    BACKEND                          │
│              Express.js 5 + TypeScript              │
│     Router → Controller → Service → Repository      │
│                       ↓                             │
│              Prisma ORM → PostgreSQL                │
│              Redis (Session Blacklist)               │
└─────────────────────────────────────────────────────┘
```

### Database Schema (Model Utama Feature 1)

| Model            | Fungsi                                        |
|------------------|-----------------------------------------------|
| `User`           | Data pengguna, auth, verifikasi email, role   |
| `Token`          | Session multi-device, refresh token, device info |
| `Branch`         | Data toko/cabang, koordinat, slug             |
| `BranchSchedule` | Jadwal operasional toko per hari              |
| `Employee`       | Data karyawan (Super Admin / Store Admin)      |
| `Address`        | Multi-alamat pengiriman user                  |

### Role System

| Role          | Akses                              |
|---------------|-------------------------------------|
| `CUSTOMER`    | Homepage, Profile, Cart, Order      |
| `EMPLOYEE` → `STORE_ADMIN` | Dashboard toko yang di-assign |
| `EMPLOYEE` → `SUPER_ADMIN` | Full dashboard, kelola semua toko & akun |

---

## 🏠 Issue 1: Homepage & Location-based Store Selection

### Objektif
Membangun halaman utama yang **pintar** — mampu mendeteksi lokasi user dan menampilkan produk dari **toko terdekat** secara otomatis.

### Yang Sudah Dikerjakan

#### Frontend — Homepage (`src/features/home/`)

| Komponen | File | Fungsi |
|----------|------|--------|
| `HomePageView` | `components/HomePageView.tsx` | Orchestrator utama halaman Home |
| `HeroCarousel` | `components/HeroCarousel.tsx` | Banner promosi animasi (Framer Motion) dengan auto-slide 5 detik |
| `LocationPrompt` | `components/LocationPrompt.tsx` | Prompt izin lokasi browser |
| `NearestStoreMap` | `components/NearestStoreMap.tsx` | Peta interaktif Leaflet dengan filter lokasi |
| `ProductList` | `components/ProductList.tsx` | Daftar produk dari toko terdekat |
| `ProductCardItem` | `components/ProductCardItem.tsx` | Card produk individual |
| `MapLocationFilter` | `components/MapLocationFilter.tsx` | Filter toko berdasarkan Provinsi/Kota/Kecamatan |
| `StoreInfoModal` | `components/StoreInfoModal.tsx` | Modal info detail toko di peta |
| `ExclusiveVoucher` | `components/ExclusiveVoucher.tsx` | Tampilan voucher eksklusif |

**Hooks yang dibuat:**
- `useNearestStore.ts` — Hook untuk `navigator.geolocation` dan fetch toko terdekat
- `useNearestStoreMap.ts` — Hook untuk interaksi peta dan filter lokasi
- `useLeafletMap.ts` — Hook untuk konfigurasi Leaflet map

**State Management:** Zustand store di `home.service.ts` menyimpan state lokasi user, data toko terdekat, dan semua branch.

#### Backend — Nearest Store API (`src/features/branch/`)

**Endpoint yang tersedia:**

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/branches/nearest?lat=&lng=` | Cari toko terdekat (Haversine) |
| `GET` | `/api/branches` | Daftar semua branch (pagination) |
| `GET` | `/api/branches/:slug` | Detail branch by slug |

- Validasi parameter `lat` & `lng` menggunakan **Zod** (`NearestBranchQuerySchema`)
- Fallback ke toko default jika lokasi tidak tersedia
- Slug-based routing untuk SEO-friendly URL

### 📄 Flow Diagram Detail

> **Lihat:** [flow-1-homepage-location.md](flows/flow-1-homepage-location.md)

---

## 🔐 Issue 2: User Authentication System

### Objektif
Membangun sistem autentikasi lengkap: registrasi, verifikasi email, login, reset password, dan Google OAuth.

### Yang Sudah Dikerjakan

#### Backend — Auth System (`src/features/auth/`)

**Endpoint lengkap:**

| Method | Endpoint | Fungsi | Rate Limit |
|--------|----------|--------|------------|
| `POST` | `/api/auth/register` | Registrasi (email only, tanpa password) | 5x/jam |
| `POST` | `/api/auth/verify-set-password` | Verifikasi + set password | - |
| `POST` | `/api/auth/verify-email-only` | Verifikasi email saja (change email) | - |
| `POST` | `/api/auth/resend-verification` | Kirim ulang email verifikasi | 1x/menit |
| `POST` | `/api/auth/login` | Login Customer | Rate limited |
| `POST` | `/api/auth/login/employee` | Login Employee (terpisah!) | Rate limited |
| `POST` | `/api/auth/google` | Google OAuth Login | - |
| `POST` | `/api/auth/reset-password` | Request reset password | 1x/menit |
| `POST` | `/api/auth/confirm-reset-password` | Konfirmasi reset password | - |
| `POST` | `/api/auth/refresh` | Refresh token | 10x/15min |
| `POST` | `/api/auth/logout` | Logout (🔒 protected) | - |
| `GET`  | `/api/auth/me` | Get current user (🔒 protected) | - |
| `POST` | `/api/auth/revoke-all` | Revoke semua sesi (🔒 protected) | - |

**Fitur keamanan yang diimplementasikan:**
- ✅ Password di-hash dengan **bcryptjs** (salt round 10)
- ✅ Token verifikasi email berlaku **1 jam** (crypto.randomBytes)
- ✅ JWT Access Token + Refresh Token dengan **sessionId** unik (uuid)
- ✅ Redis-based token blacklist untuk logout/revoke
- ✅ Rate limiting pada endpoint sensitif (login, register, resend)
- ✅ Endpoint login **terpisah** untuk Customer dan Employee
- ✅ Google OAuth integration (verify token dari Google)
- ✅ Referral code system saat registrasi
- ✅ Nodemailer untuk pengiriman email (HTML template)
- ✅ Remember Me: sesi 30 hari vs 1 hari

#### Backend — Middleware (`src/middleware/`)

| File | Fungsi |
|------|--------|
| `auth.middleware.ts` | Verifikasi JWT + cek Redis blacklist |
| `role.middleware.ts` | RBAC — cek role Employee (SUPER_ADMIN/STORE_ADMIN) |
| `verified.middleware.ts` | Cek apakah email sudah diverifikasi |
| `rate-limiter.middleware.ts` | Rate limiting global |
| `uploader.middleware.ts` | Multer file upload config |
| `validate.ts` | Zod validation middleware |

#### Frontend — Auth Pages (`src/app/(auth)/`)

| Halaman | Route | Komponen |
|---------|-------|----------|
| Login Customer | `/login` | `LoginForm.tsx` |
| Login Employee | `/login/employee` | (via LoginForm) |
| Register | `/register` | `RegisterForm.tsx` |
| Verify Email | `/verify-email` | `VerifyEmailForm.tsx` |
| Reset Password | `/reset-password` | `ResetPasswordForm.tsx` |
| Confirm Reset | `/confirm-reset-password` | `ConfirmResetPasswordForm.tsx` |

**Next.js Middleware** (`src/middleware.ts`) menangani:
- ✅ Route protection — redirect ke login jika belum auth
- ✅ Role-based guarding (Customer ↛ Dashboard, Employee ↛ Cart/Checkout)
- ✅ Redirect logged-in user dari halaman auth
- ✅ Verified-only route (Profile, Cart hanya untuk user terverifikasi)
- ✅ Redirect sesuai role (Customer → Homepage, Employee → Dashboard)

### 📄 Flow Diagram Detail

> **Lihat:**
> - [flow-2-registrasi.md](flows/flow-2-registrasi.md) — Flow Registrasi + Verifikasi Email
> - [flow-3-login.md](flows/flow-3-login.md) — Flow Login (Customer, Employee, Google OAuth)
> - [flow-4-reset-password.md](flows/flow-4-reset-password.md) — Flow Reset Password

---

## 👤 Issue 3: User Profile, Address & Shipping Cost

### Objektif
Manajemen profil user dan multi-alamat pengiriman dengan integrasi geocoding.

### Yang Sudah Dikerjakan

#### Backend — User Profile (`src/features/user/`)

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/users/profile` | Get profil user (🔒) |
| `PATCH` | `/api/users/profile` | Update nama/username (🔒) |
| `PATCH` | `/api/users/avatar` | Upload foto profil via Multer (🔒) |
| `PATCH` | `/api/users/password` | Ganti password (🔒) |
| `PATCH` | `/api/users/email` | Ganti email + kirim re-verifikasi (🔒) |

**Upload Avatar:**
- Menggunakan **Multer** middleware
- Upload ke **Cloudinary** (CDN)
- Validasi format file (.jpg, .jpeg, .png, .gif) dan max size 1MB

#### Backend — Address (`src/features/address/`)

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/addresses` | Daftar alamat user (🔒) |
| `POST` | `/api/addresses` | Tambah alamat baru (🔒) |
| `PATCH` | `/api/addresses/:id` | Update alamat (🔒) |
| `DELETE` | `/api/addresses/:id` | Hapus alamat (🔒) |
| `PATCH` | `/api/addresses/:id/primary` | Set alamat utama (🔒) |
| `GET` | `/api/addresses/regions/:type` | Data wilayah Indonesia |
| `GET` | `/api/addresses/geocoding/search` | Geocoding search |
| `GET` | `/api/addresses/geocoding/reverse` | Reverse geocoding |

#### Frontend — Profile Page (`src/features/profile/`)

Halaman `/profile` memiliki **5 tab** navigasi:

| Tab | Komponen | Fungsi |
|-----|----------|--------|
| Personal Info | `PersonalInfoForm.tsx` | Edit nama, username |
| Security | `ChangePasswordForm.tsx` | Ganti password |
| Email Settings | `ChangeEmailForm.tsx` | Ganti email + re-verifikasi |
| Daftar Alamat | `AddressTab.tsx` + `AddressForm.tsx` | CRUD alamat + peta |
| Perangkat Aktif | `ActiveSessions.tsx` | Manajemen sesi (Issue 5) |

**Komponen pendukung:**
- `AvatarUpload.tsx` — Upload foto profil dengan preview
- `AddressMap.tsx` — Leaflet map picker untuk alamat
- `AddressForm.tsx` — Form lengkap dengan dropdown Provinsi/Kota/Kecamatan/Kelurahan

### 📄 Flow Diagram Detail

> **Lihat:**
> - [flow-5-profile-management.md](flows/flow-5-profile-management.md) — Flow Update Profile, Avatar, Password, Email
> - [flow-6-address-management.md](flows/flow-6-address-management.md) — Flow CRUD Alamat + Map Picker

---

## 🏪 Issue 4: Branch Management (Super Admin Dashboard)

### Objektif
Dashboard CRUD toko/cabang untuk Super Admin, termasuk koordinat lokasi, jadwal operasional, dan assign admin toko.

### Yang Sudah Dikerjakan

#### Backend — Branch Admin (`src/features/branch/`)

Semua endpoint di-protect dengan `authMiddleware` + `roleMiddleware([SUPER_ADMIN])`.

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/admin/branches` | List branch (pagination, filter, sort) |
| `POST` | `/api/admin/branches` | Buat branch baru |
| `GET` | `/api/admin/branches/:id` | Detail branch |
| `PUT` | `/api/admin/branches/:id` | Update branch |
| `DELETE` | `/api/admin/branches/:id` | Hapus branch |
| `PATCH` | `/api/admin/branches/:id/set-default` | Set toko default |
| `GET` | `/api/admin/branches/:branchId/schedules` | Get jadwal toko |
| `POST` | `/api/admin/branches/:branchId/schedules` | Tambah jadwal |
| `PUT` | `/api/admin/branches/schedules/:scheduleId` | Update jadwal |
| `DELETE` | `/api/admin/branches/schedules/:scheduleId` | Hapus jadwal |
| `PATCH` | `/api/admin/branches/:branchId/assign-admin` | Assign admin ke toko |
| `PATCH` | `/api/admin/branches/employees/:employeeId/unassign` | Unassign employee |
| `GET` | `/api/admin/branches/employees/store-admins` | List Store Admin tersedia |
| `GET` | `/api/admin/branches/employees` | List semua employee |
| `POST` | `/api/admin/branches/employees` | Buat employee baru |

#### Frontend — Branch Management (`src/features/branch-management/`)

**19 komponen** yang sudah dibuat:

| Komponen | Fungsi |
|----------|--------|
| `BranchManagementPage` | Halaman utama management |
| `BranchTable` + `BranchTableRow` | Tabel data dengan server-side pagination |
| `BranchFormDialog` | Form tambah/edit branch (Shadcn Dialog) |
| `BranchMapPicker` | Map picker untuk koordinat toko (Leaflet) |
| `BranchDetailPage` + `BranchDetailHeader` | Halaman detail toko |
| `BranchInfoCard` | Card info ringkas toko |
| `BranchScheduleDialog` + `BranchScheduleCard` | CRUD jadwal operasional (SUN-SAT, HH:mm) |
| `AssignAdminDialog` + `AssignEmployeeDialog` | Assign Store Admin ke toko |
| `BranchAdminsDialog` | Lihat admin yang di-assign |
| `DeleteBranchDialog` | Konfirmasi hapus toko |
| `SetDefaultBranchDialog` | Set toko default |
| `EmployeeCard` + `EmployeeList` + `EmployeeFormDialog` | Kelola employee |
| `BranchHeader` | Header halaman branch |

**State Management:** Zustand store `branch-admin.service.ts` (10KB) mengelola state CRUD branch, employee, dan schedule.

**Route:** `/dashboard/branches` dan `/dashboard/branches/[id]` (detail page)

### 📄 Flow Diagram Detail

> **Lihat:** [flow-7-branch-management.md](flows/flow-7-branch-management.md) — Flow CRUD Branch, Schedule, Employee Assign

---

## 📱 Issue 5: Multi-Device Session Management

### Objektif
Sistem keamanan multi-device login dengan fitur melihat perangkat aktif dan remote logout.

### Yang Sudah Dikerjakan

#### Backend — Session (`src/features/session/`)

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/sessions/active` | Daftar perangkat aktif (🔒) |
| `DELETE` | `/api/sessions/:sessionId` | Revoke sesi perangkat (🔒) |

**Mekanisme Session:**
- Setiap login generate **sessionId** unik (UUID v4)
- SessionId di-embed dalam JWT payload
- Info device di-parse menggunakan **ua-parser-js** (OS, Browser)
- IP Address dicatat dari request
- Revoke menggunakan **Redis blacklist** — performa cepat
- Auth middleware mengecek blacklist setiap request

#### Tabel `Token` di Database

```prisma
model Token {
  id        String   @id @default(uuid())
  token     String   @unique          // Refresh token
  userId    String                    // Relasi ke User
  deviceId  String?                   // Device identifier
  device    String?                   // User-Agent string
  ip        String?                   // IP Address
  createdAt DateTime @default(now())
  expiredAt DateTime                  // Masa berlaku
  user      User     @relation(...)
}
```

#### Frontend — Session UI (`src/features/profile/components/`)

| Komponen | Fungsi |
|----------|--------|
| `ActiveSessions.tsx` | List perangkat aktif + pagination |
| `SessionItem.tsx` | Card per perangkat (ikon OS, browser, IP, waktu) |
| `RevokeSessionDialog.tsx` | Konfirmasi logout remote |

**Zustand Store:** `session.service.ts` mengelola fetch sessions, revoke session, dan pagination state.

### 📄 Flow Diagram Detail

> **Lihat:** [flow-8-session-management.md](flows/flow-8-session-management.md) — Flow Multi-Device Login & Remote Logout

---

## 🏗️ Arsitektur & Standar Kode

### Backend Pattern (Clean Architecture)

```
Router          → Definisi endpoint + middleware
     ↓
Controller      → Parse request, panggil service
     ↓
Service         → Business logic utama
     ↓
Repository      → Query database (Prisma)
     ↓
Validation      → Zod schema (server-side)
```

### Frontend Pattern

```
Page (App Router) → Render komponen utama
     ↓
Component          → UI + event handling
     ↓
Hook               → Custom logic + side effects
     ↓
Service (Zustand)  → Global state management
     ↓
Repository         → API call via apiFetch/axios
     ↓
Validation         → Yup + Formik (client-side)
```

### Tech Stack Detail

| Layer | Teknologi |
|-------|-----------|
| Frontend Framework | Next.js 16 (App Router) |
| UI Library | Shadcn UI + Radix UI |
| Styling | Tailwind CSS 4 |
| Animasi | Framer Motion |
| State Management | Zustand 5 |
| Form Handling | Formik + Yup |
| Maps | Leaflet + React-Leaflet |
| HTTP Client | Axios |
| Backend Framework | Express.js 5 |
| ORM | Prisma 7 |
| Database | PostgreSQL |
| Cache/Session | Redis (ioredis) |
| Auth | JWT (jsonwebtoken) + bcryptjs |
| Email | Nodemailer |
| File Upload | Multer → Cloudinary |
| OAuth | Google OAuth (@react-oauth/google) |
| API Validation | Zod 4 |
| Rate Limiting | express-rate-limit |
| User-Agent Parsing | ua-parser-js |
| Payment Gateway | Midtrans |

---

## 🔒 Keamanan yang Diimplementasikan

| Aspek | Implementasi |
|-------|-------------|
| Password Hashing | bcryptjs (salt 10) |
| Token Blacklist | Redis-based blacklist |
| Rate Limiting | Register (5/jam), Login, Resend (1/menit), Refresh (10/15min) |
| RBAC | Middleware role check (SUPER_ADMIN, STORE_ADMIN) |
| Route Protection | Next.js middleware + Express auth middleware |
| CORS | Configured via cors middleware |
| Helmet | HTTP security headers |
| Input Validation | Zod (server) + Yup (client) |
| File Validation | Multer: format + size limit (1MB) |
| Session Security | SessionId di JWT + Redis blacklist check per request |
| Token Expiry | Verification 1 jam, Access Token short-lived, Refresh Token rotated |

---

## 📊 Ringkasan Pencapaian

| Issue | Status | Highlight |
|-------|--------|-----------|
| Issue 1 — Homepage & Location | ✅ Selesai | Peta Leaflet interaktif, geolocation, filter wilayah, toko terdekat |
| Issue 2 — Auth System | ✅ Selesai | Login terpisah, Google OAuth, email verification, reset password, RBAC |
| Issue 3 — Profile & Address | ✅ Selesai | 5-tab profile, avatar upload, multi-alamat, geocoding, map picker |
| Issue 4 — Branch Management | ✅ Selesai | 19 komponen, CRUD branch + schedule + employee, map picker, pagination |
| Issue 5 — Session Management | ✅ Selesai | Multi-device login, device tracking, remote logout, Redis blacklist |

### Jumlah File yang Dikerjakan

| Area | Jumlah Komponen/File |
|------|---------------------|
| Frontend Home | 11 komponen + 3 hooks + 1 service |
| Frontend Auth | 5 komponen + hooks + service + validations |
| Frontend Profile | 11 komponen + hooks + 3 services |
| Frontend Branch Mgmt | 19 komponen + hooks + service |
| Backend Auth | Controller + Service + Repository + 7 middleware |
| Backend Branch | 2 routers + controllers + services + repositories |
| Backend User/Address | Controllers + services + repositories |
| Backend Session | Controller + service + repository |

---

## 🎯 Standar Evaluasi yang Dipenuhi

- ✅ **Validasi Ganda** — Zod (server) + Yup/Formik (client)
- ✅ **Responsive UI** — Mobile-first dengan Tailwind CSS 4
- ✅ **Server-side Pagination** — Semua list diproses di server
- ✅ **Clean Code** — Arsitektur modular, file < 200 baris, function < 15 baris
- ✅ **Animasi & UX** — Framer Motion di Carousel, transisi halaman, glassmorphism
- ✅ **Confirmation Dialog** — Semua aksi krusial (hapus, logout) punya konfirmasi
- ✅ **Error Handling** — Toast notification, error boundary, graceful fallback
- ✅ **Keamanan** — Rate limiting, RBAC, token blacklist, password hashing

---

*Dokumen ini dibuat sebagai materi presentasi Feature 1 — Alfatihah Online Grocery Web App*  
*Generated: May 2026*
