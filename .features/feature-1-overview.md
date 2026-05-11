# Overview Feature 1 - Online Grocery Web App

Halo tim! Sebagai Project Manager, saya telah memecah **Feature 1** menjadi beberapa issue (task) yang lebih terstruktur agar lebih mudah dipahami oleh semua *developer*, terutama teman-teman junior. Pembagian ini dibuat agar kita bisa mengerjakan secara paralel, terorganisir, dan sesuai dengan arsitektur yang sudah disepakati di panduan frontend & backend kita.

## 📝 Catatan Penting Sebelum Mulai!
Mengingat **sebagian kode untuk Feature 1 sudah pernah dibuat**, tolong **SELALU PERIKSA** kode yang sudah ada (baik di Frontend maupun Backend) sebelum membuat file atau fungsi baru. 
Tugas utama kita adalah **melanjutkan dan menyesuaikan (adjust)** kode tersebut agar sesuai dengan requirement di bawah ini. Jangan melakukan *rewrite* dari nol kecuali kodenya benar-benar tidak bisa diselamatkan.

## Daftar Issue untuk Feature 1

Kita membagi Feature 1 menjadi 4 issue utama. Ingat, saat mengerjakan fitur ini, kita juga harus *aware* dengan kebutuhan fitur lain (seperti produk, keranjang, dan order) agar datanya sinkron.

1. **[Issue 1] Homepage & Location-based Store Selection (`issue-1-homepage-and-location.md`)**
   - **Fokus:** Membuat halaman utama, hero section (carousel), daftar produk, dan logika pintar untuk mendeteksi lokasi user (longitude/latitude) guna menampilkan produk dari toko terdekat.
   - **Keterkaitan:** Butuh endpoint pencarian produk & toko terdekat.

2. **[Issue 2] User Authentication System (`issue-2-auth-system.md`)**
   - **Fokus:** Menangani sistem registrasi (Email & Social Login), verifikasi email (batas waktu 1 jam), pembuatan password, login, dan reset password.
   - **Keterkaitan:** Menjadi pintu gerbang utama. User harus terverifikasi untuk bisa belanja (Feature 3).

3. **[Issue 3] User Profile, Address & Shipping Cost (`issue-3-profile-and-address.md`)**
   - **Fokus:** Manajemen profil (update data & foto profil), manajemen multi-alamat (CRUD alamat, set alamat utama), serta perhitungan ongkos kirim menggunakan API RajaOngkir.
   - **Keterkaitan:** Data alamat dan ongkir ini akan langsung dipakai saat proses Checkout pesanan nanti.

4. **[Issue 4] Store Management (`issue-4-store-management.md`)**
   - **Fokus:** Dashboard khusus Super Admin untuk melakukan CRUD data toko, menentukan titik koordinat toko secara detail, dan *assign* Store Admin ke toko tersebut.
   - **Keterkaitan:** Koordinat toko yang diset di sini akan dipakai oleh sistem pencarian toko terdekat di Issue 1.

5. **[Issue 5] Multi-Device Session Management (`issue-5-session-management.md`)**
   - **Fokus:** Mengelola sesi multi-perangkat (*multi-device login*), melihat daftar perangkat yang sedang terhubung, dan fitur *remote logout*.
   - **Keterkaitan:** Merupakan pelengkap krusial untuk keamanan sistem Auth (Issue 2) dan pengaturan Profile (Issue 3).

Silakan cek masing-masing file markdown issue di direktori root untuk melihat instruksi detail pengerjaan, struktur folder, dan aturan coding-nya ya. Semangat codingnya, bro! 🚀
