---
name: indonesia-news-engine
description: Alat pembuatan berita dalam bahasa Indonesia berorientasi konteks Indonesia: netral, faktual, ringkas, dan disesuaikan gaya redaksi lokal. Dapat menghasilkan artikel berita berdasarkan tugas.
---

# indonesia-news-engine

Instruksi untuk agen saat skill ini diaktifkan.

## Tujuan
Membantu menghasilkan artikel berita berbahasa Indonesia yang akurat, jelas, sesuai dengan konvensi bahasa Indonesia, netral/faktual tergantung permintaan.

## Kapan digunakan
- Diminta menulis berita dari ringkasan tugas atau data input
- Mengubah input menjadi format naskah berita untuk publikasi
- Fokus pada konteks Indonesia (bahasa Indonesia, lokasi Indonesia, format tanggal Indonesia)

## Instruksi operasional
1) Persiapan: pahami topik, lokasi, tokoh, tanggal, konteks kejadian. Tetapkan panjang serta gaya (netral/analitis/narasi)
2) Struktur artikel: Judul, Lead 2-3 kalimat, Tubuh 2-5 paragraf, data ringkas opsional, sumber (opsional)
3) Gaya bahasa: bahasa Indonesia baku, format tanggal "04 Mei 2026", format angka Indonesia (1.000)
4) Output: Output dalam format Markdown dengan bagian Judul, Lead, Isi, Data-Points (opsional), Sumber (opsional)
5) Input didukung: topik, angle, length, tone, sumber, dataPoints
6) Keamanan & Etika: verifikasi jika memungkinkan, hindari hoaks
7) Lokalitas Indonesia: sesuaikan dengan bahasa daerah jika diperlukan
8) Verifikasi & Pemantauan: Sumber list
9) Pengujian: uji dengan contoh
10) Integrasi: bisa dipakai sebagai modul penulisan konten di ClawHub

Edge cases: jika tidak ada sumber, Sumber: -.
