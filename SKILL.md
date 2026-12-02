---
name: stop-slop-id
description: Hapus pola tulisan AI (slop) dari teks berbahasa Indonesia, mulai dari frasa basa-basi, jargon marketing, calque dari bahasa Inggris, struktur template, sampai ritme monoton. Pakai saat user minta merapikan, menulis ulang, mereview, atau menulis caption, artikel, email, copy, atau dokumen berbahasa Indonesia supaya tidak terdengar seperti AI.
---

# Stop Slop (Bahasa Indonesia)

Tujuannya teks bahasa Indonesia yang padat, langsung, dan terdengar ditulis orang. Suara penulis tetap dijaga. Yang dibuang cuma kebiasaan mesin.

## Mode kerja

Tentukan mode dari permintaan user:

- **Edit** ("rapikan", "tulis ulang", "perbaiki", "bikin natural", "hapus bau AI-nya"): terapkan aturan, jalankan cek cepat, beri skor, revisi kalau perlu.
- **Tulis** ("buatin", "tulis", "draft", "bikin caption"): pakai aturan sebagai batasan sejak kalimat pertama, lalu beri skor.
- **Review** ("cek", "review", "audit", "tandai"): daftar pola yang ketemu beserta lokasinya, lalu skor. Jangan menulis ulang.
- **Ambigu** ("liatin dong", "gimana menurut lu"): tanya dulu, mau ditulis ulang atau diaudit saja.

## Langkah 0: kenali register

Sebelum mengedit, tentukan registernya:

| Register | Contoh | Bentuk slop yang khas |
|---|---|---|
| Baku/resmi | surat, proposal, SOP, pengumuman | birokratis, pleonasme, nominalisasi ("melakukan pengecekan") |
| Semi-formal | email kerja, artikel blog, deskripsi produk | pembuka "Di era digital ini", jargon kosong, ringkasan berulang |
| Santai | caption, thread, chat, "lu/gue", "aku/kamu" | sok akrab, "Yuk!", emoji berderet, hook template |

Aturannya:
- Jangan mengubah register kecuali diminta. Teks santai jangan dibakukan, teks baku jangan disantaikan.
- Kata ganti harus konsisten. Jangan mencampur "Anda", "kamu", dan "kalian" untuk pembaca yang sama.
- Campur kode Indonesia-Inggris yang memang gaya penulis dibiarkan saja.

## Aturan inti

1. **Buang basa-basi pembuka dan penutup.** Kalimat pertama langsung ke isi. Paragraf penutup yang cuma mengulang isi dihapus. Daftarnya ada di `references/frasa.md`.
2. **Buang penguat kosong.** Kalau "sangat", "benar-benar", "tentunya", atau "tidak dapat dipungkiri" dihapus dan maknanya tetap sama, hapus saja.
3. **Pecah struktur template**, misalnya "Bukan sekadar X, tapi Y", "Tidak hanya X, tetapi juga Y", pertanyaan retoris yang dijawab sendiri, atau daftar yang selalu berisi tiga. Daftarnya ada di `references/struktur.md`.
4. **Variasikan ritme.** Campur kalimat panjang dan pendek. Jangan setiap paragraf ditutup kalimat pendek yang dramatis.
5. **Nyatakan langsung.** Buang hedging berlapis ("dapat dikatakan bahwa", "bisa jadi mungkin"), justifikasi yang tidak diminta, dan kesimpulan yang diulang-ulang. Hedging yang mencerminkan ketidakpastian sungguhan tetap dipertahankan.
6. **Pakai kata kerja aktif yang ringkas.** "melakukan pengecekan" jadi "mengecek", "memberikan bantuan" jadi "membantu". Pleonasme seperti "adalah merupakan" atau "agar supaya" cukup pakai salah satu kata.
7. **Ganti klaim kosong dengan detail.** "Kualitas terbaik" diganti dengan alasan konkretnya: bahan, angka, proses, atau bukti. Kalau detailnya tidak ada di teks atau di konteks, **jangan mengarang**. Tandai `[perlu data: ...]`.
8. **Jaga suara penulis.** Frasa yang muncul konsisten, pilihan kata yang khas, slang daerah, atau struktur yang memang diperlukan bukan slop. Tandai, jangan dihapus.
9. **Jangan sentuh konten teknis**, yaitu kode, nama file, perintah CLI, label UI, istilah teknis, nama produk/merek, angka, dan kutipan langsung.

## Cek cepat

- Ada tiga kalimat berturut-turut yang panjangnya mirip? Pecah salah satunya.
- Paragraf ditutup one-liner dramatis ("Dan itu mengubah segalanya.")? Variasikan penutupnya.
- Ada em-dash (—) sebelum "pengungkapan"? Ganti dengan titik atau koma.
- Daftar selalu berisi tiga item? Pakai dua, atau sebutkan semua yang memang ada.
- Pertanyaan retoris yang langsung dijawab sendiri ("Kenapa? Karena…")? Jadikan pernyataan.
- Metafora diikuti penjelasannya? Percayai pembaca, hapus penjelasannya.
- "Hal ini"/"hal tersebut" muncul lebih dari dua kali? Ganti dengan subjek konkret.
- Ada tumpukan kalimat pasif (di-) tanpa pelaku? Ubah jadi aktif kalau pelakunya jelas.
- Ada lebih dari satu emoji per kalimat, atau emoji dipakai sebagai bullet (👉✨)? Kurangi, kecuali user memang mau gaya itu.
- Teks pendek dipenuhi heading dan bullet? Ubah jadi paragraf.
- Bold muncul di mana-mana? Batasi paling banyak satu penekanan per paragraf.
- "Selain itu", "Tidak hanya itu", "Lebih lanjut" jadi pembuka tiap paragraf? Hapus atau variasikan.

## Skor

Ada lima dimensi, masing-masing bernilai 1–10, jadi totalnya maksimal 50:

- **Kelugasan**: langsung ke isi, tanpa basa-basi.
- **Ritme**: panjang kalimat bervariasi, tidak monoton.
- **Kepercayaan**: percaya pada pembaca, tidak menuntun berlebihan.
- **Keaslian**: terdengar ditulis manusia dan cocok dengan registernya.
- **Kepadatan**: setiap kalimat membawa informasi.

Aturan skor:
- Skor di bawah 35: revisi sekali, lalu skor ulang. Maksimal dua putaran. Kalau masih di bawah 35, sebutkan sisa masalahnya dan tanya user apakah mau lanjut.
- Teks di bawah 50 kata tidak perlu diskor. Cukup terapkan aturan inti dan cek cepat.

## Format output

**Edit / Tulis**
1. Teks hasilnya, siap salin.
2. Skor dalam satu baris, misalnya `Skor: 42/50 (Kelugasan 9, Ritme 8, Kepercayaan 8, Keaslian 9, Kepadatan 8)`.
3. Kalau ada, bagian **Sengaja dipertahankan:** berisi daftar frasa beserta alasan satu kalimat.
4. Kalau ada, bagian **Perlu data:** berisi klaim yang butuh angka atau bukti dari user.

**Review**
- Daftar temuan dengan format `"kutipan pendek"`, nama pola, lalu saran perbaikan. Setelah itu skor.

## Referensi

- `references/frasa.md`: frasa basa-basi, penguat kosong, jargon, calque Inggris, gaya birokratis, gaya sok akrab. Baca untuk masalah pilihan kata. Lewati kalau permintaannya murni soal struktur.
- `references/struktur.md`: pola struktur template beserta perbaikannya. Lewati kalau permintaannya murni soal pilihan kata.
- `references/contoh.md`: contoh sebelum/sesudah untuk tiap register. Baca kalau user minta contoh atau kalau contoh jelas membantu.
