# BAB III. ITERASI ADD 3.0 (LANGKAH 2–7)

## 3.1 Peta iterasi

**Tabel 3.1 Rencana iterasi**

| **Iterasi** | **Tujuan**                         | **Driver**                          | **Keluaran**                                         |
|-------------|------------------------------------|-------------------------------------|------------------------------------------------------|
| 1           | Struktur keseluruhan dan integrasi | CON-01, CON-02, UC-06               | Tiga layanan, adapter; ADR-003                       |
| 2           | Jalur baca rekap                   | QA-01, QA-02, UC-01, 02, 07, CRN-03 | Read model, cache, dasbor; ADR-001                   |
| 3           | Presensi offline dan sinkronisasi  | QA-03, QA-04, UC-03, 05, CRN-02     | Antrean lokal, event, rekonsiliasi; ADR-002, ADR-004 |
| 4           | Keamanan, ekspor, deployment       | QA-05, QA-06, UC-04, CON-03, CRN-01 | RBAC, Strategy, cloud                                |

## 3.2 Iterasi 1: struktur keseluruhan dan integrasi

### Langkah 2 dan 3: tujuan, driver, elemen

Tujuan: membentuk struktur yang sanggup dikerjakan tiga orang tanpa menyentuh basis data SIAKAD. Driver: CON-01, CON-02, UC-06. Kedua kendala didahulukan karena membatasi semua pilihan berikutnya.

Elemen: seluruh sistem. Kondisi awal: rancangan UTS berisi Rekap, Presensi, Mata Kuliah, Mahasiswa, dan Notifikasi Service.

### Langkah 4: alternatif konsep

| **Driver**     | **Alternatif A (+ / −)**                                                          | **Alternatif B (+ / −)**                                                                            | **Pilihan dan alasan**                                                                                          |
|----------------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| CON-02         | Modular monolith. + operasi sederhana. − skala rekap ikut skala seluruh aplikasi. | Microservices halus seperti sketsa UTS (5 layanan). + mandiri. − terlalu banyak unit untuk 3 orang. | Jalan tengah: microservices berbutir kasar, 3 layanan. Mempertahankan P-01 UTS dengan beban operasi terkendali. |
| CON-01 / UC-06 | Adapter API. + isolasi perubahan SIAKAD. − perlu pemetaan data.                   | Baca/tulis basis data SIAKAD langsung. + cepat dibuat. − coupling skema, melanggar CON-01.          | A.                                                                                                              |

### Langkah 5: elemen dan antarmuka

| **Elemen**         | **Tanggung jawab dan kontrak**                                                                              |
|--------------------|-------------------------------------------------------------------------------------------------------------|
| Presensi Service   | Menerima presensi, menyimpan outbox, meneruskan ke SIAKAD. POST /sesi/{id}/presensi; GET /sesi/{id}/status. |
| Rekap Service      | Menyimpan data referensi dan read model. GET /rekap; GET /rekap/ekspor.                                     |
| Notifikasi Service | Berlangganan event kehadiran.rendah.                                                                        |
| SiakadAdapter      | kirimPresensi(sesi); ambilPerubahan(sejak); berada di dalam Presensi Service.                               |

### Langkah 6: sketsa dan keputusan

PWA → API Gateway → { Presensi Service → SiakadAdapter → SIAKAD ; Rekap Service } ; Notifikasi Service

### Langkah 7: analisis dan status

| **Driver** | **Status desain** | **Bukti / tindak lanjut**                                         |
|------------|-------------------|-------------------------------------------------------------------|
| CON-01     | Selesai ditangani | Gambar 4.11, 4.14; kontrak API SIAKAD belum diverifikasi (AS-01). |
| CON-02     | Selesai ditangani | ADR-003; tiga unit deploy.                                        |
| UC-06      | Sebagian          | Mekanisme pembaruan dilanjutkan di iterasi 3.                     |

Perubahan dari UTS: Mahasiswa Service dan Mata Kuliah Service tidak lagi menjadi layanan terpisah. Datanya disalin sebagai data referensi di Rekap Service, sehingga satu permintaan rekap tidak memerlukan panggilan berantai.

## 3.3 Iterasi 2: jalur baca rekap

### Langkah 2 dan 3: tujuan, driver, elemen

Tujuan: menampilkan semua mata kuliah dalam satu halaman dengan p95 ≤ 2 detik. Driver: QA-01, QA-02, UC-01, UC-02, UC-07, CRN-03.

Elemen: Rekap Service dan dasbor PWA dari iterasi 1.

### Langkah 4: alternatif konsep

| **Driver** | **Alternatif A (+ / −)**                                                                             | **Alternatif B (+ / −)**                                                                                     | **Pilihan dan alasan**                                                                                             |
|------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| QA-01      | API Composition saat permintaan. + data lebih segar. − latensi bertambah dan bergantung pada SIAKAD. | Read model + Cache-Aside (CQRS) \[4\]. + baca cepat, tetap jalan saat SIAKAD lambat. − eventual consistency. | B, sesuai ADR-001. API Composition pada UTS hanya dipakai untuk menyusun respons dari data internal Rekap Service. |
| QA-02      | Halaman per mata kuliah. + muatan kecil. − banyak klik (masalah saat ini).                           | Dasbor tunggal dengan filter di klien. + 0–2 klik. − muatan awal lebih besar.                                | B; data satu mahasiswa per semester diperkirakan kecil.                                                            |

### Langkah 5: elemen dan antarmuka

| **Elemen**         | **Tanggung jawab dan kontrak**                                                                          |
|--------------------|---------------------------------------------------------------------------------------------------------|
| Projector          | Mengubah event presensi menjadi baris read model; upsert berdasarkan (nim, kelas, pertemuan) dan versi. |
| RekapQuery         | getRekap(nim): hadir, izin, sakit, alpa, persentase, lengkap, diperbarui.                               |
| CacheRekap (Redis) | Kunci per mahasiswa, TTL 60 detik, dibatalkan saat ada event; jika gagal, baca read model.              |
| Dasbor             | Satu halaman, pencarian, filter, tanda "data belum lengkap", waktu pembaruan.                           |

### Langkah 6: sketsa dan keputusan

PWA → Gateway → RekapQuery → CacheRekap ⇢ (miss) ReadModel  
Projector → ReadModel → hapus cache

### Langkah 7: analisis dan status

| **Driver**          | **Status desain** | **Bukti / tindak lanjut**                                                       |
|---------------------|-------------------|---------------------------------------------------------------------------------|
| QA-01               | Sebagian          | Desain tersedia (Gambar 4.4); kapasitas 200 permintaan/detik belum diuji beban. |
| QA-02, UC-01, UC-02 | Selesai ditangani | Dasbor tunggal; uji pengguna belum dilakukan.                                   |
| UC-07, CRN-03       | Selesai ditangani | Penanda kelengkapan per mata kuliah; daftar kelas belum lengkap untuk Prodi.    |

Risiko: TTL dan jeda event membuat data tampak usang. Mitigasi: tampilkan waktu pembaruan terakhir.

## 3.4 Iterasi 3: presensi offline, sinkronisasi, dan event

### Langkah 2 dan 3: tujuan, driver, elemen

Tujuan: presensi tidak hilang saat jaringan putus dan rekap diperbarui ≤ 1 menit. Driver: QA-03, QA-04, UC-03, UC-05, CRN-02. Konflik antardriver: ketersediaan offline melawan konsistensi.

Elemen: PWA, Presensi Service, saluran menuju Rekap dan Notifikasi Service.

### Langkah 4: alternatif konsep

| **Driver** | **Alternatif A (+ / −)**                                           | **Alternatif B (+ / −)**                                                                     | **Pilihan dan alasan**              |
|------------|--------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-------------------------------------|
| QA-03      | Hanya online + tombol coba lagi. + sederhana. − data dapat hilang. | Antrean lokal (IndexedDB) + idempotency key. + tahan putus. − konflik dan data di perangkat. | B, sesuai taktik offline-first UTS. |
| QA-04      | Batch ETL berkala. + mudah. − jeda panjang.                        | Event + outbox + rekonsiliasi harian. + mendekati real time. − perlu broker dan deduplikasi. | B, sesuai ADR-002 \[5\].            |
| CRN-02     | Last-write-wins. + tanpa intervensi. − koreksi bisa tertimpa.      | Versi optimistik, konflik ditinjau dosen. + aman. − satu langkah tambahan.                   | B.                                  |

### Langkah 5: elemen dan antarmuka

| **Elemen**                | **Tanggung jawab dan kontrak**                                                                       |
|---------------------------|------------------------------------------------------------------------------------------------------|
| AntreanLokal / SyncEngine | Simpan perintah KirimPresensiCommand; kirim ulang dengan jeda bertahap; hapus setelah TERKONFIRMASI. |
| Presensi Service          | Validasi hak dan versi; transaksi sesi + outbox; balas 202, 403, 409, atau 422.                      |
| Pekerja outbox            | Menulis ke SIAKAD lalu menerbitkan presensi.dikonfirmasi.                                            |
| Pemantau SIAKAD           | Membaca perubahan yang diinput langsung di SIAKAD tiap 30 detik (perlu dukungan API).                |
| Rekonsiliasi              | Job dini hari membandingkan SIAKAD dengan read model.                                                |
| Notifikasi                | Rekap Service menerbitkan kehadiran.rendah saat ambang terlewati; satu kali per perubahan status.    |

### Langkah 6: sketsa dan keputusan

Dosen → AntreanLokal ⇢ Presensi Service → \[outbox\] → SiakadAdapter → SIAKAD  
└→ Broker → Projector → ReadModel  
Rekap → Broker → Notifikasi

### Langkah 7: analisis dan status

| **Driver**           | **Status desain** | **Bukti / tindak lanjut**                                                            |
|----------------------|-------------------|--------------------------------------------------------------------------------------|
| QA-03, UC-03, CRN-02 | Selesai ditangani | ADR-004; prototipe logika server lulus (Tabel 5.3). Antrean di peramban belum diuji. |
| QA-04                | Sebagian          | ADR-002; target 1 menit bergantung pada AS-01 dan belum diukur.                      |
| UC-05, UC-06         | Selesai ditangani | Gambar 4.5, 4.13.                                                                    |

Keterbatasan: sinkronisasi latar belakang PWA tidak didukung seragam oleh semua peramban, sehingga antrean juga dikirim saat aplikasi dibuka kembali. Data lokal hanya bertahan selama penyimpanan peramban tidak dibersihkan.

## 3.5 Iterasi 4: keamanan, ekspor, dan deployment

### Langkah 2 dan 3: tujuan, driver, elemen

Tujuan: membatasi akses, memudahkan penambahan format laporan, dan menentukan penempatan. Driver: QA-05, QA-06, UC-04, CON-03, CRN-01.

Elemen: API Gateway, ketiga layanan, EksporService, infrastruktur.

### Langkah 4: alternatif konsep

| **Driver**    | **Alternatif A (+ / −)**                                         | **Alternatif B (+ / −)**                                                                        | **Pilihan dan alasan**                                       |
|---------------|------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| QA-05         | RBAC saja. + sederhana. − mahasiswa lain bisa lolos.             | RBAC + pemeriksaan kepemilikan objek. + akses tepat. − perlu data relasi dan lebih banyak uji.  | B.                                                           |
| QA-06 / UC-04 | if/else per format. + cepat. − berubah di satu kelas besar.      | Strategy PembuatLaporan \[6\]. + terisolasi. − lebih banyak kelas.                              | B.                                                           |
| Deployment    | VM kampus (IaaS/on-premise). + data di kampus. − operasi manual. | PaaS kontainer dan data terkelola. + failover dan skala. − biaya, perlu VPN dan kebijakan data. | B sebagai usulan; A jadi cadangan jika data wajib di kampus. |

### Langkah 5: elemen dan antarmuka

| **Elemen**        | **Tanggung jawab dan kontrak**                             |
|-------------------|------------------------------------------------------------|
| API Gateway       | TLS, verifikasi token, rate limit, routing.                |
| Otorisasi layanan | Cek nim dari token (mahasiswa) dan pengampu kelas (dosen). |
| EksporService     | ekspor(format, data): File.                                |
| Audit             | Catat pelaku, waktu, kelas, versi lama dan baru.           |

### Langkah 6: sketsa dan keputusan

Internet → LB/Gateway → kontainer (presensi ×2, rekap ×2, notifikasi ×1) → PostgreSQL HA, Redis, Broker  
Presensi Service → VPN → SIAKAD

### Langkah 7: analisis dan status

| **Driver**    | **Status desain** | **Bukti / tindak lanjut**                               |
|---------------|-------------------|---------------------------------------------------------|
| QA-05, CRN-01 | Selesai ditangani | Kontrol akses dan audit dirancang; uji penetrasi belum. |
| QA-06, UC-04  | Selesai ditangani | Gambar 4.15; pengukuran usaha belum.                    |
| CON-03        | Selesai ditangani | PWA, Gambar 4.10.                                       |

Status akhir: semua driver punya keputusan desain. QA-01 dan QA-04 tetap "Sebagian" sampai ada uji beban dan API SIAKAD terverifikasi.

---

[← Sebelumnya](BAB2-driver-arsitektur.md) | [Beranda](README.md) | [Berikutnya →](BAB4-desain-diagram-views.md)
