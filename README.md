# RutinBot AI (MVP v2) — Pembantu Rutin Harian & Sensori Autisme

**Kumpulan:** Kumpulan Tekno  
**Trek:** Rutin Harian dan Sensori (Kumpulan A: Autisme)  
**Slogan:** *Rutin Teratur, Hidup Lebih Tenang*

## 1. Pengenalan Projek
**RutinBot AI** ialah prototaip pembantu digital Bahasa Melayu yang direka untuk membantu ibu bapa, penjaga separa masa, dan guru Pendidikan Khas (PPKI) di Malaysia mengurus rutin harian serta cabaran sensori kanak-kanak autisme.

## 2. Masalah yang Diselesaikan
Berdasarkan temu bual penemuan pelanggan (Minggu 2) dan pengujian MVP v1 (Minggu 7):
- Perubahan rutin harian secara mendadak mencetuskan keresahan dan gangguan emosi (*tantrum/meltdown*).
- Kepekaan sensori terhadap bunyi bising, cahaya terang, sentuhan, dan persekitaran sesak mengganggu aktiviti harian.
- Penyediaan jadual visual secara manual memakan masa dan tenaga ibu bapa serta guru PPKI.

## 3. Pengguna Sasaran
- **Pengguna Utama:** Ibu bapa kanak-kanak autisme, penjaga/ahli keluarga, dan guru Pendidikan Khas (PPKI).
- **Penerima Manfaat:** Kanak-kanak/murid autisme yang memerlukan jadual visual berstruktur dan amaran awal sebelum peralihan aktiviti.

## 4. Ciri Utama dalam MVP v2
Penambahbaikan daripada MVP v1 berdasarkan maklum balas ujian Minggu 7:
- **Antara Muka Lebih Besar & Mesra Telefon:** Saiz bekas dinaikkan (520px → 780px), saiz fon 17px, ikon kad visual 58px, serta penambahbaikan kebolehcapaian (`focus-visible`, `prefers-reduced-motion`, ruang selamat skrin).
- **Pemperibadian Ringkas:** Bar maklumat atas memaparkan nama panggilan anak (boleh diubah) dan tarikh hari ini dalam Bahasa Melayu.
- **Jadual Visual Interaktif + Waktu Solat:** Pilihan butang pantas bagi *Hari Persekolahan*, *Cuti/Hujung Minggu*, dan *Di Rumah*, lengkap dengan opsyen togol waktu solat (Zohor & Maghrib), nombor langkah (`Langkah X/Y`), ayat peralihan, dan bar kemajuan.
- **Topik Konteks Malaysia:** Merangkumi pengurusan sensori (bunyi mengikut lokasi rumah/sekolah/tempat awam, cahaya, sentuhan), emosi, tidur, makanan, kenduri/Hari Raya (kompang, karaoke, mercun), latihan tandas, masa gajet, serta panduan guru PPKI/RPI.
- **Keselamatan & Ketelusan AI:** Pengesanan kata kunci kecemasan (amaran merah dengan 999/112, Talian Kasih 15999, Befrienders), had etika tidak mendiagnosis/memberi nasihat ubat (rujuk Klinik Kesihatan, pediatrik, Kad OKU JKM, NASOM), dan tetingkap **Peraturan AI (`ℹ️`)**.
- **Log Maklum Balas Ujian:** Butang `👍 Membantu` / `👎 Kurang jelas` pada setiap jawapan dengan log yang disimpan dalam pelayar dan boleh disalin.

## 5. Seni Bina Semasa & Hala Tuju AI (RAG + Tool Use)
- **Status Semasa (MVP v2):** Berjalan secara *client-side* menggunakan simulasi berasaskan peraturan (HTML/CSS/JavaScript) dengan `SYSTEM_PROMPT` lengkap yang sedia disambungkan kepada model AI generatif.
- **Rancangan Integrasi RAG (Minggu 8):** Merujuk 3 sumber sahih tempatan — *Clinical Practice Guidelines (CPG): Management of Autism Spectrum Disorder in Children and Adolescents* (KKM), *Garis Panduan Pengurusan Tingkah Laku dan Sensori MBPK* (KPM), dan *Modul Sokongan Awal & Intervensi Kanak-Kanak Autisme* (PERMATA Kurnia / NASOM).
- **Rancangan Ejen AI (Minggu 9):** Integrasi *Calendar / Reminder Tool* bagi menetapkan peringatan peralihan aktiviti secara automatik (10–15 minit sebelum aktiviti bertukar) selepas pengesahan pengguna.

## 6. Cara Menggunakan Prototaip
1. Buka pautan GitHub Pages (atau buka fail `index.html` terus dalam pelayar web telefon/komputer).
2. Tekan **✏️ Ubah nama** untuk memasukkan nama panggilan anak/murid.
3. Pilih butang topik pantas (contoh: **📅 Jadual Harian**, **🔊 Sensori**, **🎉 Kenduri / Raya**) atau taip situasi dalam kotak mesej.
4. Tekan ikon **ℹ️** di penjuru atas kanan untuk melihat **Peraturan AI** dan menyalin log maklum balas ujian.

## 7. Struktur Repositori
- `index.html` — Kod sumber penuh aplikasi web RutinBot AI MVP v2.
- `SYSTEM_PROMPT.md` — Prompt sistem, peraturan gaya, konteks Malaysia, dan had keselamatan AI.
- `README.md` — Dokumentasi projek dan panduan penggunaan.
- `docs/` — Dokumentasi perbandingan MVP v1 vs v2 serta laporan log ujian pengguna.
