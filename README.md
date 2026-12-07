# Sistem Otomasi Administrasi Magang Berbasis AI Agent Skills

Repositori ini memuat 5 rancangan **AI Agent Skills** (`SKILL.md`) yang disusun untuk menangani aktivitas operasional berulang (repetitif) pada 5 instansi/perusahaan studi kasus magang.

## Pemetaan Studi Kasus, Ritme Kerja & Skill

| No | Lokasi Studi Kasus Magang | Nama Skill | Ritme Eksekusi Agent (Input -> Proses -> Output) |
| :--- | :--- | :--- | :--- |
| **1** | Administrasi Perkantoran (Dinas Pemda) | `pemda-tata-naskah` | Input dokumen/instruksi -> Klasifikasi jenis naskah & kode -> Draf surat dinas / lembar kendali. |
| **2** | Klinik Dokter (Registrasi & Anamnesa) | `klinik-intake-pasien` | Input keluhan & data pasien -> Skrining gejala darurat -> Catatan anamnesa terstruktur dokter. |
| **3** | Digital Marketing Agency | `agency-campaign-ops` | Input brief produk / data iklan -> Penyusunan kalender konten atau evaluasi ROI -> Laporan klien. |
| **4** | Perusahaan Sawit (Bagian HRD) | `sawit-sdm-operasional` | Input CV pelamar / data masa kerja -> Evaluasi kelayakan site & K3 -> Rekap rekomendasi HR. |
| **5** | Bank (Bagian Kredit) | `bank-verifikasi-kredit` | Input berkas & penghasilan nasabah -> Audit syarat & hitung rasio cicilan -> Ringkasan 5C. |

## Panduan Aktivasi
1. Unduh repositori ini dan tempatkan folder `skills/` ke dalam direktori kerja AI Agent (OpenCode, Cursor, Claude Code, atau GitHub Copilot).
2. Panggil skill yang diperlukan sesuai studi kasus melalui perintah `/nama-skill` diikuti data kasus yang ingin diproses.
