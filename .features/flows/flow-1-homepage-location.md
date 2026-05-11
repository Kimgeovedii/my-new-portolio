# 🏠 Flow: Homepage & Location-based Store Selection

> **Issue:** 1 — Homepage & Location  
> **Trigger:** User mengakses halaman utama (`/homepage`)

---

## Flow Utama — Deteksi Lokasi & Tampilkan Produk Terdekat

```
User buka Homepage
       ↓
Browser minta izin lokasi (navigator.geolocation)
       ↓
  ┌────┴─────┐
  ↓          ↓
IZINKAN    TOLAK
  ↓          ↓
Kirim lat/lng    Fallback ke
ke API nearest   toko default
  ↓              ↓
Tampilkan produk dari toko terdekat
       ↓
Render Peta Leaflet + Product List
```

---

## Detail Step-by-Step

### 1. User Membuka Homepage
- Komponen `HomePageView.tsx` di-mount
- `useEffect` memanggil `fetchAllBranches()` dan `fetchNearestBranch()`
- Zustand store (`home.service.ts`) mengelola state

### 2. Browser Minta Izin Lokasi
- Komponen `LocationPrompt.tsx` memanggil `navigator.geolocation.getCurrentPosition`
- Hook `useNearestStore.ts` menangani logic geolocation

### 3a. Lokasi Diizinkan
```
navigator.geolocation.getCurrentPosition()
       ↓
Dapat koordinat (lat, lng)
       ↓
Simpan ke Zustand (userCoords)
       ↓
GET /api/branches/nearest?lat={lat}&lng={lng}
       ↓
Backend: Haversine formula → cari branch terdekat
       ↓
Return branch + produk → render ProductList
```

### 3b. Lokasi Ditolak
```
GeolocationPositionError (PERMISSION_DENIED)
       ↓
Fallback → GET /api/branches/nearest (tanpa params)
       ↓
Backend: Return toko default (isDefault: true)
       ↓
Tampilkan produk dari toko default
```

### 4. Render Peta Interaktif
```
NearestStoreMap.tsx
       ↓
Load Leaflet (dynamic import, SSR disabled)
       ↓
Render markers semua branch di peta
       ↓
Highlight branch terdekat / toko terpilih
       ↓
User klik marker → StoreInfoModal muncul
```

### 5. Filter Toko by Wilayah
```
User buka filter panel (MapLocationFilter.tsx)
       ↓
Pilih Provinsi → fetch Kota (API wilayah)
       ↓
Pilih Kota → fetch Kecamatan
       ↓
Klik "Cari" → geocoding → update peta ke lokasi baru
       ↓
GET /api/branches/nearest?lat={newLat}&lng={newLng}
       ↓
Update produk sesuai toko terdekat dari lokasi baru
```

---

## Komponen yang Terlibat

| Layer | File | Fungsi |
|-------|------|--------|
| Page | `src/app/(main)/homepage/page.tsx` | Entry point |
| View | `HomePageView.tsx` | Orchestrator |
| UI | `HeroCarousel.tsx` | Banner promosi (Framer Motion) |
| UI | `LocationPrompt.tsx` | Prompt izin lokasi |
| UI | `NearestStoreMap.tsx` | Peta Leaflet interaktif |
| UI | `ProductList.tsx` | Daftar produk |
| UI | `MapLocationFilter.tsx` | Filter wilayah |
| UI | `StoreInfoModal.tsx` | Detail toko di peta |
| Hook | `useNearestStore.ts` | Geolocation logic |
| Hook | `useNearestStoreMap.ts` | Interaksi peta |
| Store | `home.service.ts` | Zustand state |
| Repo | `home.repository.ts` | API calls |
| API | `GET /api/branches/nearest` | Toko terdekat |
| API | `GET /api/branches` | Semua branch |

---

## Validasi

| Sisi | Teknologi | Detail |
|------|-----------|--------|
| Backend | Zod (`NearestBranchQuerySchema`) | Validasi `lat` & `lng` sebagai number |
| Frontend | Yup (`home.schema.ts`) | Validasi input filter lokasi |
