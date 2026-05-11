# 🏪 Flow: Branch Management (Super Admin)

> **Issue:** 4 — Store Management  
> **Trigger:** Super Admin akses `/dashboard/branches`

---

## Flow CRUD Branch

```
Super Admin → /dashboard/branches
       ↓
GET /api/admin/branches?page=1&limit=10&search=
       ↓
Render BranchTable (server-side pagination)
       ↓
  ┌──────┬──────────┬────────────┬──────────────┐
  ↓      ↓          ↓            ↓              ↓
Tambah  Edit     Hapus       Set Default   Lihat Detail
  ↓      ↓     (confirm)     (confirm)        ↓
Dialog  Dialog  DELETE API   PATCH API    /branches/[id]
```

## Flow Tambah Branch

```
Klik "Tambah" → BranchFormDialog muncul
       ↓
Input: nama toko, alamat, kota, provinsi
       ↓
BranchMapPicker → klik peta → lat/long terisi
       ↓
Input: max delivery distance, status aktif
       ↓
Formik + Yup validation → Submit
       ↓
POST /api/admin/branches
       ↓
Backend: generate slug dari nama toko → simpan DB
       ↓
Refresh tabel
```

## Flow Kelola Jadwal Toko

```
Detail page → BranchScheduleCard
       ↓
Klik "Tambah Jadwal" → BranchScheduleDialog
       ↓
Pilih hari (SUN-SAT) + input jam buka/tutup (HH:mm)
       ↓
POST /api/admin/branches/:branchId/schedules
       ↓
Validasi Zod: format HH:mm ketat
       ↓
Simpan → refresh list jadwal
```

## Flow Assign Store Admin

```
Detail page → Klik "Assign Admin"
       ↓
AssignAdminDialog → GET /api/admin/branches/employees/store-admins
       ↓
Tampilkan dropdown Store Admin yang tersedia
       ↓
Pilih admin → PATCH /api/admin/branches/:branchId/assign-admin
       ↓
Employee.branchId = branchId → refresh
```

## Flow Kelola Employee

```
Klik "Employees" → EmployeeList
       ↓
GET /api/admin/branches/employees
       ↓
  ├── Tambah: EmployeeFormDialog → POST /api/admin/branches/employees
  ├── Unassign: PATCH /api/admin/branches/employees/:id/unassign
  └── Lihat detail: EmployeeCard
```

## Proteksi Akses

```
Semua endpoint /api/admin/branches/*
       ↓
authMiddleware (verify JWT)
       ↓
roleMiddleware([SUPER_ADMIN])
       ↓
Bukan SUPER_ADMIN? → 403 Forbidden
```

## API Endpoints

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET/POST` | `/api/admin/branches` | List & Create |
| `GET/PUT/DELETE` | `/api/admin/branches/:id` | Read/Update/Delete |
| `PATCH` | `/api/admin/branches/:id/set-default` | Set default |
| `GET/POST` | `/api/admin/branches/:id/schedules` | Jadwal |
| `PUT/DELETE` | `/api/admin/branches/schedules/:id` | Edit/Hapus jadwal |
| `PATCH` | `/api/admin/branches/:id/assign-admin` | Assign admin |
| `GET/POST` | `/api/admin/branches/employees` | List/Create employee |

## Komponen (19 total)

| Komponen | Fungsi |
|----------|--------|
| `BranchManagementPage` | Halaman utama |
| `BranchTable` + `BranchTableRow` | Tabel + pagination |
| `BranchFormDialog` | Form CRUD branch |
| `BranchMapPicker` | Map picker Leaflet |
| `BranchDetailPage` | Halaman detail |
| `BranchScheduleDialog` | CRUD jadwal |
| `AssignAdminDialog` | Assign admin |
| `DeleteBranchDialog` | Konfirmasi hapus |
| `EmployeeList` + `EmployeeFormDialog` | Kelola employee |
