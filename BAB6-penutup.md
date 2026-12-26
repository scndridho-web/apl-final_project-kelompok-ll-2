# BAB VI. PENUTUP

## 6.1 Kesimpulan

Empat iterasi ADD 3.0 menghasilkan rancangan tiga layanan (Presensi, Rekap, Notifikasi) dengan read model, cache, Publish-Subscribe, antrean lokal pada PWA, dan adapter ke SIAKAD. Rancangan menjawab fragmentasi rekap dengan dasbor tunggal dan menjaga presensi saat jaringan putus. Arah utama UTS dipertahankan; pembagian layanan disederhanakan agar realistis bagi tim kecil.

Tujuan desain tercapai pada tingkat rancangan. Target kualitas belum terbukti: QA-01 dan QA-04 berstatus sebagian, dan hanya logika inti yang diuji dengan prototipe.

## 6.2 Risiko tersisa dan rekomendasi

- Konfirmasi API SIAKAD bersama BTIK (AS-01); tanpa itu jalur tulis dan target 1 menit harus dirancang ulang.

- Lengkapi bukti wawancara (tanggal, instrumen, responden dosen) dan konfirmasi ambang kehadiran.

- Lakukan load test, uji offline pada perangkat nyata, uji akses negatif, dan uji kemudahan pakai.

- Dorong kebijakan pengisian presensi tepat waktu; arsitektur hanya dapat menandai data yang kosong.

---

[← Sebelumnya](BAB5-evaluasi-adr-pelacakan.md) | [Beranda](README.md) | [Berikutnya →](daftar-pustaka.md)
