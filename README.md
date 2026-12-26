# Layanan Rekap Kehadiran Smart Campus UMI

<p align="center"><img src="images/logo-umi.png" alt="logo-umi" width="163"></p>

**Final Project: Deskripsi Arsitektur Perangkat Lunak dengan Attribute-Driven Design (ADD) 3.0**

Layanan ini mencatat, memvalidasi, dan menyajikan rekap kehadiran perkuliahan bagi mahasiswa dan dosen. Masalah utama yang dijawab: informasi rekap kehadiran terfragmentasi dan lambat tersinkron.

> Status: rancangan arsitektur. Angka target adalah target rancangan, bukan hasil pengukuran sistem.

## Ringkasan rancangan

- Tiga layanan: Presensi, Rekap, dan Notifikasi
- Read model (CQRS) dengan Cache-Aside untuk dasbor rekap
- Publish-Subscribe, outbox, dan rekonsiliasi harian
- Antrean lokal pada PWA untuk presensi saat jaringan putus
- Adapter ke SIAKAD, yang tetap menjadi system of record

<p align="center"><img src="images/gambar-4-01-konteks.png" alt="gambar-4-01-konteks" width="478"></p>

*Gambar 4.1 Diagram konteks. Panah menunjukkan arah permintaan atau aliran informasi utama (CON-01).*

## Daftar isi

| Dokumen | Isi |
|---|---|
| [BAB I. Pendahuluan](BAB1-pendahuluan.md) | Latar belakang, tujuan, ruang lingkup, stakeholder, asumsi |
| [BAB II. Driver Arsitektur](BAB2-driver-arsitektur.md) | Use case, skenario atribut kualitas, utility tree, kendala |
| [BAB III. Iterasi ADD 3.0](BAB3-iterasi-add.md) | Empat iterasi desain |
| [BAB IV. Desain, Diagram, dan Views](BAB4-desain-diagram-views.md) | View 4+1, diagram UML, pola, cloud |
| [BAB V. Evaluasi, ADR, dan Pelacakan](BAB5-evaluasi-adr-pelacakan.md) | ATAM, uji prototipe, matriks pelacakan |
| [BAB VI. Penutup](BAB6-penutup.md) | Kesimpulan, risiko, rekomendasi |
| [Daftar Pustaka](daftar-pustaka.md) | Referensi IEEE |
| [Architecture Decision Records](adr/README.md) | ADR-001 sampai ADR-004 |
| [Bukti Studi Kasus](lampiran-bukti-studi-kasus.md) | Data yang masih diperlukan |
| [Pembagian Tugas](pembagian-tugas.md) | PIC dan status pekerjaan |

## Tim: Kelompok 02, Kelas C3

| **No.** | **Nama lengkap**              | **Stambuk / NIM** |
|---------|-------------------------------|-------------------|
| 1       | Muh. Ridho Awal Putra         | 13020240003       |
| 2       | Muh Iswan                     | 130202040013      |
| 3       | Nendra Rizkullah Izzatul Ibad | 130320240036      |

Dosen pengampu: Mardiyyah Hasnawi, S.Kom., M.T., MTA

Program Studi Teknik Informatika, Fakultas Ilmu Komputer, Universitas Muslim Indonesia, Makassar, 2026
