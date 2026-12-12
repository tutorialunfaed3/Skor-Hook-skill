---
name: skor-hook
description: Nilai kekuatan hook (kalimat/visual pembuka 3 detik) sebuah video dengan skor 0-100 per kriteria, lalu beri versi perbaikan. Dipakai saat pengguna meminta hook dinilai, dibandingkan, atau diperbaiki sebelum posting.
---

# Skor Hook

Hook menentukan penonton bertahan atau geser. Skill ini menilai hook secara terstruktur, bukan sekadar perasaan.

## Kriteria penilaian (masing-masing 0-20, total 100)

1. **Kejutan** — ada hal tak terduga/mustahil di detik pertama?
2. **Kejelasan** — penonton langsung paham ini tentang apa dalam 2 detik?
3. **Celah penasaran** — ada pertanyaan yang hanya terjawab bila menonton sampai akhir?
4. **Angka/spesifik** — ada angka besar, perbandingan, atau detail konkret?
5. **Teks layar** — 5-6 kata besar, terbaca sekilas, tidak mengulang caption?

## Alur kerja agen

1. Terima hook dari pengguna (teks, naskah, atau video — tonton frame awalnya bila video).
2. Beri skor per kriteria + total, dengan alasan satu kalimat tiap kriteria.
3. Tulis 3 versi perbaikan: mengejutkan, pertanyaan, angka besar — masing-masing dengan teks layarnya.
4. Rekomendasikan satu versi terbaik dan alasannya. Skor di bawah 60 = jangan posting dulu.


## Kredit
skill github by: abdmurad
