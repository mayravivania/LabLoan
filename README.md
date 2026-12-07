# LabLoan — Laboratory Equipment Loan Management System

## Identitas Proyek

- Nama: Mayravivania Syahda Charisa
- NIU: 538308
- Mata Kuliah: Cloud Computing
- Track: Track C — Serverless

## Deskripsi Proyek

LabLoan merupakan aplikasi berbasis cloud untuk mengelola peminjaman dan pengembalian peralatan laboratorium. Aplikasi membantu petugas laboratorium mencatat informasi peminjam, peralatan, jumlah, tanggal peminjaman, batas pengembalian, serta status peminjaman.

Sistem mendukung operasi Create, Read, Update, dan Delete (CRUD), validasi masukan, serta pengelolaan status peminjaman.

## Arsitektur Sistem

![Architecture Diagram](docs/architecture.png)

Alur komunikasi:

Client/Postman → Lambda Function URL → AWS Lambda → Amazon S3

AWS IAM digunakan untuk autentikasi dan pengaturan hak akses, sedangkan CloudWatch digunakan untuk monitoring dan logging.

## Teknologi yang Digunakan

| Teknologi | Fungsi |
|---|---|
| AWS Lambda | Menjalankan logika backend |
| Lambda Function URL | Menyediakan endpoint HTTPS |
| Amazon S3 | Menyimpan objek JSON |
| AWS IAM | Autentikasi dan pengaturan hak akses |
| Amazon CloudWatch | Monitoring dan logging |
| Python | Bahasa pemrograman backend |
| Boto3 dan Botocore | Interaksi dengan layanan AWS |
| Postman | Pengujian API |

## Alasan Pemilihan Arsitektur

Pendekatan serverless dipilih karena tidak membutuhkan pengelolaan virtual machine secara manual dan sesuai dengan aplikasi berskala kecil.

Rancangan awal menggunakan API Gateway dan DynamoDB. Namun, karena keterbatasan akses layanan pada AWS Academy Cloud Foundations Sandbox, kedua layanan tersebut digantikan dengan Lambda Function URL dan Amazon S3.

Lambda Function URL menyederhanakan penyediaan endpoint HTTP, tetapi memiliki fitur pengelolaan API yang lebih terbatas dibanding API Gateway.

Amazon S3 menyediakan penyimpanan objek yang terpisah dari lifecycle backend. Namun, S3 tidak memiliki kemampuan query dan transaksi seperti database sehingga penggunaannya dibatasi pada pencatatan peminjaman sederhana.

## Fitur Aplikasi

- Menambahkan data peminjaman.
- Menampilkan seluruh data peminjaman.
- Memperbarui informasi peminjaman.
- Menyetujui atau menolak pengajuan.
- Mencatat pengembalian peralatan.
- Menghapus data peminjaman.
- Melakukan validasi jumlah, tanggal, dan status.
- Mencegah penghapusan peminjaman aktif.

## Entitas Data

Sistem menggunakan satu entitas utama, yaitu Loan.

Setiap data peminjaman disimpan sebagai objek JSON terpisah pada Amazon S3 dengan format:

`loans/{loan_id}.json`

Atribut data meliputi loan_id, borrower_name, borrower_id, equipment_name, quantity, purpose, loan_date, due_date, return_date, status, created_at, dan updated_at.

ID peminjaman dibuat secara otomatis menggunakan UUID.

## API Endpoints

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | /loans | Membuat data peminjaman |
| GET | /loans | Menampilkan seluruh data peminjaman |
| PUT | /loans/{id} | Memperbarui data peminjaman |
| DELETE | /loans/{id} | Menghapus data peminjaman |

Seluruh endpoint ditangani oleh satu Lambda function melalui routing berdasarkan HTTP method dan request path.

## Status Peminjaman

- Pending: pengajuan menunggu persetujuan.
- Borrowed: peralatan sedang dipinjam.
- Returned: peralatan telah dikembalikan.
- Rejected: pengajuan ditolak.

## Dependencies dan Setup

Dependencies aplikasi tersedia pada backend/requirements.txt.

Template konfigurasi AWS tersedia pada folder config/.

Untuk menyiapkan environment lokal, jalankan `bash setup-local.sh` atau instal dependencies menggunakan `python -m pip install -r backend/requirements.txt`.

## Deployment

1. Aktifkan AWS Learner Lab pada region us-east-1.
2. Buat Amazon S3 bucket dengan Block Public Access dan SSE-S3.
3. Buat AWS Lambda function menggunakan runtime Python.
4. Gunakan existing IAM execution role LabRole.
5. Atur environment variable BUCKET_NAME.
6. Deploy source code lambda_function.py.
7. Buat Lambda Function URL menggunakan AWS_IAM.
8. Konfigurasikan Postman menggunakan AWS Signature Version 4.
9. Lakukan pengujian endpoint.

Panduan lengkap tersedia pada docs/deployment-plan.md.

## Pengujian

Pengujian terdiri dari:

- Functional Testing: menguji operasi CRUD dan aturan bisnis.
- Persistence Testing: menguji ketersediaan data setelah redeployment backend dan melalui Lambda function baru.
- Security Testing: menguji autentikasi API, private S3 bucket, IAM, enkripsi, dan validasi input.
- Failure/Recovery Testing: menyimulasikan kegagalan konfigurasi storage dan melakukan pemulihan.

Skenario pengujian tersedia pada folder tests/. Bukti pengujian akhir tersedia pada evidence/final/.

## Keamanan Sistem

Lambda Function URL menggunakan AWS_IAM authentication dengan request yang ditandatangani menggunakan AWS Signature Version 4.

Amazon S3 dikonfigurasi sebagai private bucket dengan Block Public Access dan server-side encryption.

Backend menggunakan IAM execution role untuk mengakses penyimpanan tanpa menyimpan access key atau secret key pada source code.

## Keterbatasan Sistem

Aplikasi belum memiliki frontend, autentikasi pengguna pada level aplikasi, pengelolaan inventaris otomatis, maupun penanganan transaksi peminjaman bersamaan.

S3 digunakan sebagai object storage untuk aplikasi sederhana dan tidak menyediakan kemampuan relational database.

AWS Sandbox bersifat sementara sehingga resource dapat terhapus ketika sesi lab berakhir. Dokumentasi deployment dan source code disediakan agar infrastruktur dapat dibuat kembali.

## Repository

https://github.com/mayravivania/LabLoan