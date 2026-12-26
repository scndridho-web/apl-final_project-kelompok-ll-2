# BAB I. PENDAHULUAN

## 1.1 Latar belakang dan masalah utama

Layanan Rekap Kehadiran Smart Campus UMI mencatat, memvalidasi, dan menyajikan rekap kehadiran perkuliahan bagi mahasiswa dan dosen. Dokumen ini melanjutkan laporan UTS Kelompok 02 dan merancang arsitekturnya dengan ADD 3.0 \[1\].

Masalah utama: informasi rekap kehadiran terfragmentasi dan lambat tersinkron. Mahasiswa harus membuka rekap per mata kuliah satu per satu, dan sebagian status presensi belum lengkap karena belum atau terlambat diinput ke SIAKAD/Kalam UMI. Dampaknya, mahasiswa sulit memantau persentase kehadirannya dan dosen sulit memperoleh rekap yang utuh.

**Tabel 1.1 Bukti wawancara**

| **Responden** | **Peran**         | **Temuan (diringkas dari UTS)**                                                                                                           |
|---------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| R1            | Tidak dicantumkan | Gangguan jaringan/sistem menghambat pengisian; dibutuhkan rekap otomatis, pencarian/filter, notifikasi kehadiran rendah, unduh PDF/Excel. |
| R2, R5        | Mahasiswa         | Pengecekan lama karena dibuka per mata kuliah; belum ada ringkasan hadir, izin, sakit, alpa dalam satu dasbor.                            |
| R3            | Mahasiswa         | Dasbor terlalu rumit; sering ada mata kuliah tanpa data kehadiran.                                                                        |
| R4            | Mahasiswa         | Tidak semua dosen mengabsen langsung di SIAKAD; perlu pencarian dan tampilan rekap yang lebih baik.                                       |

Sumber: wawancara yang dilaporkan pada UTS Kelompok 02 (2026). Tanggal, durasi, dan instrumen wawancara tidak tercatat pada UTS. Temuan ini bersifat kualitatif dari lima responden dan tidak mewakili seluruh populasi kampus. Semua angka target pada dokumen ini adalah target rancangan, bukan hasil pengukuran sistem.

## 1.2 Tujuan desain dan jenis proyek

**Tabel 1.2 Tujuan desain**

| **Butir**         | **Isi**                                                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Tujuan            | Menyediakan dasar implementasi rekap terpusat yang cepat, mudah dipakai, tahan gangguan jaringan, dan tidak membebani basis data SIAKAD. |
| Jenis proyek      | Brownfield: layanan baru yang terintegrasi dengan SIAKAD UMI yang sudah ada.                                                             |
| Alasan            | Data master dan presensi resmi sudah dikelola SIAKAD, sehingga layanan baru melengkapi, bukan menggantikan.                              |
| Kedalaman         | Sampai layanan, komponen, antarmuka, kelas inti, proses runtime, dan deployment.                                                         |
| Kriteria berhasil | QA-01 sampai QA-06 (subbab 2.2) lulus uji dan setiap driver prioritas tinggi terlacak ke keputusan.                                      |

## 1.3 Ruang lingkup dan stakeholder

Termasuk: dasbor rekap terpusat, pencarian dan filter, pencatatan presensi oleh dosen (online/offline), sinkronisasi dengan SIAKAD, unduh laporan PDF/Excel, peringatan kehadiran rendah, dan pemantauan kepatuhan pengisian.

Tidak termasuk: pengisian KRS, penilaian, pembayaran, perubahan data master, perangkat biometrik atau QR, dan integrasi Kalam di luar data yang tersedia melalui SIAKAD.

**Tabel 1.3 Stakeholder (P = power, I = interest; T = tinggi, R = rendah)**

| **Stakeholder**       | **Peran**                   | **P / I** | **Concern dan alasan penempatan**                                        |
|-----------------------|-----------------------------|-----------|--------------------------------------------------------------------------|
| Mahasiswa             | Memantau rekap              | R / T     | Cepat, ringkas, lengkap. Terdampak langsung, tidak menentukan kebijakan. |
| Dosen                 | Mengisi dan mengunduh rekap | T / T     | Data aman saat jaringan buruk. Menentukan kelengkapan data.              |
| Prodi / BTIK UMI      | Memantau kepatuhan, operasi | T / T     | Stabilitas, keamanan, biaya. Berwenang atas infrastruktur.               |
| Administrasi Akademik | Data master (KRS, jadwal)   | T / R     | Konsistensi data. Berwenang atas data, jarang memakai rekap.             |

Pemetaan power/interest merupakan penilaian tim dan belum dikonfirmasi kepada stakeholder.

## 1.4 Asumsi desain

**Tabel 1.4 Asumsi**

| **ID** | **Asumsi yang harus divalidasi**                                                                                                     |
|--------|--------------------------------------------------------------------------------------------------------------------------------------|
| AS-01  | SIAKAD menyediakan API (atau dapat dibuatkan oleh BTIK) untuk membaca data master, membaca perubahan presensi, dan menulis presensi. |
| AS-02  | Kampus memiliki penyedia identitas (SSO) yang dapat menerbitkan token berisi identitas dan peran.                                    |
| AS-03  | Batas peringatan kehadiran rendah 75% dan dapat dikonfigurasi.                                                                       |
| AS-04  | Persentase = jumlah HADIR / jumlah pertemuan yang tercatat. Izin dan sakit ditampilkan terpisah.                                     |
| AS-05  | Puncak 1.000 pengguna aktif menghasilkan sekitar 200 permintaan per detik (satu permintaan per 5 detik per pengguna).                |

---

[Beranda](README.md) | [Berikutnya →](BAB2-driver-arsitektur.md)
