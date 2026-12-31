# Aumo Finance

Sistem informasi keuangan dan akuntansi terintegrasi, berorientasi presisi. Repositori ini berisi REST API dan layanan pengarsipan (tanpa aplikasi web atau mobile).

## Fitur

- Bagan Akun (Chart of Accounts)
- Entri jurnal, termasuk jurnal penyesuaian, koreksi, pembalik, dan penutup
- Buku Besar (akun permanen dan sementara)
- Neraca Saldo (belum disesuaikan, disesuaikan, setelah penutupan)
- Kertas Kerja
- Laporan Keuangan (posisi keuangan, laba rugi, laba ditahan, arus kas)
- Manajemen Periode Akuntansi
- Dasbor, notifikasi, dan pengaturan akun

## Struktur

| Folder                     | Isi                               | Teknologi                              |
| -------------------------- | --------------------------------- | -------------------------------------- |
| `backend/AumoBackend`      | REST API dan logika akuntansi     | ASP.NET Core (.NET 10), EF Core, PostgreSQL |
| `backend/AumoBackend.Test` | Uji unit, integrasi, arsitektur   | xUnit, Testcontainers                  |
| `archiver-service`         | Pengarsipan jurnal periode tutup  | C++, CMake, libpqxx, Poco              |
| `ruby_finance`             | Contoh uji buku besar sederhana   | Ruby                                   |
| `docs`                     | Dokumentasi                       | Markdown                               |

Lapisan backend:

| Proyek             | Peran                                     |
| ------------------ | ----------------------------------------- |
| `AuDomain`         | Aturan akuntansi murni                    |
| `AuApplication`    | Antarmuka layanan, DTO, pengaturan        |
| `AuInfrastructure` | Akses data dan implementasi layanan       |
| `AuApi`            | Controller, middleware, titik masuk       |

## API

Seluruh rute controller berawalan `/api/v1`. Autentikasi memakai cookie (`AumoFinance.Session`) atau JWT Bearer. Cookie bersifat `Secure`, sehingga memerlukan HTTPS.

| Alamat                          | Fungsi                |
| ------------------------------- | --------------------- |
| `/reference`                    | Dokumentasi API       |
| `/openapi/v1.json`              | Spesifikasi OpenAPI   |
| `/health`, `/api/v1/health`     | Pemeriksaan kesehatan |

## Konfigurasi

| Variabel lingkungan                    | Keterangan                                   |
| -------------------------------------- | -------------------------------------------- |
| `ConnectionStrings__DefaultConnection` | Wajib. Koneksi PostgreSQL                    |
| `Jwt__SigningKey`                      | Wajib. Minimal 32 karakter                   |
| `Jwt__Issuer`, `Jwt__Audience`         | Opsional                                     |
| `AllowedOrigins__0`, `__1`, dst.       | Daftar origin CORS                           |
| `Redis__Url`                           | Opsional. Tanpa Redis, cache memakai memori  |
| `AWS__EndpointUrlS3`, `AWS__AccessKeyId`, `AWS__SecretAccessKey`, `AWS__Region`, `AWS__Bucket` | Penyimpanan avatar (S3-compatible) |
| `ApiIndonesia__ApiKey`                 | Data pasar di halaman Home                   |
| `AdminSettings__InitialAdminEmail`     | Opsional. Akun terdaftar yang dijadikan Admin |
| `DATABASE_URL`                         | Opsional. Koneksi khusus archiver            |
| `ARCHIVE_INTERVAL_MINUTES`             | Interval archiver, bawaan `360`              |
| `ARCHIVE_PURGE_ENABLED`                | Bawaan `true` (lihat peringatan)             |

Jangan menyimpan rahasia di dalam repositori.

## Pengarsipan

Archiver menyalin jurnal periode tertutup ke `archive."GeneralJournal"`.

> **Peringatan:** secara bawaan, archiver juga **menghapus** baris sumber yang sudah terarsip. Setel `ARCHIVE_PURGE_ENABLED=false` untuk menyalin saja.

## Menjalankan

Prasyarat: .NET SDK 10, PostgreSQL, dan variabel wajib di atas.

```bash
dotnet run --project backend/AumoBackend/AuApi
```

Pengujian (memerlukan Docker):

```bash
dotnet test backend/AumoBackend.Test/AumoBackend.Test.csproj
```

## Deploy

`Dockerfile` di root membangun satu kontainer berisi Nginx (port `10000`), ASP.NET Core, dan archiver, yang dikelola Supervisor.

## Dokumentasi

Sebagian dokumen berikut belum mengikuti struktur terbaru. Jika berbeda, kode menjadi acuan.

- [Identitas repo](docs/IDENTITAS-REPO.md)
- [Peta repo](docs/PETA-REPO.md)
- [Fase 2: rapikan ASP.NET Core](docs/FASE-2-RAPIKAN-ASPNET-CORE.md)
- [Pemisahan backend](docs/PEMISAHAN-BACKEND.md)
