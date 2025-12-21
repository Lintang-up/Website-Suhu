# 🌡️ Website Monitoring & Kontrol Suhu IoT

Repository ini berisi sistem dashboard berbasis web untuk memantau suhu ruangan dan mengontrol kipas secara otomatis melalui ambang batas (threshold) yang dapat disesuaikan. Proyek ini terintegrasi dengan **Supabase** sebagai backend database real-time.

## 🚀 Fitur Utama

* **Real-time Monitoring:** Menampilkan suhu aktual dari sensor DHT secara langsung yang diperbarui setiap 5 detik.
* **Threshold Setting:** Pengguna dapat mengatur suhu acuan (threshold) antara 15°C hingga 40°C melalui form input.
* **Log Data Sensor:** Menampilkan histori waktu dan suhu dalam format ringkas pada dashboard utama.
* **Data Audit Lengkap:** Halaman tabel khusus yang dilengkapi fitur pencarian dan paginasi untuk melihat riwayat suhu serta penggunaan daya listrik (Watt).
* **Responsive UI:** Antarmuka bersih dan modern menggunakan Bootstrap 5 yang adaptif untuk berbagai ukuran layar.

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript (ES6+).
* **Framework CSS:** [Bootstrap 5.3.0](https://getbootstrap.com/).
* **Database:** [Supabase](https://supabase.com/) (PostgreSQL & REST API).
* **Libraries:** * [jQuery 3.7.1](https://jquery.com/) (Manajemen DOM pada tabel).
    * [DataTables 1.13.6](https://datatables.net/) (Pengolahan tabel interaktif).

## 📂 Struktur Repositori

| File | Deskripsi |
| :--- | :--- |
| `index.html` | Dashboard utama yang berisi monitoring suhu DHT, tampilan suhu acuan, form input kontrol, dan ringkasan histori. |
| `tabel.html` | Halaman riwayat mendalam yang menampilkan kolom No, Waktu, Suhu, dan Penggunaan Listrik (Watt). |

## ⚙️ Cara Kerja Sistem

1.  **Pengumpulan Data:** Perangkat IoT mengirimkan data suhu dan watt ke tabel `tb_listrik` di Supabase.
2.  **Visualisasi:** Website melakukan fetch data terbaru menggunakan REST API Supabase dengan header otentikasi Bearer.
3.  **Kendali Pengguna:** Saat pengguna mengirimkan suhu acuan melalui form, data disimpan ke tabel `tb_suhu`.
4.  **Logika IoT:** Perangkat keras (seperti ESP32) akan membaca nilai terbaru dari `tb_suhu` untuk menentukan kapan kipas harus aktif atau mati berdasarkan suhu sensor saat itu.

## 🔧 Cara Penggunaan

1.  **Clone repositori:**
    ```bash
    git clone [https://github.com/username-anda/iot-fan-automation-dashboard.git](https://github.com/username-anda/iot-fan-automation-dashboard.git)
    ```
2.  **Konfigurasi Supabase:**
    Kode saat ini menggunakan URL API dan API Key yang sudah terpasang di dalam skrip `fetch()`. Jika ingin menggunakan database sendiri, silakan ubah bagian:
    * URL: `https://fewpwfdauqjatjlpvxzo.supabase.co/rest/v1/`
    * API Key & Authorization Bearer yang ada di dalam `headers`.
3.  **Jalankan:**
    Buka `index.html` langsung di browser Anda atau gunakan ekstensi *Live Server* di VS Code.

---
*Proyek ini dikembangkan untuk kebutuhan monitoring cerdas berbasis Cloud dan IoT.*
