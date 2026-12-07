# Rencana Deployment LabLoan

## Lingkungan AWS

Aplikasi menggunakan AWS Academy Cloud Foundations Sandbox dengan region us-east-1.

## Konfigurasi Amazon S3

Buat general purpose bucket dengan nama unik. Aktifkan Block Public Access, nonaktifkan ACL, dan gunakan enkripsi SSE-S3.

Data peminjaman disimpan sebagai objek JSON dengan prefix loans/.

## Konfigurasi AWS Lambda

- Function name: labloan-api
- Runtime: Python 3.12
- Architecture: x86_64
- Handler: lambda_function.lambda_handler
- Execution role: LabRole
- Memory: 128 MB
- Timeout: 15 detik
- Ephemeral storage: 512 MB

Tambahkan environment variable BUCKET_NAME dengan nama bucket yang telah dibuat.

Masukkan source code dari backend/lambda_function.py dan lakukan deployment.

## Konfigurasi HTTP Endpoint

Buat Lambda Function URL menggunakan AWS_IAM authentication dan BUFFERED invocation mode.

Salin Function URL yang dihasilkan AWS.

## Konfigurasi Postman

Buat collection dan gunakan AWS Signature pada bagian Authorization.

Atur region us-east-1 dan service name lambda.

Gunakan kredensial sementara AWS Lab yang valid, termasuk Session Token. Jangan menyimpan kredensial tersebut pada repository.

Tambahkan variable base_url dengan Function URL yang tersedia.

## Verifikasi Deployment

Jalankan GET /loans untuk memastikan Lambda dapat diakses dan membaca penyimpanan S3.

Lanjutkan pengujian POST, GET, PUT, DELETE, validasi input, persistensi data, keamanan, serta failure/recovery.

## Reproduksibilitas

Template konfigurasi tersedia pada folder config/, sedangkan source code tersedia pada folder backend/.

Nama bucket dan Function URL dapat berubah setiap deployment ulang sehingga harus disesuaikan dengan resource yang benar-benar dibuat.

Setelah pengujian selesai, lakukan cleanup sesuai panduan pada docs/cleanup.md.