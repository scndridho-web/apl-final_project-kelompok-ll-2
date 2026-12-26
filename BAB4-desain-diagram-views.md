# BAB IV. DESAIN, DIAGRAM, DAN VIEWS

## 4.1 Ikhtisar struktur dan views

**Tabel 4.1 Pemetaan 4+1 \[7\], notasi UML 2.5.1 \[8\]**

| **View (4+1)** | **Fokus**                          | **Gambar** |
|----------------|------------------------------------|------------|
| Logical        | Model domain                       | 4.3        |
| Development    | Komponen dan paket (view modul)    | 4.8, 4.9   |
| Process        | Interaksi, alur, status (view C&C) | 4.4–4.7    |
| Physical       | Node dan artefak (view alokasi)    | 4.10       |
| +1 Scenario    | Use case penghubung                | 4.1, 4.2   |

<p align="center"><img src="images/gambar-4-01-konteks.png" alt="gambar-4-01-konteks" width="478"></p>

*Gambar 4.1 Diagram konteks. Panah menunjukkan arah permintaan atau aliran informasi utama (CON-01).*

Diagram konteks memperluas versi UTS: SIAKAD, penyedia identitas, dan kanal notifikasi berada di luar batas sistem. Prodi/BTIK dan Administrasi Akademik ditampilkan sebagai aktor.

### +1 Scenario view

<p align="center"><img src="images/gambar-4-02-use-case.png" alt="gambar-4-02-use-case" width="414"></p>

*Gambar 4.2 Use case diagram (UC-01 sampai UC-07).*

**Tabel 4.2 Skenario penghubung**

| **Skenario**         | **Jejak antar-view**                                                                                               |
|----------------------|--------------------------------------------------------------------------------------------------------------------|
| UC-01 lihat rekap    | RekapMatkul (logical) → Rekap Service (development) → Gambar 4.4 (process) → kontainer rekap dan Redis (physical). |
| UC-03 catat presensi | PresensiSesi → Presensi Service → Gambar 4.5–4.7 → perangkat, kontainer presensi, SIAKAD.                          |

### Logical view

<p align="center"><img src="images/gambar-4-03-class-domain.png" alt="gambar-4-03-class-domain" width="605"></p>

*Gambar 4.3 Class diagram domain (UC-01, UC-03, QA-03).*

PresensiSesi memuat entri satu pertemuan (komposisi). Atribut versi mendeteksi konflik dan idempotencyKey mencegah data ganda. RekapMatkul adalah read model turunan yang dapat dibangun ulang dari data SIAKAD.

### Process view

<p align="center"><img src="images/gambar-4-04-sequence-lihat-rekap.png" alt="gambar-4-04-sequence-lihat-rekap" width="574"></p>

*Gambar 4.4 Sequence: lihat rekap dengan Cache-Aside (UC-01, QA-01).*

Prasyarat: token sah dan nim pada token sama dengan data yang diminta. Kegagalan cache dialihkan ke read model; kegagalan read model menghasilkan 503. Rekap Service tidak memanggil SIAKAD pada jalur ini.

<p align="center"><img src="images/gambar-4-05-sequence-sinkron-presensi.png" alt="gambar-4-05-sequence-sinkron-presensi" width="615"></p>

*Gambar 4.5 Sequence: catat dan sinkron presensi (UC-03, QA-03, QA-04).*

Status 202 berarti diterima server, belum tentu tersimpan di SIAKAD. Aplikasi hanya menghapus salinan lokal setelah TERKONFIRMASI. Loop kirim memakai jeda bertahap.

<p align="center"><img src="images/gambar-4-06-activity.png" alt="gambar-4-06-activity" width="570"></p>

*Gambar 4.6 Activity diagram pencatatan presensi dengan swimlane.*

<p align="center"><img src="images/gambar-4-07-state-machine.png" alt="gambar-4-07-state-machine" width="454"></p>

*Gambar 4.7 State machine satu objek PresensiSesi.*

State konsisten dengan enumerasi StatusSinkron pada Gambar 4.3. DITOLAK adalah status akhir; KONFLIK menunggu keputusan dosen.

### Development view

<p align="center"><img src="images/gambar-4-08-component.png" alt="gambar-4-08-component" width="626"></p>

*Gambar 4.8 Component diagram dengan antarmuka IPresensi, IRekap, dan ISiakad.*

<p align="center"><img src="images/gambar-4-09-package.png" alt="gambar-4-09-package" width="643"></p>

*Gambar 4.9 Package diagram. Seluruh paket hanya berbagi kontrak event dan DTO.*

### Physical view

<p align="center"><img src="images/gambar-4-10-deployment.png" alt="gambar-4-10-deployment" width="643"></p>

*Gambar 4.10 Deployment diagram (QA-01, QA-03, CON-03).*

### Blueprint arsitektur

<p align="center"><img src="images/gambar-4-11-blueprint.png" alt="gambar-4-11-blueprint" width="431"></p>

*Gambar 4.11 Blueprint. Legenda: biru = akses; hijau = layanan; kuning = data dan pesan; merah = integrasi/eksternal; panah = pemanggilan atau aliran data.*

## 4.2 Gaya arsitektur, pola arsitektur, dan pola desain

**Tabel 4.3 Gaya, pola, dan taktik**

| **Tingkat**     | **Pilihan**                                                    | **Driver**    | **Trade-off dan konsekuensi**                                    |
|-----------------|----------------------------------------------------------------|---------------|------------------------------------------------------------------|
| Gaya            | Terdistribusi: microservices berbutir kasar, berlapis di dalam | CON-02, QA-06 | Skala dan isolasi; ada latensi jaringan dan beban operasi \[9\]. |
| Pola arsitektur | CQRS read model + Cache-Aside                                  | QA-01         | Baca cepat; data dapat tertinggal.                               |
| Pola arsitektur | Publish-Subscribe (P-02 UTS)                                   | QA-04, UC-05  | Loose coupling; urutan dan duplikasi harus ditangani.            |
| Taktik          | Offline-first, idempotensi, retry, outbox                      | QA-03         | Tahan gangguan; klien lebih rumit.                               |

<p align="center"><img src="images/gambar-4-12-gaya-arsitektur.png" alt="gambar-4-12-gaya-arsitektur" width="595"></p>

*Gambar 4.12 Gaya microservices dengan lapisan; arah dependensi menuju domain (QA-06).*

<p align="center"><img src="images/gambar-4-13-publish-subscribe.png" alt="gambar-4-13-publish-subscribe" width="643"></p>

*Gambar 4.13 Pola Publish-Subscribe (QA-04, UC-05).*

Pengiriman bersifat at-least-once, sehingga setiap subscriber menyimpan penanda pemrosesan atau memakai upsert berversi.

### Pola desain 1: Adapter

<p align="center"><img src="images/gambar-4-14-adapter.png" alt="gambar-4-14-adapter" width="302"></p>

*Gambar 4.14 Adapter melindungi domain dari bentuk API SIAKAD (CON-01).*

Perubahan API SIAKAD cukup ditangani di SiakadAdapter; pemetaan data tetap harus dirawat.

### Pola desain 2: Strategy

<p align="center"><img src="images/gambar-4-15-strategy.png" alt="gambar-4-15-strategy" width="182"></p>

*Gambar 4.15 Strategy memisahkan format laporan (UC-04, QA-06).*

Format baru ditambahkan sebagai implementasi PembuatLaporan tanpa mengubah EksporService.

### Pola desain 3: Command

<p align="center"><img src="images/gambar-4-16-command.png" alt="gambar-4-16-command" width="340"></p>

*Gambar 4.16 Command membungkus pengiriman presensi agar dapat diantre dan diulang (QA-03).*

Perintah disimpan beserta kunci idempotensi. SyncEngine dapat mengulang perintah yang sama tanpa membuat data ganda.

## 4.3 Komponen, antarmuka, dan cloud

**Tabel 4.4 Antarmuka dan alokasi**

| **Komponen**       | **Antarmuka disediakan**    | **Antarmuka dibutuhkan**  | **Node**          |
|--------------------|-----------------------------|---------------------------|-------------------|
| PWA                | UI dasbor dan presensi      | IPresensi, IRekap, OIDC   | Perangkat         |
| API Gateway        | HTTPS publik                | IPresensi, IRekap, JWKS   | Load balancer     |
| Presensi Service   | IPresensi                   | ISiakad, DB, broker       | Kontainer ×2      |
| SiakadAdapter      | ISiakad                     | API SIAKAD                | Di dalam presensi |
| Rekap Service      | IRekap                      | Read model, Redis, broker | Kontainer ×2      |
| Notifikasi Service | Subscriber kehadiran.rendah | Broker, kanal notifikasi  | Kontainer ×1      |

**Tabel 4.5 Pemetaan cloud**

| **Aspek**       | **Usulan**                                                                                                                   |
|-----------------|------------------------------------------------------------------------------------------------------------------------------|
| Model layanan   | PaaS: kontainer, PostgreSQL, Redis, dan broker terkelola. SIAKAD dan identitas tetap milik kampus.                           |
| Model penerapan | Hybrid: public cloud (region Indonesia bila tersedia) terhubung ke kampus lewat VPN.                                         |
| Kualitas        | Replika stateless dan DB HA mengurangi titik gagal; Redis menurunkan beban baca.                                             |
| Biaya           | Komponen biaya: 5 kontainer, DB standby, Redis, broker, VPN, log. Nilai rupiah belum dihitung karena penyedia belum dipilih. |
| Keamanan        | TLS, rahasia di secret manager, hak minimum, data lokal minimum dan dihapus setelah konfirmasi.                              |
| Operasi         | Health check, rolling update, backup dan uji pemulihan; pantau p95, error, umur antrean, jeda event.                         |

---

[← Sebelumnya](BAB3-iterasi-add.md) | [Beranda](README.md) | [Berikutnya →](BAB5-evaluasi-adr-pelacakan.md)
