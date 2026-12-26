# BAB II. DRIVER ARSITEKTUR (LANGKAH 1 ADD)

## 2.1 Kebutuhan fungsional utama

**Tabel 2.1 Use case**

| **ID** | **Use case**                    | **Alasan arsitektural**                                  |
|--------|---------------------------------|----------------------------------------------------------|
| UC-01  | Lihat rekap terpusat            | Jalur baca tersibuk; agregasi lintas mata kuliah.        |
| UC-02  | Cari dan filter mata kuliah     | Menentukan bentuk data dan antarmuka dasbor.             |
| UC-03  | Catat presensi (online/offline) | Jalur tulis kritis: antrean lokal, idempotensi, konflik. |
| UC-04  | Unduh laporan PDF/Excel         | Beban komputasi berbeda; format dapat bertambah.         |
| UC-05  | Peringatan kehadiran rendah     | Proses asinkron yang tidak boleh memperlambat rekap.     |
| UC-06  | Sinkron data SIAKAD             | Integrasi dengan sistem lama.                            |
| UC-07  | Pantau kepatuhan pengisian      | Menandai rekap yang belum lengkap.                       |

**Tabel 2.2 Aturan bisnis**

| **ID** | **Aturan bisnis (asumsi rancangan)**                                                    |
|--------|-----------------------------------------------------------------------------------------|
| BR-01  | Hanya dosen pengampu yang boleh mencatat atau mengoreksi presensi kelasnya.             |
| BR-02  | Mahasiswa hanya melihat rekapnya sendiri.                                               |
| BR-03  | Kirim ulang dengan kunci idempotensi yang sama tidak menambah data.                     |
| BR-04  | Koreksi dengan versi dasar yang usang ditolak sebagai konflik, tidak ditimpa diam-diam. |
| BR-05  | Mata kuliah dengan pertemuan belum terinput diberi tanda "data belum lengkap".          |

## 2.2 Skenario atribut kualitas

Atribut mengacu pada ISO/IEC 25010:2023 \[2\]; skenario memakai enam bagian \[3\]. QA-01 sampai QA-03 berasal dari tiga skenario UTS. QA-04 diturunkan dari target pembaruan 1 menit (SK-03 dan ADR-002 UTS), QA-06 dari ASR-03, sedangkan QA-05 ditambahkan pada final project.

| **Bagian**     | **QA-01 Efisiensi kinerja**                    |
|----------------|------------------------------------------------|
| Sumber         | Mahasiswa aktif                                |
| Stimulus       | Meminta rekap seluruh mata kuliah (GET /rekap) |
| Artefak        | API Gateway, Rekap Service, cache, read model  |
| Lingkungan     | Jam sibuk, ±1.000 pengguna aktif               |
| Respons        | Rekap disajikan dari cache atau read model     |
| Ukuran respons | p95 waktu muat ≤ 2 detik; error teknis \< 1%   |

| **Bagian**     | **QA-02 Kapabilitas interaksi (usability)**        |
|----------------|----------------------------------------------------|
| Sumber         | Mahasiswa baru                                     |
| Stimulus       | Mencari hadir, izin, sakit, alpa, dan persentase   |
| Artefak        | Dasbor PWA                                         |
| Lingkungan     | Operasi normal pada smartphone                     |
| Respons        | Ringkasan satu halaman dengan pencarian dan filter |
| Ukuran respons | Ditemukan dalam ≤ 2 klik tanpa bantuan             |

| **Bagian**     | **QA-03 Keandalan: toleransi gangguan jaringan**                                          |
|----------------|-------------------------------------------------------------------------------------------|
| Sumber         | Dosen pengampu                                                                            |
| Stimulus       | Menyimpan presensi saat jaringan putus                                                    |
| Artefak        | AntreanLokal, SyncEngine, Presensi Service                                                |
| Lingkungan     | Jaringan kampus/seluler tidak stabil                                                      |
| Respons        | Simpan lokal, tampilkan status offline, kirim otomatis                                    |
| Ukuran respons | 0 catatan hilang atau ganda; terkirim ≤ 1 menit setelah tersambung, saat aplikasi terbuka |

| **Bagian**     | **QA-04 Keandalan: kesegaran rekap**                             |
|----------------|------------------------------------------------------------------|
| Sumber         | Presensi Service / SIAKAD                                        |
| Stimulus       | Presensi baru diterima SIAKAD                                    |
| Artefak        | Broker, projector, read model, cache                             |
| Lingkungan     | Operasi normal dan puncak                                        |
| Respons        | Read model diperbarui dan cache dibatalkan                       |
| Ukuran respons | Tampil di rekap ≤ 1 menit; selisih dikoreksi rekonsiliasi harian |

| **Bagian**     | **QA-05 Keamanan**                                 |
|----------------|----------------------------------------------------|
| Sumber         | Pengguna tidak berwenang                           |
| Stimulus       | Membaca rekap orang lain atau mengisi kelas lain   |
| Artefak        | API Gateway dan layanan                            |
| Lingkungan     | Token sah tetapi hak tidak sesuai                  |
| Respons        | Ditolak (403) dan dicatat                          |
| Ukuran respons | 0 data bocor atau berubah pada seluruh uji negatif |

| **Bagian**     | **QA-06 Kemudahan pemeliharaan**                                      |
|----------------|-----------------------------------------------------------------------|
| Sumber         | Pengembang                                                            |
| Stimulus       | Menambah format laporan baru                                          |
| Artefak        | EksporService                                                         |
| Lingkungan     | Lingkungan pengembangan                                               |
| Respons        | Tambah implementasi PembuatLaporan dan uji                            |
| Ukuran respons | ≤ 2 hari kerja; tidak mengubah Presensi Service dan basis data SIAKAD |

### Utility tree dan prioritas

<p align="center"><img src="images/gambar-2-1-utility-tree.png" alt="gambar-2-1-utility-tree" width="412"></p>

*Gambar 2.1 Utility tree (kepentingan bisnis, kesulitan teknis). Diagram konseptual, bukan UML.*

QA-01, QA-03, dan QA-04 bernilai (H,H) sehingga menjadi ASR utama: ketiganya menyentuh masalah utama dan menuntut keputusan struktural. QA-02 dan QA-05 penting bagi bisnis dengan kesulitan menengah. QA-06 berprioritas menengah. Pemetaan ASR UTS: ASR-01 → QA-01; ASR-02 → QA-03; ASR-03 → QA-06 dan CON-01. Penilaian QA-02 tetap (H,M) seperti UTS.

## 2.3 Kendala

**Tabel 2.3 Kendala**

| **ID** | **Kendala**                                                                      | **Sumber**         | **Dampak desain**                |
|--------|----------------------------------------------------------------------------------|--------------------|----------------------------------|
| CON-01 | SIAKAD tetap system of record; basis datanya tidak diakses atau diubah langsung. | ASR-03 UTS         | Integrasi lewat adapter dan API. |
| CON-02 | Tim pengembang tiga orang.                                                       | Komposisi kelompok | Jumlah unit deploy harus kecil.  |
| CON-03 | Diakses lewat smartphone dan web pada jaringan fluktuatif.                       | Wawancara, UTS     | PWA dengan penyimpanan lokal.    |

## 2.4 Concern

**Tabel 2.4 Concern**

| **ID** | **Concern**                                                                |
|--------|----------------------------------------------------------------------------|
| CRN-01 | Log terstruktur dan audit perubahan presensi tanpa data sensitif berlebih. |
| CRN-02 | Penanganan kegagalan, pesan ganda, dan konflik sinkronisasi.               |
| CRN-03 | Data belum lengkap harus terlihat, bukan dihitung sebagai alpa.            |

## 2.5 Daftar driver terpilih

**Tabel 2.5 Urutan pengerjaan**

| **Prioritas** | **Driver**                                | **Status awal** |
|---------------|-------------------------------------------|-----------------|
| 1             | CON-01, CON-02, UC-06                     | Belum           |
| 2             | QA-01, QA-02, UC-01, UC-02, UC-07, CRN-03 | Belum           |
| 3             | QA-03, QA-04, UC-03, UC-05, CRN-02        | Belum           |
| 4             | QA-05, QA-06, UC-04, CON-03, CRN-01       | Belum           |

---

[← Sebelumnya](BAB1-pendahuluan.md) | [Beranda](README.md) | [Berikutnya →](BAB3-iterasi-add.md)
