# Pengujian LabLoan

Pengujian aplikasi LabLoan dilakukan menggunakan AWS Lambda Test Event, Postman, AWS Management Console, dan Amazon CloudWatch.

## 1. Functional Testing

| Skenario | Expected Result |
|---|---|
| Menambahkan peminjaman | 201 Created |
| Membaca data peminjaman | 200 OK |
| Memperbarui status peminjaman | 200 OK |
| Mengembalikan peralatan | 200 OK |
| Menghapus peminjaman | 204 No Content |
| Menghapus peminjaman aktif | 400 Bad Request |
| Quantity tidak valid | 400 Bad Request |
| Tanggal tidak valid | 400 Bad Request |
| Perubahan status tidak valid | 400 Bad Request |
| ID peminjaman tidak ditemukan | 404 Not Found |

## 2. Persistence Testing

Data peminjaman dibuat melalui Lambda utama dan disimpan pada Amazon S3. Lambda function tambahan dibuat menggunakan source code dan bucket yang sama untuk memastikan data dapat diakses tanpa bergantung pada lifecycle backend. Pengujian juga dilakukan setelah redeployment Lambda utama.

Expected result: Data tetap tersedia dengan ID dan isi yang sama.

## 3. Security Testing

Pengujian mencakup akses API dengan AWS Signature, akses API tanpa autentikasi, akses langsung objek S3 melalui URL publik, pemeriksaan IAM execution role, Block Public Access, enkripsi penyimpanan, dan validasi input.

Expected result: Request terautentikasi berhasil, sedangkan request tanpa izin ditolak.

## 4. Failure/Recovery Testing

Kegagalan disimulasikan dengan mengubah environment variable BUCKET_NAME menjadi nilai yang tidak valid. Setelah request menghasilkan error, penyebab kegagalan diperiksa melalui CloudWatch Logs.

Konfigurasi kemudian dikembalikan ke nilai yang benar dan operasi baca serta tulis diuji kembali.

Expected result: Sistem kembali berfungsi dan data sebelumnya tetap tersedia.

## 5. Cara Menjalankan Lambda Test Event

1. Buka AWS Lambda function.
2. Pilih tab Test.
3. Buat test event baru.
4. Salin isi file JSON sesuai skenario pengujian.
5. Jalankan pengujian dan periksa statusCode serta response.

Ganti YOUR-LOAN-ID dengan UUID data yang sesuai sebelum menjalankan pengujian update atau delete.

## 6. Bukti Pengujian

Screenshot hasil pengujian akhir disimpan pada folder evidence/final/ berdasarkan kategori deployment, functional, persistence, security, recovery, dan cleanup.