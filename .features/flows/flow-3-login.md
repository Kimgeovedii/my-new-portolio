# 🔐 Flow: Login (Customer, Employee & Google OAuth)

> **Issue:** 2 — Auth System  
> **Trigger:** User submit form login

---

## Flow Login Customer

```
User input email + password di /login
       ↓
POST /api/auth/login
  body: { email, password, rememberMe?, deviceId? }
       ↓
Backend: findByEmail(email)
       ↓
  ┌────┴─────┐
  ↓          ↓
FOUND      NOT FOUND
  ↓          ↓
Cek password    Error: "Invalid credentials"
(bcrypt.compare)
  ↓
  ┌────┴─────┐
  ↓          ↓
MATCH     NOT MATCH
  ↓          ↓
Cek role    Error: "Invalid credentials"
  ↓
role === CUSTOMER?
  ↓
  ┌────┴─────┐
  ↓          ↓
 YES        NO
  ↓          ↓
Cek verified   Error: "Login via portal yang sesuai"
  ↓
emailVerifiedAt !== null?
  ↓
  ┌────┴─────┐
  ↓          ↓
 YES        NO
  ↓          ↓
Generate     Error: "Verify email dulu"
tokens
  ↓
Generate sessionId (UUID v4)
  ↓
JWT Access Token (payload: userId, email, role, sessionId)
JWT Refresh Token
  ↓
Simpan ke DB (tabel Token):
  - token: refreshToken
  - device: user-agent
  - ip: request IP
  - deviceId: fingerprint
  - expiredAt: rememberMe ? 30 hari : 1 hari
  ↓
Update lastLogin
  ↓
Fetch cartItems (untuk Customer)
  ↓
Return { user, accessToken, refreshToken, cartItems }
  ↓
Frontend: simpan token di cookie → redirect ke Homepage
```

---

## Flow Login Employee

```
User input email + password di /login/employee
       ↓
POST /api/auth/login/employee
       ↓
Sama seperti Customer TAPI:
  - Cek role === EMPLOYEE (bukan CUSTOMER)
  - TIDAK fetch cartItems
  - Redirect ke /dashboard (bukan Homepage)
```

---

## Flow Google OAuth Login

```
User klik "Login with Google"
       ↓
Google OAuth popup → user pilih akun
       ↓
Google return credential (ID token)
       ↓
POST /api/auth/google
  body: { credential, deviceId? }
       ↓
Backend: verifyGoogleToken(credential)
  → decode: { email, sub, name, picture }
       ↓
Cek: findByProviderId("google", sub)
       ↓
  ┌────┴─────┐
  ↓          ↓
FOUND      NOT FOUND
  ↓          ↓
Use existing   Cek: findByEmail(email)
user            ↓
             ┌──┴───┐
             ↓      ↓
          FOUND   NOT FOUND
             ↓      ↓
          Link     Create new
          Google   Google user
          account  (auto-verified)
                ↓
Cek role === CUSTOMER
       ↓
Generate tokens + simpan session
       ↓
Return { user, tokens, cartItems }
       ↓
Frontend: redirect ke Homepage
```

---

## Flow Redirect Sesuai Role (Next.js Middleware)

```
Login berhasil → simpan token di cookie
       ↓
Next.js Middleware (src/middleware.ts) intercept
       ↓
Decode JWT payload (atob) → ambil role
       ↓
  ┌────────┴────────┐
  ↓                 ↓
CUSTOMER         EMPLOYEE
  ↓                 ↓
Redirect →       Redirect →
Homepage (/)     /dashboard
```

### Guard Routes
```
Customer mencoba akses /dashboard → redirect /unauthorized
Employee mencoba akses /cart      → redirect /unauthorized
User sudah login akses /login     → redirect sesuai role
User belum verified akses /profile → redirect /?unverified=true
```

---

## Token Lifecycle

```
Login
  ↓
Access Token (short-lived, ~15 min)
Refresh Token (1 hari atau 30 hari jika rememberMe)
  ↓
Access Token expired?
  ↓
POST /api/auth/refresh (pakai refresh token)
  ↓
Old refresh token dihapus dari DB
New access + refresh token di-generate
New refresh token disimpan ke DB
  ↓
Rate Limit: 10x per 15 menit
```

---

## Komponen yang Terlibat

| Layer | File | Fungsi |
|-------|------|--------|
| Page | `src/app/(auth)/login/page.tsx` | Login Customer |
| Page | `src/app/(auth)/login/employee/page.tsx` | Login Employee |
| UI | `LoginForm.tsx` | Form login (Formik + Yup) |
| Store | `useAuthStore.ts` | Zustand auth state |
| Repo | `auth.repository.ts` | API calls |
| Middleware | `src/middleware.ts` (FE) | Route protection + redirect |
| Middleware | `auth.middleware.ts` (BE) | JWT verification |
| API | `POST /api/auth/login` | Login Customer |
| API | `POST /api/auth/login/employee` | Login Employee |
| API | `POST /api/auth/google` | Google OAuth |
| API | `POST /api/auth/refresh` | Token refresh |
| Config | `google.ts` | Google token verifier |
