# ER System — Employee Requisition Management (Demo)

Aplikasi web untuk mengelola permintaan karyawan baru (Employee Requisition / ER) secara terpusat:
pengajuan data, persetujuan, pemantauan tiap tahap rekrutmen, penugasan PIC, hingga laporan.

**Demo langsung:** https://napusergi.github.io/er-system/

> Ini adalah **versi demo**. Seluruh datanya fiktif dan berjalan sepenuhnya di browser —
> tidak ada server atau database. Setiap kali halaman dimuat ulang, data kembali ke kondisi awal.

## Cara mencoba

Buka demo, lalu login memakai salah satu akun berikut (password semua akun: `demo123`):

| Role | Email |
|---|---|
| Super Admin | `superadmin@demo.com` |
| HR Administrator | `hr.admin@demo.com` |
| HR Staff | `hr.staff@demo.com` |
| Recruiter | `recruiter@demo.com` |
| Hiring Manager | `hiring.manager@demo.com` |

Login sebagai role yang berbeda untuk melihat perbedaan menu dan hak aksesnya.
Untuk menjalankan secara lokal, cukup buka `index.html` di browser (butuh koneksi internet
untuk memuat Chart.js dan SheetJS dari CDN).

## Fitur

- **Dashboard** — ringkasan status ER, Recruitment Funnel 10 tahap, aktivitas terbaru, grafik per divisi.
- **Reports** — laporan dengan filter divisi/status/tanggal, ekspor Excel/CSV, cetak.
- **ER On Process** — tahap berjalan dihitung otomatis, penunjukan dan delegasi PIC per tahap atau per aktivitas, kinerja PIC.
- **To Do List** — tugas pribadi tiap PIC, tandai selesai dengan tanggal otomatis.
- **Administrator** — Upload Data (dengan antrian persetujuan), Sync Database, Audit Log, Approval akun.
- **Tabel interaktif** — klik nama kolom untuk sorting, pencarian ke semua kolom, pilihan jumlah baris dan halaman.
- **Dark mode** — bisa diaktifkan lewat Account Settings.

## Hak akses per role

| Role | Dashboard | Reports | Administrator | ER On Process | Assign PIC | To Do List |
|---|:-:|:-:|---|:-:|:-:|:-:|
| Super Admin | ✓ | ✓ | Upload, Audit Log, Approval, Sync | ✓ (edit tanggal) | ✓ | ✓ |
| HR Administrator | ✓ | ✓ | Upload, Audit Log | ✓ (edit tanggal) | – | ✓ |
| HR Staff | ✓ | – | – | ✓ (lihat) | – | ✓ |
| Recruiter | ✓ | – | – | ✓ (lihat) | – | ✓ |
| Hiring Manager | ✓ | ✓ | – | ✓ (lihat) | ✓ | ✓ |

## Catatan

- Satu file HTML mandiri, tanpa proses build.
- Data, nama, dan akun di dalamnya hanya contoh untuk keperluan demonstrasi.
