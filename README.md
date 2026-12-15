# GitHub Repo Manager

Aplikasi Android untuk membuat dan mengelola repo serta GitHub Releases dari HP, tanpa membuka web GitHub.

Sejak v1.4 aplikasi ini berganti nama dari **GitHub Release Manager** menjadi **GitHub Repo Manager** (label di HP: **Repo Manager**), karena kini juga mengelola repo: buat repo, hapus repo, dan Edit README. Package dan data tetap sama, jadi versi baru memasang menimpa versi lama dan PIN, profil, serta token tetap tersimpan. Repo rilis ini tetap `syabehe/github-release-manager` agar versi lama tetap bisa memperbarui diri.

## Fitur

- PIN 6 digit, pertanyaan keamanan, dan lockout setelah 3 kali salah.
- Multi-profil akun GitHub; token terenkripsi AES-256-GCM dengan kunci Android Keystore.
- Tombol **Buat Token di GitHub** di form Tambah/Edit Profil (di bawah kolom token) dan di menu Informasi, langsung membuka halaman pembuatan token fine-grained GitHub di browser.
- Daftar dan pencarian repo milik akun, lengkap dengan badge Public/Private.
- Buat repo baru: cek ketersediaan nama, deskripsi, Public/Private, README otomatis.
- **Edit README** dari tekan lama kartu repo: mengubah `README.md` branch utama repo langsung dari aplikasi dan menyimpannya sebagai commit di GitHub. Repo tanpa README bisa dibuatkan dari editor yang sama. Bila README berubah di web saat sedang diedit, aplikasi menolak menimpa dan menawarkan Salin Isi / Muat Ulang. README di atas 1 MB diarahkan untuk diedit lewat web.
- Hapus repo dari tekan lama kartu repo, dengan konfirmasi wajib mengetik nama lengkap `owner/name` persis. Penghapusan bersifat permanen, termasuk release dan aset.
- Daftar release per repo dengan badge Latest/Draft/Prerelease, tanggal, jumlah aset, dan total unduhan.
- Buat release baru sebagai Draft (default), Prerelease, atau langsung Latest, dengan catatan otomatis bila diinginkan.
- Detail release: edit, terbitkan draft, jadikan Latest, tambah banyak aset sekaligus dengan progres unggahan, ganti aset dengan cara aman, hapus aset, salin tautan unduhan.
- Buat `SHA256SUMS.txt` otomatis dari digest aset.
- Hapus release, dengan pilihan sekalian menghapus tag-nya.
- Cek pembaruan otomatis/manual dari GitHub Releases; APK unduhan diverifikasi package, versi, versionCode, dan sertifikat sebelum dipasang.

## Token GitHub

Ketuk tombol **Buat Token di GitHub** di form profil atau menu Informasi untuk membuka halaman pembuatan token, atau buka manual https://github.com/settings/personal-access-tokens/new. Buat token *fine-grained* dengan izin **Repository creation: Write** dan **Contents: Read and write** (izin Contents ini juga dipakai untuk Edit README), akses **All repositories**, lalu kembali ke aplikasi dan tempel tokennya di kolom token profil. Panduan langkah demi langkah ada di menu Informasi di dalam aplikasi. Jangan membagikan token kepada siapa pun.

Izin **Administration: Read and write** hanya diperlukan untuk fitur Hapus Repo. Bila izin itu belum ada, pesan error hapus repo menyediakan tombol **Buka Daftar Token** ke daftar token yang sudah ada untuk mengedit izinnya. Tambahkan hanya bila memang ingin menghapus repo dari aplikasi ini. Peringatan: izin itu bisa menghapus repo apa pun di akun tersebut secara permanen, jadi token berizin Administration harus dijaga sangat baik.

Catatan: repo Private tidak bisa dipakai untuk cek pembaruan tanpa login.

Komunikasi ke GitHub memakai HTTPS. PIN dan jawaban keamanan disimpan sebagai hash SHA-256 + salt.

## Versi

- Version name: 1.4
- Version code: 5
- Package: `com.saenabilla.githubreleasemanager`

