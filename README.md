# AI Agent Skills: Otomasi Tugas Repetitif Magang

Repositori ini berisi 5 **AI Agent Skills** berbasis standar terbuka (`SKILL.md`) untuk mengotomatisasi pekerjaan operasional dan administratif berulang pada 5 instansi/perusahaan tempat magang.

## Daftar Studi Kasus, Ritme Kerja & AI Agent Skills

| No | Studi Kasus Magang | Nama Skill | Ritme / Alur Kerja Otomasi |
| :--- | :--- | :--- | :--- |
| **1** | Customer Service Telekomunikasi (Telkomsel) | `telco-cs-troubleshooter` | Identifikasi keluhan jaringan/kuota -> Diagnosa langkah mandiri -> Eskalasi tiket gangguan teknis. |
| **2** | Pengawasan Konten Digital (Kominfo) | `kominfo-hoax-moderator` | Klasifikasi aduan konten negatif/hoaks -> Verifikasi indikator pelanggaran -> Draf rekomendasi tindak lanjut. |
| **3** | Kurator & Layanan Pengunjung Museum | `museum-curator-guide` | Katalogisasi deskripsi artefak sejarah -> Penyusunan narasi pemandu tur -> Penjadwalan kunjungan rombongan. |
| **4** | Admin Operasional & Gudang Logistik | `logistik-resi-tracker` | Rekapitulasi status pengiriman/resi -> Deteksi keterlambatan transit -> Draf notifikasi komplain ke kurir/pelanggan. |
| **5** | Administrasi Akademik Kampus / Sekolah | `kampus-akademik-admin` | Verifikasi syarat pengajuan surat aktif/cuti kuliah -> Rekap jadwal ujian -> Pembuatan draf surat keterangan. |

## Cara Penggunaan
1. Salin folder `skills/` ke dalam direktori proyek AI Agent yang mendukung format `SKILL.md` (seperti OpenCode, Claude Code, Cursor, atau GitHub Copilot).
2. Panggil *skill* yang diinginkan menggunakan perintah `/nama-skill` atau sebutkan di dalam *prompt* sesuai studi kasus yang ditangani.
