# Desain & Skema Database

Desain database Khairun dirancang dengan prinsip normalisasi untuk memastikan integritas data, skalabilitas, dan performa yang optimal.

## Entitas Utama dan Relasinya

* **Users**: Tabel utama yang menyimpan data pengguna, kredensial, dan preferensi. Setiap pengguna adalah "pemilik" dari data kenangan, acara, dan kejutan yang mereka buat.
    * `1-to-many` dengan `Memories`
    * `1-to-many` dengan `Events` (sebagai pembuat)
    * `1-to-many` dengan `BirthdaySurprises` (sebagai pengirim)

* **Memories**: Menyimpan semua konten yang berhubungan dengan kenangan, termasuk teks, path ke file gambar/media, dan ID lagu dari Spotify.
    * `belongs-to` satu `User`

* **Events**: Mengelola semua detail acara, termasuk nama, deskripsi, tanggal, serta siklus pengulangan (misalnya, tahunan).
    * `belongs-to` satu `User` (sebagai pembuat)
    * `many-to-many` dengan `Users` melalui tabel `event_participants`

* **BirthdaySurprises**: Mengatur konten kejutan, jadwal pengiriman, status (terkirim/terungkap), serta hubungan antara pengirim dan penerima.
    * `belongs-to` satu `User` (sebagai pengirim)
    * `belongs-to` satu `User` (sebagai penerima)

* **Event_Participants** (Tabel Pivot): Tabel penghubung untuk relasi `many-to-many` antara `Events` dan `Users`, memungkinkan fitur kolaborasi di mana banyak pengguna bisa menjadi partisipan dalam satu acara.