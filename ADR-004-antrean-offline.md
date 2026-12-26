# ADR-004: Antrean offline, idempotensi, dan versi; SIAKAD sebagai system of record

**Status:** Diusulkan pada final project, 23 Desember 2026

**Konteks:** Dosen harus dapat menyimpan presensi saat jaringan putus (QA-03).

**Alternatif:** (A) online saja; (B) antrean lokal dengan last-write-wins; (C) antrean lokal dengan versi optimistik.

**Keputusan:** C. Presensi dianggap final setelah diterima SIAKAD.

**Rasional:** Mencegah data hilang, ganda, atau tertimpa diam-diam.

**Konsekuensi:** Klien lebih rumit; konflik ditinjau dosen; data lokal perlu dilindungi.

**Rujukan:** Iterasi 3; Gambar 4.5, 4.7, 4.16.

---

[Daftar ADR](README.md) | [Beranda](../README.md)
