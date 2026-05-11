# 📱 Flow: Multi-Device Session Management & Remote Logout

> **Issue:** 5 — Session Management  
> **Trigger:** User buka Tab "Perangkat Aktif" di `/profile`

---

## Flow Melihat Perangkat Aktif

```
User buka /profile → Tab "Perangkat Aktif"
       ↓
ActiveSessions.tsx mount
       ↓
GET /api/sessions/active?page=1&limit=5
  headers: Authorization: Bearer {accessToken}
       ↓
Backend: decode JWT → ambil userId
       ↓
Query DB: Token WHERE userId = x, expiredAt > now
       ↓
Parse user-agent (ua-parser-js):
  → OS: Windows/Android/iOS/macOS
  → Browser: Chrome/Safari/Firefox
       ↓
Return list sessions + pagination meta
       ↓
Frontend render SessionItem per device:
  ┌─────────────────────────────────────┐
  │ 💻 Windows / Chrome                │
  │ IP: 192.168.1.xx                   │
  │ Login: 11 May 2026, 14:30          │
  │ 🟢 Perangkat Saat Ini              │
  │                     [Logout] ← disabled for current
  └─────────────────────────────────────┘
  ┌─────────────────────────────────────┐
  │ 📱 Android / Chrome Mobile         │
  │ IP: 10.0.0.xx                      │
  │ Login: 10 May 2026, 09:15          │
  │                     [Logout]       │
  └─────────────────────────────────────┘
```

---

## Flow Remote Logout (Revoke Session)

```
User klik "Logout" pada device lain
       ↓
RevokeSessionDialog muncul:
  "Yakin ingin logout dari Android / Chrome Mobile?"
       ↓
  ┌────┴─────┐
  ↓          ↓
BATAL     KONFIRMASI
  ↓          ↓
Tutup     DELETE /api/sessions/:sessionId
dialog       ↓
          Backend:
            1. Cari token di DB by sessionId
            2. Blacklist sessionId di Redis (TTL = token remaining time)
            3. Hapus token record dari DB
               ↓
          Return sukses
               ↓
          Frontend:
            - Refresh list sessions (Zustand)
            - Device hilang dari daftar
            - Toast: "Perangkat berhasil di-logout"
```

---

## Apa yang Terjadi di Device yang Di-Revoke?

```
Device lain (yang di-revoke) melakukan request API
       ↓
authMiddleware intercept
       ↓
Decode JWT → ambil sessionId
       ↓
Cek Redis: isTokenBlacklisted(sessionId)
       ↓
  ┌────┴─────┐
  ↓          ↓
BLACKLISTED  OK
  ↓          ↓
401 Unauthorized  Continue...
  ↓
Frontend: interceptor catch 401
  ↓
Clear cookies + redirect ke /login
  ↓
User ter-logout otomatis! ✅
```

---

## Flow Saat Login (Session Creation)

```
User login (dari device manapun)
       ↓
Generate sessionId = UUID v4
       ↓
JWT payload: { userId, email, role, sessionId }
       ↓
Simpan ke DB (tabel Token):
  - token: refreshToken
  - userId: user.id
  - deviceId: fingerprint (dari frontend)
  - device: req.headers['user-agent']
  - ip: req.ip
  - expiredAt: berdasarkan rememberMe
       ↓
Jika deviceId sama (login ulang di device yang sama):
  → Hapus session lama → buat baru (rotate)
```

---

## Database: Tabel Token

```prisma
model Token {
  id        String   @id @default(uuid())
  token     String   @unique          // Refresh token
  userId    String                    // FK → User
  deviceId  String?                   // Browser fingerprint
  device    String?                   // Raw user-agent
  ip        String?                   // IP Address
  createdAt DateTime @default(now())
  expiredAt DateTime                  // Masa berlaku
}
```

---

## Komponen yang Terlibat

| Layer | File | Fungsi |
|-------|------|--------|
| UI | `ActiveSessions.tsx` | List + pagination |
| UI | `SessionItem.tsx` | Card per device |
| UI | `RevokeSessionDialog.tsx` | Konfirmasi logout |
| Store | `session.service.ts` | Zustand state |
| Repo | `session.repository.ts` | API calls |
| API | `GET /api/sessions/active` | List sessions |
| API | `DELETE /api/sessions/:id` | Revoke session |
| BE Service | `session.service.ts` | Business logic |
| BE Repo | `session.repository.ts` | DB queries |
| Utils | `ua-parser-js` | Parse user-agent |
| Cache | Redis | Token blacklist |
