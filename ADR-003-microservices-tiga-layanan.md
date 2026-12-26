# ADR-003: Microservices berbutir kasar: Presensi, Rekap, Notifikasi

**Status:** Diusulkan pada final project, 23 Desember 2026

**Konteks:** UTS memilih microservices dengan lima layanan, sedangkan tim hanya tiga orang (CON-02).

**Alternatif:** (A) modular monolith; (B) lima layanan seperti sketsa UTS; (C) tiga layanan.

**Keputusan:** C. Data mahasiswa dan mata kuliah menjadi data referensi di Rekap Service.

**Rasional:** Memisahkan jalur baca, tulis, dan notifikasi tanpa panggilan berantai.

**Konsekuensi:** Operasi lebih rumit daripada monolith; data referensi disalin dan harus disegarkan.

**Rujukan:** Iterasi 1; Gambar 4.11.

---

[Daftar ADR](README.md) | [Beranda](../README.md)
