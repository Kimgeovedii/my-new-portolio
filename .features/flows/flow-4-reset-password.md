# 🔑 Flow: Reset Password

> **Issue:** 2 — Auth System  
> **Trigger:** User klik "Lupa Password" di halaman login

---

## Flow Request Reset Password

```
User klik "Lupa Password" → halaman /reset-password
       ↓
Input email → submit
       ↓
POST /api/auth/reset-password
  body: { email }
  Rate Limit: 1x per 60 detik
       ↓
Backend: findByEmail(email)
       ↓
  ┌────┴─────┐
  ↓          ↓
FOUND      NOT FOUND
  ↓          ↓
Cek provider   Return sukses (anti-enumeration)
  ↓            "If registered, you'll receive a link"
provider === "credentials"?
  ↓
  ┌────┴─────┐
  ↓          ↓
 YES        NO (social login)
  ↓          ↓
Generate     Error: "Akun ini pakai social login"
resetToken
(crypto.randomBytes)
  ↓
Simpan ke DB:
  - resetPasswordToken = token
  - resetPasswordExpires = now + 1 jam
       ↓
Kirim email reset (Nodemailer)
  Link: /confirm-reset-password?token=xxx
       ↓
Return: "Link reset sudah dikirim ke email"
```

---

## Flow Confirm Reset Password

```
User buka email → klik link reset
       ↓
GET /confirm-reset-password?token=xxx (Frontend)
       ↓
Halaman ConfirmResetPasswordForm.tsx render
       ↓
User input password baru + konfirmasi
       ↓
POST /api/auth/confirm-reset-password
  body: { token, password }
       ↓
Backend: findUserByResetToken(token)
       ↓
  ┌────┴─────┐
  ↓          ↓
VALID      INVALID/EXPIRED
  ↓          ↓
Hash password   Error: "Token invalid atau expired"
(bcrypt, salt 10)
  ↓
Update DB:
  - password = hashedPassword
  - resetPasswordToken = null
  - resetPasswordExpires = null
       ↓
Return: "Password berhasil direset"
       ↓
Redirect ke /login
```

---

## Keamanan

| Aspek | Implementasi |
|-------|-------------|
| Anti-enumeration | Selalu return sukses meskipun email tidak ditemukan |
| Rate Limiting | 1 request per 60 detik per IP |
| Token Expiry | 1 jam setelah request |
| Social Login Block | User Google/Social tidak bisa reset password |
| Password Hashing | bcryptjs salt round 10 |

---

## Komponen yang Terlibat

| Layer | File | Fungsi |
|-------|------|--------|
| Page | `src/app/(auth)/reset-password/page.tsx` | Form request reset |
| Page | `src/app/(auth)/confirm-reset-password/page.tsx` | Form password baru |
| UI | `ResetPasswordForm.tsx` | Form input email |
| UI | `ConfirmResetPasswordForm.tsx` | Form password baru |
| API | `POST /api/auth/reset-password` | Request reset |
| API | `POST /api/auth/confirm-reset-password` | Confirm reset |
| Email | `getResetPasswordEmailHtml()` | Template email reset |
