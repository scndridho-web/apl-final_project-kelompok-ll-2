# BAB V. EVALUASI, ADR, DAN PELACAKAN

## 5.1 Evaluasi ATAM

Metode: ATAM yang disederhanakan \[3\], dipilih karena kinerja, konsistensi, ketersediaan, dan biaya saling bersaing. Bentuk: walkthrough desain saat penyusunan draf (23 Desember 2026) atas skenario utility tree dan Gambar 4.1–4.16. Keterbatasan: belum ada lokakarya dengan dosen, mahasiswa, BTIK, atau Administrasi Akademik, dan belum ada uji pada infrastruktur kampus.

**Tabel 5.1 Perbandingan alternatif (skor 1–5, penilaian tim, bukan pengukuran)**

| **Alternatif**                   | **QA-01 (bobot 5)** | **Kesegaran (4)** | **Gangguan SIAKAD (4)** | **Kesederhanaan (3)** | **Total** |
|----------------------------------|---------------------|-------------------|-------------------------|-----------------------|-----------|
| A: rekap di dalam SIAKAD         | 2                   | 5                 | 1                       | 4                     | 46        |
| B: layanan terpisah + read model | 4                   | 3                 | 4                       | 3                     | 57        |

**Tabel 5.2 Analisis ATAM**

| **QA** | **Pendekatan**              | **Sensitivitas / trade-off**                    | **Risiko (R) / non-risiko (NR)**                                                                    |
|--------|-----------------------------|-------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| QA-01  | Read model, cache, replika  | TTL, pool koneksi; cepat vs segar               | R1: kapasitas belum diuji; cache kosong serentak membebani DB.                                      |
| QA-02  | Dasbor tunggal              | Ukuran muatan; ringkas vs lengkap               | R2: belum diuji pada mahasiswa baru.                                                                |
| QA-03  | Antrean lokal, idempotensi  | Jeda retry; offline vs konflik                  | R3: penyimpanan peramban terhapus sebelum terkirim. NR: kirim ulang tidak menggandakan (prototipe). |
| QA-04  | Outbox, event, rekonsiliasi | Interval pantau 30 detik; segar vs beban SIAKAD | R4: API SIAKAD tidak mendukung pembacaan perubahan.                                                 |
| QA-05  | RBAC + kepemilikan objek    | Kemutakhiran data pengampu                      | R5: data pengampu usang.                                                                            |
| QA-06  | Strategy, Adapter           | Stabilitas kontrak                              | NR bersyarat: format baru tidak menyentuh presensi.                                                 |
| UC-07  | Penanda data belum lengkap  | Kepatuhan pengisian                             | R6: dosen belum mengisi; arsitektur hanya dapat menandai.                                           |

Non-risiko dari UTS "layanan rekap read-only sehingga pencatatan di SIAKAD tidak terganggu" tetap berlaku untuk Rekap Service. Namun final project menambahkan Presensi Service sebagai jalur tulis; bila layanan ini gagal, dosen masih dapat mengisi langsung di SIAKAD.

### Bukti prototipe

Prototipe Python + SQLite (folder prototype/) menguji logika inti dengan SIAKAD tiruan. Tujuh uji lulus. Ini bukti kebenaran logika, bukan bukti kinerja, keamanan jaringan, atau perilaku PWA.

**Tabel 5.3 Hasil uji prototipe**

| **Uji** | **Yang diperiksa**                           | **Hasil** | **Terkait**  |
|---------|----------------------------------------------|-----------|--------------|
| 1       | 100 kali kirim ulang menghasilkan satu sesi  | Lulus     | QA-03, BR-03 |
| 2       | Versi usang ditolak 409                      | Lulus     | BR-04        |
| 3       | Dosen lain ditolak 403 tanpa data tersimpan  | Lulus     | QA-05        |
| 4       | SIAKAD mati: data tertahan lalu terkirim     | Lulus     | CRN-02       |
| 5       | Event ganda dan terbalik tidak merusak rekap | Lulus     | QA-04        |
| 6       | Rekonsiliasi memulihkan event hilang         | Lulus     | ADR-002      |
| 7       | 3 hadir dari 4 pertemuan = 75%               | Lulus     | AS-04        |

**Tabel 5.4 Rencana verifikasi**

| **QA** | **Rencana uji**                                                        | **Status**               |
|--------|------------------------------------------------------------------------|--------------------------|
| QA-01  | Load test 1.000 pengguna virtual, 200 permintaan/detik, 10 menit.      | Belum diuji              |
| QA-02  | Uji tugas pada minimal 5 mahasiswa baru; hitung klik dan keberhasilan. | Belum diuji              |
| QA-03  | Putuskan jaringan di perangkat nyata, simpan, tutup/buka aplikasi.     | Sebagian (logika server) |
| QA-04  | Ukur selisih waktu konfirmasi SIAKAD sampai tampil.                    | Belum diuji              |
| QA-05  | Uji negatif akses antar-mahasiswa dan antar-kelas melalui API.         | Sebagian (logika server) |
| QA-06  | Tambah format CSV; ukur jam kerja dan berkas yang berubah.             | Belum diuji              |

## 5.2 Architecture Decision Records

**Tabel 5.5 Ringkasan ADR (lengkap pada folder [adr](adr/README.md))**

| **ADR** | **Keputusan**                                              | **Alternatif ditolak**       | **Konsekuensi**                                    |
|---------|------------------------------------------------------------|------------------------------|----------------------------------------------------|
| ADR-001 | Layanan rekap terpisah dengan read model                   | Query langsung SIAKAD        | Cepat; eventual consistency.                       |
| ADR-002 | Sinkron berbasis event + rekonsiliasi harian               | Batch ETL saja               | Segar; perlu broker dan deduplikasi.               |
| ADR-003 | Microservices berbutir kasar (3 layanan)                   | Monolith; 5 layanan          | Skala terpisah; operasi lebih rumit dari monolith. |
| ADR-004 | Offline queue, idempotensi, versi; SIAKAD system of record | Online saja; last-write-wins | Data aman; konflik perlu ditinjau.                 |

## 5.3 Matriks pelacakan driver

**Tabel 5.6 Keterlacakan**

| **Driver**     | **Iterasi** | **Keputusan**     | **Gambar**    | **Evaluasi / status**            |
|----------------|-------------|-------------------|---------------|----------------------------------|
| UC-01, UC-02   | 2           | ADR-001           | 4.2, 4.4      | Walkthrough                      |
| UC-03          | 3           | ADR-004           | 4.5–4.7       | Prototipe sebagian               |
| UC-04          | 4           | Strategy          | 4.15          | Belum diuji                      |
| UC-05          | 3           | Pub-Sub           | 4.13          | Belum diuji                      |
| UC-06 / CON-01 | 1, 3        | ADR-003, Adapter  | 4.11, 4.14    | API belum diverifikasi           |
| UC-07 / CRN-03 | 2           | Penanda lengkap   | 4.3           | Walkthrough                      |
| QA-01          | 2           | ADR-001           | 4.4, 4.10     | Belum diuji beban                |
| QA-02          | 2           | Dasbor tunggal    | 4.2           | Belum diuji pengguna             |
| QA-03 / CRN-02 | 3           | ADR-004           | 4.5–4.7, 4.16 | Prototipe sebagian               |
| QA-04          | 3           | ADR-002           | 4.5, 4.13     | Prototipe sebagian               |
| QA-05 / CRN-01 | 4           | RBAC, audit       | 4.8           | Prototipe sebagian (akses dosen) |
| QA-06          | 4           | Strategy, Adapter | 4.12, 4.15    | Belum diuji                      |
| CON-02         | 1           | ADR-003           | 4.11          | Walkthrough                      |
| CON-03         | 4           | PWA               | 4.10          | Belum diuji                      |

---

[← Sebelumnya](BAB4-desain-diagram-views.md) | [Beranda](README.md) | [Berikutnya →](BAB6-penutup.md)
