1. AJAX (Asynchronous JavaScript and XML) adalah teknik pengembangan web yang memungkinkan halaman web berkomunikasi dengan server di latar belakang secara asinkron tanpa harus memuat ulang (reload) seluruh halaman. Meski namanya mengandung XML, pertukaran data saat ini lebih sering menggunakan format JSON atau teks biasa.

Cara kerja AJAX dalam pengembangan web:

Pemicu Event di Browser: Pengguna melakukan interaksi pada halaman web (misalnya menekan tombol atau mengetik di kolom input), yang memicu fungsi JavaScript.

Pembuatan Request Asinkron: JavaScript menggunakan fetch() API atau objek XMLHttpRequest untuk mengirim permintaan HTTP (GET atau POST) ke server secara latar belakang.

Pemrosesan di Server: Server (misalnya skrip PHP) menerima permintaan tersebut, memproses data atau melakukan validasi, lalu mengirimkan respons kembali ke browser.

Pembaruan DOM: JavaScript menerima respons dari server dan langsung memperbarui elemen tertentu pada halaman web (DOM) tanpa refresh halaman.

2. Live Search / Autocomplete: Pada mesin pencari atau situs e-commerce, saat pengguna mengetikkan kata kunci, AJAX mengirimkan input ke server dan langsung menampilkan daftar saran produk atau pencarian di bawah kotak input tanpa memuat ulang halaman.

Validasi Form Real-Time: Saat mendaftar akun baru, AJAX memeriksa apakah username atau email sudah terdaftar di database tepat setelah pengguna selesai mengetik, sehingga pengguna langsung mendapat umpan balik sebelum menekan tombol daftar.

Interaksi Media Sosial (Like & Komentar): Ketika pengguna menyukai postingan atau mengirim komentar, data dikirim ke server via AJAX dan tampilan jumlah like atau daftar komentar langsung bertambah secara instan tanpa memutus posisi scroll pengguna.

Infinite Scroll: Pada linimasa media sosial atau portal berita, konten baru otomatis dimuat dari server ketika pengguna menggulir halaman ke bagian bawah.
<img width="1917" height="968" alt="image" src="https://github.com/user-attachments/assets/e24689d2-9360-482c-9f78-ed6549f17f62" />
<img width="1912" height="975" alt="image" src="https://github.com/user-attachments/assets/b2cc909f-d379-417a-9ecc-2fe5e8696ec4" />

