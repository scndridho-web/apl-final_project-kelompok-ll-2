# ADR-002: Sinkronisasi berbasis event dengan rekonsiliasi harian

**Status:** Accepted pada UTS 2026; dipertahankan

**Konteks:** Rekap harus segar dalam 1 menit tanpa kehilangan perubahan (QA-04).

**Alternatif:** (A) batch ETL berkala; (B) event dengan outbox dan rekonsiliasi.

**Keputusan:** B. Input langsung di SIAKAD dibaca oleh pemantau tiap 30 detik.

**Rasional:** Jeda pendek; rekonsiliasi mengoreksi selisih.

**Konsekuensi:** Perlu broker, deduplikasi, dan dukungan API SIAKAD.

**Rujukan:** Iterasi 3; Gambar 4.13.

---

[Daftar ADR](README.md) | [Beranda](../README.md)
