# 📍 Flow: Manajemen Alamat (Multi-Address CRUD)

> **Issue:** 3 — Profile & Address  
> **Trigger:** User buka Tab "Daftar Alamat" di `/profile`

---

## Flow Tambah Alamat

```
User klik "Tambah Alamat" → Modal AddressForm muncul
       ↓
Pilih Provinsi → GET /api/addresses/regions/regencies/{code}
       ↓
Pilih Kota → GET /api/addresses/regions/districts/{code}
       ↓
Pilih Kecamatan → GET /api/addresses/regions/villages/{code}
       ↓
Pin lokasi di peta Leaflet (AddressMap.tsx)
  → lat/long otomatis terisi
       ↓
Isi detail: label, penerima, telepon, catatan
       ↓
Yup validation → Submit
       ↓
POST /api/addresses → Simpan ke DB → Refresh list
```

## Flow Edit Alamat

```
Klik edit pada alamat → Modal pre-filled → PATCH /api/addresses/:id
```

## Flow Set Alamat Utama

```
Klik "Set Utama" → PATCH /api/addresses/:id/primary
  ↓
Backend: Set isPrimary=false untuk semua alamat user
  → Set isPrimary=true untuk alamat terpilih
```

## Flow Hapus Alamat

```
Klik hapus → Confirmation dialog → DELETE /api/addresses/:id
```

## API Endpoints

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| `GET` | `/api/addresses` | List alamat user |
| `POST` | `/api/addresses` | Tambah alamat |
| `PATCH` | `/api/addresses/:id` | Edit alamat |
| `DELETE` | `/api/addresses/:id` | Hapus alamat |
| `PATCH` | `/api/addresses/:id/primary` | Set utama |
| `GET` | `/api/addresses/regions/:type` | Data wilayah |
| `GET` | `/api/addresses/geocoding/search` | Geocoding |
| `GET` | `/api/addresses/geocoding/reverse` | Reverse geocoding |

## Komponen

| File | Fungsi |
|------|--------|
| `AddressTab.tsx` | List alamat + tombol aksi |
| `AddressForm.tsx` | Form CRUD (19KB, dropdown cascade) |
| `AddressMap.tsx` | Leaflet map picker |
