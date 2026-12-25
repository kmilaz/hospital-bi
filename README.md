# Implementasi Data Warehouse dan Dashboard Business Intelligence untuk Monitoring Efisiensi dan Mutu Layanan Rawat Inap Rumah Sakit

## Ringkasan proyek dan arsitektur

Proyek ini mengolah data admisi rumah sakit menjadi lima indikator untuk memantau penggunaan tempat tidur, lama rawat, readmisi, biaya pasien, dan waktu tunggu di IGD. Tim dapat membandingkan kinerja antarunit dan menelusuri perubahan indikator dari waktu ke waktu melalui dashboard Power BI.

Basis data PostgreSQL `db_hospital_bi` memisahkan transaksi operasional dan data analitik ke dalam dua skema.

```mermaid
flowchart LR
    A["PostgreSQL · oltp (3NF)"] --> B["Pentaho PDI · ETL"]
    B --> C["PostgreSQL · dw (Star Schema)"]
    C -->|DirectQuery| D["Power BI"]
```

1. **PostgreSQL · `oltp`** menyimpan data operasional dalam bentuk normal ketiga (3NF) untuk mengurangi duplikasi.
2. **Pentaho Data Integration (PDI)** mengekstrak data dari `oltp`, membersihkan dan menyelaraskan nilai, lalu memuat tabel dimensi sebelum tabel fakta.
3. **PostgreSQL · `dw`** menggunakan *star schema* untuk menghubungkan fakta perjalanan pasien dan hunian tempat tidur harian dengan dimensi terkait.
4. **Power BI** menggunakan DirectQuery untuk mengirim kueri ke `dw` saat pengguna membuka atau memfilter visual. Perubahan di `oltp` baru tersedia untuk analisis setelah proses ETL memperbarui `dw`.

## Sumber dataset

Proyek ini menggunakan [HLT-005 Synthetic Hospital Admission Dataset](https://huggingface.co/datasets?search=HLT-005) dari **XpertSystems.ai** di Hugging Face. Dataset mencakup **5.000 admisi**, **1.580 pasien unik**, dan **76 kolom**.

Seluruh data bersifat **sintetis**. Hasil analisis digunakan untuk pembelajaran dan tidak menggambarkan kinerja rumah sakit nyata.

Dataset berlisensi [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Saat menggunakan atau membagikan data, cantumkan atribusi kepada pembuat, tautkan lisensi, sebutkan perubahan yang dilakukan, dan gunakan hanya untuk tujuan nonkomersial.

## Lima KPI utama

| KPI | Apa yang diukur | Satuan |
| --- | --- | --- |
| 1. Bed Occupancy Rate (BOR) | Proporsi hari tempat tidur yang terisi terhadap total hari tempat tidur yang tersedia selama periode pengamatan | % |
| 2. ALOS Pasien Severity Tinggi (SOI 4) | Rata-rata lama rawat inap pasien dengan tingkat keparahan 4, dibandingkan dengan target klaster unit | Hari |
| 3. 30-Day Readmission Rate | Proporsi episode rawat inap yang diikuti admisi ulang dalam 30 hari setelah pasien keluar | % |
| 4. Average Cost per Patient | Rata-rata biaya pelayanan per pasien dalam periode analisis | Mata uang dataset |
| 5. Door-to-Physician Time (IGD) | Rata-rata waktu sejak pasien tiba di IGD hingga pertama kali diperiksa dokter | Menit |

### Target ALOS untuk pasien SOI 4

Gunakan target sesuai klaster unit saat menilai capaian ALOS. Nilai yang sama dapat menghasilkan status berbeda antarunit.

| Klaster unit | Target ALOS |
| --- | ---: |
| Critical Care | ≤ 10,5 hari |
| General Medicine | ≤ 9,5 hari |
| Spesialis | ≤ 8,0 hari |

Contohnya, ALOS 9 hari memenuhi target Critical Care dan General Medicine, tetapi melebihi target Spesialis. Tinjau juga angka readmisi 30 hari saat mengevaluasi penurunan lama rawat.

## Struktur folder

| Folder | Isi yang disiapkan |
| --- | --- |
| [sql/](sql/) | Skrip DDL untuk skema `oltp` dan `dw` serta kueri perbaikan data |
| [etl/](etl/) | Transformasi Pentaho Data Integration (`.ktr`) |
| [powerbi/](powerbi/) | Dashboard Power BI (`.pbix`) |
| [screenshots/](screenshots/) | Diagram star schema, alur ETL, dan tangkapan layar dashboard |
| [docs/](docs/) | Laporan akhir (`.docx` atau `.pdf`) dan dokumentasi KPI |

## Cara menjalankan proyek

**Status awal** — Repositori ini memuat dokumentasi dan struktur folder. Langkah pengolahan data berikut dapat dijalankan setelah tim menambahkan skrip SQL, transformasi PDI, dan dashboard.

Siapkan PostgreSQL, Pentaho PDI (Spoon), dan Power BI Desktop. Pastikan akun PostgreSQL memiliki hak akses yang diperlukan untuk membuat dan mengisi skema.

1. Kloning repositori dan masuk ke direktori proyek.

   ```bash
   git clone https://github.com/kmilaz/hospital-bi.git hospital-bi-dw
   cd hospital-bi-dw
   ```

2. Buat basis data `db_hospital_bi` jika belum tersedia. Jalankan skrip DDL di `sql/` untuk membuat skema `oltp` dan `dw`.
3. Unduh dataset dari sumber di atas, muat data ke `oltp`, lalu jalankan kueri perbaikan data yang sesuai.
4. Buka berkas `.ktr` di `etl/` melalui Spoon. Sesuaikan koneksi PostgreSQL, jalankan transformasi dimensi lalu fakta, dan pastikan proses selesai tanpa kesalahan.
5. Buka berkas `.pbix` di `powerbi/` melalui Power BI Desktop. Arahkan koneksi PostgreSQL ke `db_hospital_bi` dan pastikan tabel analitik menggunakan **DirectQuery**. Bandingkan hasil KPI dengan kueri di `dw` menggunakan filter periode yang sama.

Simpan kredensial koneksi secara lokal. Periksa berkas transformasi dan laporan sebelum mengunggahnya ke repositori publik.

## Tim pengembang

**Kelas TI 3E** · D4 Teknik Informatika · Politeknik Negeri Malang · TA 2026/2027

| Nama | NIM |
| --- | --- |
| Adam Bahy Maulana | 244107020207 |
| Destian Dwi Hardika | 244107020203 |
| Gaduh Prakoso | 244107020150 |
| Kamila Zahwa | 244107020111 |
| Nur Alfiyanti | 244107020055 |
