# Arsitektur Sistem Khairun

Khairun dibangun menggunakan **5-Layer Architecture** untuk memastikan *separation of concerns* (pemisahan tanggung jawab), skalabilitas, dan kemudahan pemeliharaan. Pola arsitektur utama yang diadopsi adalah **MVC (Model-View-Controller)** yang diperluas dengan **Service Layer** untuk menampung logika bisnis.

## Diagram Arsitektur

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Controllers   │───▶│    Services     │───▶│     Models      │
│  (HTTP Layer)   │    │ (Business Logic)│    │ (Data Layer)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
│                       │                       │
▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│     Views       │    │   External APIs │    │    Database     │
│ (Blade Templates)│    │ (Spotify, SMTP) │    │   (SQLite)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘

## Penjelasan Setiap Lapisan

#### 1. **Presentation Layer (Frontend)**
* **Teknologi**: Blade, Tailwind CSS, Alpine.js
* **Tanggung Jawab**: Bertanggung jawab atas semua interaksi dan apa yang dilihat oleh pengguna. Lapisan ini hanya berisi logika tampilan yang minimal dan menerima data langsung dari Controller.

#### 2. **Application Layer (HTTP)**
* **Komponen**: Controllers, Middleware, Form Requests.
* **Tanggung Jawab**: Menerima permintaan HTTP dari pengguna, melakukan validasi input awal, memanggil *Service Layer* yang sesuai untuk menjalankan tugas, dan mengembalikan respons (biasanya dalam bentuk View atau JSON).

#### 3. **Business Logic Layer (Services)**
* **Komponen**: Service Classes, Domain Models.
* **Tanggung Jawab**: Ini adalah inti dari aplikasi. Semua aturan bisnis, proses kompleks, dan orkestrasi antara berbagai komponen terjadi di sini. Misalnya, logika untuk membuat kejutan ulang tahun atau memproses sebuah kenangan baru berada di lapisan ini.

#### 4. **Data Access Layer**
* **Komponen**: Eloquent Models, Repositories (jika digunakan).
* **Tanggung Jawab**: Bertugas untuk semua interaksi dengan database. Menggunakan Eloquent ORM dari Laravel untuk abstraksi query, memastikan kode tetap bersih dan aman dari SQL Injection.

#### 5. **External Services Layer**
* **Komponen**: Service classes yang spesifik untuk API pihak ketiga.
* **Tanggung Jawab**: Mengelola semua komunikasi dengan layanan eksternal, seperti otentikasi dan pencarian trek di **Spotify API**, atau pengiriman email OTP melalui **provider SMTP**.