# ADR-001: Layanan Rekap Kehadiran terpisah dengan read model

**Status:** Accepted pada UTS 2026; dipertahankan

**Konteks:** Rekap terpusat dibutuhkan tanpa membebani basis data transaksional SIAKAD (QA-01, CON-01).

**Alternatif:** (A) modul rekap di dalam SIAKAD dengan query langsung; (B) layanan terpisah dengan read model dan cache.

**Keputusan:** B.

**Rasional:** Baca cepat dan tetap tersedia saat SIAKAD lambat.

**Konsekuensi:** Eventual consistency dan komponen tambahan.

**Rujukan:** Iterasi 2; Gambar 4.4.

---

[Daftar ADR](README.md) | [Beranda](../README.md)
