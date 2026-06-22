# Data Wilayah Indonesia (Relasi Kode Wilayah BPS - Kemendagri)

Repository ini berisi dump PostgreSQL data relasi kode wilayah BPS dengan kode wilayah administrasi Kemendagri sampai level kelurahan/desa.

Data bersumber dari halaman publik BPS:

https://sig.bps.go.id/bridging-kode/index

## Periode Data

Dataset ini menggunakan periode:

`2025_2.2025` - `2025 Semester 2 (BPS) - 2025 (Kemendagri)`

## File

| File | Keterangan |
| --- | --- |
| `data_wilayah_indonesia.sql` | Dump PostgreSQL siap import |

## Isi Dump

Dump akan membuat 2 tabel:

| Tabel | Keterangan |
| --- | --- |
| `bps_kemendagri_wilayah` | Data relasi wilayah BPS-Kemendagri |
| `bps_kemendagri_scrape_metadata` | Metadata sumber, periode, waktu ekstraksi, dan jumlah baris |

Index yang dibuat:

- `idx_bps_wilayah_level`
- `idx_bps_wilayah_kode_bps`
- `idx_bps_wilayah_kode_kemendagri`
- `idx_bps_wilayah_parent_bps`

## Struktur Tabel Utama

Tabel `bps_kemendagri_wilayah` memiliki kolom:

| Kolom | Keterangan |
| --- | --- |
| `periode_kode` | Kode periode relasi |
| `periode_nama` | Nama periode relasi |
| `level` | Level wilayah: `provinsi`, `kabupaten`, `kecamatan`, `kelurahan` |
| `kode_bps` | Kode wilayah BPS |
| `nama_bps` | Nama wilayah BPS |
| `kode_kemendagri` | Kode wilayah Kemendagri |
| `nama_kemendagri` | Nama wilayah Kemendagri |
| `parent_kode_bps` | Kode BPS parent |
| `parent_kode_kemendagri` | Kode Kemendagri parent |

## Jumlah Data

| Level | Jumlah |
| --- | ---: |
| `provinsi` | 38 |
| `kabupaten` | 514 |
| `kecamatan` | 7291 |
| `kelurahan` | 84331 |
| **Total** | **92174** |

## Metode Pengambilan Data

Data diambil dari layanan publik yang digunakan oleh halaman Kode Relasi BPS-Kemendagri pada situs SIG BPS.

Secara umum, proses pengambilan data dilakukan sebagai berikut:

1. Menggunakan periode relasi `2025_2.2025`.
2. Mengambil daftar provinsi untuk periode tersebut.
3. Menelusuri data secara bertingkat dari `provinsi` ke `kabupaten`, lalu ke `kecamatan`, lalu ke `kelurahan/desa`.
4. Pada setiap level, data relasi BPS-Kemendagri disimpan dalam bentuk pasangan kode dan nama wilayah.
5. Seluruh hasil digabung menjadi satu tabel flat agar mudah di-query di PostgreSQL.
6. Metadata pengambilan data disimpan pada tabel terpisah untuk mencatat periode, sumber, waktu ekstraksi, dan jumlah baris.

Pendekatan bertingkat digunakan karena data level bawah bergantung pada kode parent dari level di atasnya.

## Import ke PostgreSQL

```powershell
psql -h localhost -U postgres -d nama_database -f data_wilayah_indonesia.sql
```

Atau dengan port khusus:

```powershell
psql -h localhost -p 5433 -U postgres -d nama_database -f data_wilayah_indonesia.sql
```

## Contoh Query

Ambil semua provinsi:

```sql
SELECT kode_bps, nama_bps, kode_kemendagri, nama_kemendagri
FROM bps_kemendagri_wilayah
WHERE level = 'provinsi'
ORDER BY kode_bps;
```

Ambil semua kelurahan/desa dalam satu kecamatan BPS:

```sql
SELECT kode_bps, nama_bps, kode_kemendagri, nama_kemendagri
FROM bps_kemendagri_wilayah
WHERE level = 'kelurahan'
  AND parent_kode_bps = '3173010'
ORDER BY kode_bps;
```

Ringkasan jumlah per level:

```sql
SELECT level, COUNT(*) AS total
FROM bps_kemendagri_wilayah
GROUP BY level
ORDER BY level;
```

## Catatan Nama Wilayah

Nama wilayah pada dump disimpan sebagaimana respons data sumber, yaitu banyak menggunakan huruf kapital. Tampilan pada halaman web BPS dapat terlihat dalam format title case karena formatting dilakukan di sisi browser.

## Catatan Penggunaan

Dataset ini disediakan untuk memudahkan analisis, integrasi data, dan kebutuhan referensi kode wilayah. Mohon tetap mencantumkan sumber data dari BPS apabila dataset ini digunakan atau dibagikan kembali.
