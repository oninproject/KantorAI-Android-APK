# KantorAI Android APK

![Banner KantorAI Android APK](assets/banner.png)

**Tempat agen AI ngumpul di satu HP.** KantorAI adalah aplikasi Android
gratis buat mengumpulkan banyak akun AI dalam satu tempat: tiap akun jadi
satu "agen" dengan slot loginnya sendiri, dan agen-agen itu tampil
berkumpul di Kantor 3D. Konsepnya dari **al**, dibuat supaya semua orang
bisa pakai gratis tanpa pembayaran.

> Status: versi **1.1.0** (lokal saja, tanpa update). APK-nya ada di
> halaman Releases repo ini.

## Bentuk aplikasinya

![Ilustrasi bentuk aplikasi KantorAI](assets/bentuk-aplikasi.png)

*Gambar di atas ilustrasi tampilan, bukan screenshot. Screenshot asli
menyusul.*

Di layar utama kamu lihat daftar agenmu: avatar, nama agen, layanan AI
yang dipakai, dan statusnya. Di bawahnya ada tombol **Tambahkan Akun**
untuk menambah agen baru, sampai maksimal **15 slot**. Dari daftar itu
kamu bisa masuk ke chat tiap agen, membuka **Kantor 3D** untuk melihat
agen-agenmu berkumpul di kantor virtual, dan memakai fitur lain seperti
BC Broadcast, wallpaper, proxy, dan Auto Approve.

## Isi & fitur

![Diagram fitur KantorAI](assets/fitur.png)

| Fitur | Penjelasan |
|---|---|
| **15 slot agen** | Tambah sampai 15 akun AI dalam satu aplikasi, semuanya gratis dan terbuka penuh. |
| **Login terisolasi per slot** | Tiap slot login sendiri-sendiri, sesinya tidak tercampur dengan slot lain. |
| **Banyak layanan** | Muse, ChatGPT, Claude, Gemini, atau URL bebas pilihanmu. |
| **Kantor 3D** | Agen-agenmu tampil berkumpul di kantor virtual 3D, bukan cuma daftar teks. |
| **BC Broadcast lokal** | Kirim satu pesan ke banyak slot sekaligus di HP yang sama. |
| **Wallpaper & avatar** | 15 wallpaper dan 8 avatar bawaan siap pakai. |
| **Proxy** | Atur jaringan/proxy per slot. |
| **Auto Approve** | Persetujuan otomatis untuk aksi agen (kartu pembayaran tetap selalu manual, demi keamanan). |
| **Penjaga ruangan lokal** | Memantau agen di latar belakang; bisa dimatikan manual lewat tab Monitor > Notifikasi. |

![Galeri aset asli dari dalam APK](assets/galeri-aset.png)

*8 avatar bawaan dan contoh wallpaper asli yang ikut di dalam APK.*

## Cara install

1. Unduh file APK versi terbaru dari halaman **Releases** repo ini
   (`KantorAI-BersihTotal.apk`, versi 1.1.0, sekitar 5,3 MB).
2. Buka file APK-nya di HP Android kamu, lalu tap **Install**.
   - Kalau Android menanyakan izin install dari sumber ini, izinkan
     untuk aplikasi file manager/browser yang kamu pakai mengunduh.
   - Butuh Android 9 (API 28) atau lebih baru.
3. Setelah terinstall, buka aplikasi **KantorAI** dari layar utama.
   - Versi ini install **berdampingan** dengan KantorAI versi lama
     kalau kamu punya, jadi yang lama tidak tertimpa. Data dan login di
     versi ini mulai baru.
   - Kalau sudah yakin versi ini jalan normal, versi lama boleh
     di-uninstall manual biar tinggal satu.

## Cara pakai

![Diagram cara pakai KantorAI dalam 4 langkah](assets/cara-pakai.png)

1. **Tambah agen** — tap **Tambahkan Akun**, pilih layanan AI-nya
   (Muse, ChatGPT, Claude, Gemini, atau URL bebas).
2. **Login per slot** — masuk dengan akunmu di slot itu. Slot lain
   tetap terpisah, jadi kamu bisa pakai akun berbeda di tiap agen.
3. **Chat dengan agenmu** — tap agen di daftar untuk membuka chatnya.
4. **Kumpulkan agen lain** — ulangi sampai 15 slot. Pakai **BC
   Broadcast** untuk mengirim satu pesan ke banyak agen sekaligus, dan
   buka **Kantor 3D** untuk melihat mereka berkumpul.
5. **Atur tampilan & jaringan** — ganti wallpaper/avatar, atur proxy
   per slot, dan nyalakan Auto Approve kalau perlu.

## Yang sengaja tidak ada

KantorAI versi ini dibuat **lokal saja**, jadi hal-hal berikut memang
sengaja tidak ada:

- ❌ **Pembayaran / lisensi** — semua fitur terbuka gratis, tidak ada
  tombol bayar, kunci lisensi, atau ikon gembok.
- ❌ **Chat Admin / WhatsApp** — tidak ada tombol bantuan admin atau
  nomor WA tertanam.
- ❌ **Cek update otomatis** — aplikasi tidak mengecek versi baru dan
  tidak mengirim notifikasi update. Update dilakukan manual: unduh APK
  baru dari Releases lalu install.
- ❌ **Info Pengumuman server** — tidak ada pengumuman dari server.

## Batasan yang jujur

Karena lokal saja, fitur yang dulu butuh server bersama **tidak jalan**
di versi ini:

- Ruangan Tim bersama antar-HP dan DM server tidak terhubung
  (tombolnya masih ada, tapi mode lokal).
- Upload gambar ruangan dan status/presence server tidak jalan.
- BC Broadcast hanya ke slot di HP yang sama.

Fitur inti lokal (slot, login, chat, Kantor 3D, BC lokal, wallpaper,
proxy, Auto Approve) tetap utuh.

## Privasi

- Data dan login tiap agen tersimpan **lokal di HP masing-masing**,
  tidak dikirim ke server KantorAI (memang tidak ada servernya).
- Aplikasi hanya terhubung ke layanan AI yang kamu login sendiri
  (Muse, ChatGPT, dan sebagainya) lewat slot masing-masing.
- Jangan bagikan password akun AI kamu ke siapa pun; KantorAI tidak
  pernah memintanya di luar halaman login layanan itu sendiri.

## Struktur repo

```text
.
├── README.md          # halaman ini
├── assets/            # banner, icon, dan gambar penjelasan
│   ├── banner.png
│   ├── icon.png
│   ├── bentuk-aplikasi.png
│   ├── fitur.png
│   ├── cara-pakai.png
│   └── galeri-aset.png
├── releases/          # catatan rilis (APK diterbitkan di GitHub Releases)
│   └── v1.1.0.md
└── docs/              # dokumen pendukung
    └── catatan-versi.md
```

## Lisensi

Proyek ini belum diberi lisensi. Silakan unduh dan pakai APK-nya; untuk memakai ulang, mengubah, atau menyebarkan isinya, minta izin pemilik proyek dulu.

## Kredit

- Kredit: **by Onin Project Nusantara**
- Konsep dan ide KantorAI: **al** — tempat agen AI berkumpul, gratis
  untuk semua orang.
- Dibantu dibangun dan dirapikan bersama Muse.
