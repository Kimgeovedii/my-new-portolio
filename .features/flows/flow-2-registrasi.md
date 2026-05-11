# 📝 Flow: Registrasi User (Email + Verifikasi)

> **Issue:** 2 — Auth System  
> **Trigger:** User klik "Register" di halaman `/register`

---

## Flow Utama — Registrasi Email-Only

```
User input email (+ optional referral code)
       ↓
POST /api/auth/register
       ↓
Backend cek: email sudah terdaftar?
       ↓
  ┌────┴──────────────┐
  ↓                   ↓
SUDAH ADA          BELUM ADA
  ↓                   ↓
Sudah verified?    Buat user baru (tanpa password)
  ↓                   ↓
  ┌──┴──┐          Generate verificationToken
  ↓     ↓          (crypto.randomBytes, valid 1 jam)
 YES   NO             ↓
  ↓     ↓          Simpan ke DB + kirim email
Error  Resend         ↓
"Email  token      Jika ada referralCode:
sudah  baru +      → Cari user referrer
dipakai" kirim     → Buat voucher_referral
       email          ↓
                   Kirim email verifikasi (Nodemailer)
                      ↓
                   Return: "Cek email untuk verifikasi"
```

---

## Flow Verifikasi Email + Set Password

```
User buka email → klik link verifikasi
       ↓
GET /verify-email?token=xxx (Frontend)
       ↓
Halaman VerifyEmailForm.tsx render
       ↓
User input password baru + konfirmasi
       ↓
POST /api/auth/verify-set-password
  body: { token, password }
       ↓
Backend: findByVerificationToken(token)
       ↓
  ┌────┴─────┐
  ↓          ↓
VALID      INVALID/EXPIRED
  ↓          ↓
Hash password   Error: "Token invalid
(bcrypt, salt 10)  atau expired"
  ↓
Update DB:
  - password = hashedPassword
  - emailVerifiedAt = now()
  - verificationToken = null
       ↓
Return: "Password berhasil diset, silakan login"
       ↓
Redirect ke /login
```

---

## Flow Resend Verifikasi

```
User di halaman login/register → "Kirim ulang verifikasi"
       ↓
POST /api/auth/resend-verification
  body: { email }
  Rate Limit: 1x per 60 detik
       ↓
Backend: Cek user exists & belum verified
       ↓
Generate token baru + update expiry (1 jam)
       ↓
Kirim email verifikasi baru (Nodemailer)
       ↓
Return: "Email verifikasi berhasil dikirim ulang"
```

---

## Detail Teknis

### Email Template
- Template HTML di `src/features/auth/view/email.view.ts`
- 3 template: Registration, Resend Verification, Reset Password
- Branding: "Alfatihah Online Grocery"

### Rate Limiting
| Endpoint | Limit | Window |
|----------|-------|--------|
| `POST /register` | 5 request | 1 jam |
| `POST /resend-verification` | 1 request | 60 detik |

### Database Changes (saat registrasi)
```
User {
  email: "user@email.com"
  password: null              ← belum ada
  role: CUSTOMER
  emailVerifiedAt: null       ← belum verified
  verificationToken: "abc..."
  verificationExpires: now + 1 jam
  referredById: "xxx" | null
}
```

---

## Komponen yang Terlibat

| Layer | File | Fungsi |
|-------|------|--------|
| Page | `src/app/(auth)/register/page.tsx` | Halaman register |
| Page | `src/app/(auth)/verify-email/page.tsx` | Halaman verifikasi |
| UI | `RegisterForm.tsx` | Form registrasi (Formik + Yup) |
| UI | `VerifyEmailForm.tsx` | Form set password |
| Store | `auth.service.ts` | Zustand auth state |
| Repo | `auth.repository.ts` | API calls |
| API | `POST /api/auth/register` | Endpoint registrasi |
| API | `POST /api/auth/verify-set-password` | Endpoint verifikasi |
| API | `POST /api/auth/resend-verification` | Resend email |
| Service | `auth.service.ts` (BE) | Business logic auth |
| Config | `mailer.ts` | Nodemailer config |
