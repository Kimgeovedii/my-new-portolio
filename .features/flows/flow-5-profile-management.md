# 👤 Flow: Profile Management

> **Issue:** 3 — Profile & Address  
> **Trigger:** User akses `/profile`

---

## Flow Update Personal Info

```
User → Tab "Personal Info" → edit nama/username
  ↓
Formik + Yup validation → submit
  ↓
PATCH /api/users/profile → Update DB → Toast sukses
```

## Flow Upload Avatar

```
Klik foto profil → pilih file
  ↓
Validasi client: format (.jpg/.png/.gif) + max 1MB
  ↓
PATCH /api/users/avatar (multipart/form-data)
  ↓
Multer validasi → Upload Cloudinary → Simpan URL ke DB
```

## Flow Ganti Password

```
Tab "Security" → input password lama + baru
  ↓
PATCH /api/users/password
  ↓
bcrypt.compare(old) → bcrypt.hash(new) → Update DB
```

## Flow Ganti Email

```
Tab "Email Settings" → input email baru
  ↓
PATCH /api/users/email
  ↓
Simpan ke newEmail + unverify + kirim email verifikasi
  ↓
User klik link → POST /verify-email-only
  ↓
Update email + re-verify
```

## Tab Navigation

```
/profile
  ├── Tab 1: Personal Info    → PersonalInfoForm.tsx
  ├── Tab 2: Security         → ChangePasswordForm.tsx
  ├── Tab 3: Email Settings   → ChangeEmailForm.tsx
  ├── Tab 4: Daftar Alamat    → AddressTab.tsx (→ flow-6)
  └── Tab 5: Perangkat Aktif  → ActiveSessions.tsx (→ flow-8)
```

## Komponen

| Layer | File | Fungsi |
|-------|------|--------|
| View | `ProfileView.tsx` | Tab navigation |
| UI | `AvatarUpload.tsx` | Upload foto |
| UI | `PersonalInfoForm.tsx` | Edit nama |
| UI | `ChangePasswordForm.tsx` | Ganti password |
| UI | `ChangeEmailForm.tsx` | Ganti email |
| Hook | `useProfile.ts` | Profile operations |
| Store | `profile.service.ts` | Zustand state |
