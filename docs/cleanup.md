# Panduan Cleanup Resource AWS

Cleanup dilakukan setelah seluruh pengujian, screenshot, log, dan rekaman video demo selesai.

## 1. Persiapan

Pastikan source code telah disimpan pada repository GitHub dan seluruh bukti pengerjaan telah disimpan di luar AWS Sandbox.

Simpan salinan data pengujian apabila diperlukan.

## 2. Menghapus Lambda Function URL

Buka AWS Lambda, pilih labloan-api, kemudian buka Configuration dan Function URL.

Hapus Function URL untuk menonaktifkan akses HTTP terhadap aplikasi.

## 3. Menghapus Lambda Function

Hapus Lambda function labloan-api dan labloan-persistence-test apabila tersedia.

Pastikan tidak ada Lambda function tambahan milik proyek yang masih tersisa.

## 4. Menghapus Amazon S3 Bucket

Buka Amazon S3 dan pilih bucket LabLoan.

Gunakan fitur Empty untuk menghapus seluruh objek pada bucket proyek.

Setelah bucket kosong, hapus bucket tersebut.

Jika versioning aktif, seluruh versi objek dan delete marker juga harus dihapus.

## 5. Menghapus CloudWatch Logs

Buka Amazon CloudWatch dan pilih Log groups.

Hapus log group milik proyek:

- /aws/lambda/labloan-api
- /aws/lambda/labloan-persistence-test

Langkah ini dilakukan jika diizinkan oleh lingkungan AWS Lab.

## 6. Verifikasi

Periksa kembali daftar Lambda functions, S3 buckets, dan CloudWatch Log groups untuk memastikan resource proyek telah dihapus.

Simpan screenshot hasil cleanup sebagai bukti.

Jangan menghapus LabRole atau resource bawaan AWS Academy.

## 7. Mengakhiri Sesi Lab

Akhiri sesi AWS Lab setelah seluruh pekerjaan selesai.

Apabila terdapat pembatasan izin penghapusan resource, dokumentasikan pesan error dan perhatikan mekanisme cleanup otomatis pada AWS Sandbox.