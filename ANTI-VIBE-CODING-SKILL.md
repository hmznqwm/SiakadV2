# Anti-Vibe Coding Skill & Protocol

Skill ini dirancang untuk mencegah AI coding agent membuat kesalahan fatal akibat "vibe coding" (seperti infinite reload loop, desinkronisasi state client-server, patch malas reload/timeout, dan kode mati).

---

## Aturan Utama (Harus Dipatuhi AI):

### 1. Sumber Kebenaran Tunggal (Single Source of Truth)
- Server dan Database adalah penentu kebenaran sesi pengguna. `localStorage` atau `cookies` di browser hanyalah cache sementara.
- Jangan pernah menyembunyikan halaman login (`#loginPage { display: none }`) hanya karena di browser tersisa `localStorage`, jika server belum memvalidasi sesi tersebut.
- Jika server menolak sesi/token, AI wajib membersihkan storage client dan mengembalikan UI ke halaman login secara elegan.

### 2. Larangan Solusi Tambal Sulam (Anti Band-Aid Fixes)
- **DILARANG** menggunakan `window.location.reload()` sebagai trik agar DOM atau elemen yang belum muncul bisa muncul. Cari tahu akar masalah kenapa elemen belum dirender.
- **DILARANG** menggunakan `setTimeout()` acak untuk menunggu data asinkron. Gunakan Promise, async/await, atau Event Listener.
- **DILARANG** menggunakan `catch(e) {}` kosong yang menelan error tanpa logging atau fallback UI.

### 3. Pemutus Sirkuit (Circuit Breaker) untuk Auto-Reload
- Jika kode memang membutuhkan reload (misal saat inisialisasi cookie awal), reload hanya boleh dicoba **MAKSIMAL 1 KALI** menggunakan penanda di `sessionStorage`.
- Jika pada percobaan kedua kondisi masih gagal (misal server tetap menolak token), AI dilarang reload lagi. Sistem harus langsung membatalkan sesi basi dan menampilkan form login.

### 4. Kesadaran Lingkungan Hosting
- Ingat bahwa shared hosting / free hosting (seperti InfinityFree atau cPanel murah) memiliki limit ketat terhadap lonjakan CPU / Entry Process (EP). Looping reload akan langsung membuat akun di-suspend atau koneksi macet total.
- Perhatikan sensitivitas huruf besar/kecil (Linux case-sensitive).

### 5. Kebersihan Kode & Nol Kode Zombie
- Hapus fungsi atau variabel lama saat memperbarui logika. Jangan menumpuk fungsi duplikat.
- Selalu uji sintaks sebelum menyelesaikan tugas.
