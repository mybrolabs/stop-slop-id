# stop-slop-id

Skill Claude untuk membersihkan **pola tulisan AI ("slop") dari teks berbahasa Indonesia**: basa-basi pembuka, jargon marketing, calque dari bahasa Inggris ("menyelami lebih dalam", "memainkan peran krusial"), gaya birokratis, dan struktur template seperti "Bukan sekadar X, tapi Y".

Skill ini mengenali **register** teks (baku, semi-formal, santai/"lu-gue") dan tidak mengubahnya. Caption tetap santai, surat resmi tetap resmi.

## Isi

```
stop-slop-id/
├── SKILL.md                  # aturan inti, cek cepat, skor, format output
└── references/
    ├── frasa.md              # daftar frasa slop + penggantinya
    ├── struktur.md           # 15 pola struktur template
    └── contoh.md             # 5 contoh sebelum/sesudah per register
```

## Cara pasang

**Claude Code**

```bash
git clone https://github.com/mybrolabs/stop-slop-id ~/.claude/skills/stop-slop-id
```

**Claude.ai / aplikasi Claude**

Download repo ini sebagai ZIP, lalu upload di bagian Skills pada pengaturan Claude.

## Cara pakai

Cukup minta dengan bahasa biasa:

- "Rapikan caption ini biar nggak kedengeran kayak AI"
- "Review artikel ini, tandai bagian yang slop"
- "Tulis email penawaran ke calon klien, jangan pakai bahasa template"

Ada tiga mode:

| Mode | Pemicu | Hasil |
|---|---|---|
| Edit | rapikan, tulis ulang, perbaiki | teks baru + skor |
| Tulis | buatin, tulis, draft | teks baru + skor |
| Review | cek, review, audit | daftar temuan + skor, tanpa menulis ulang |

Skornya terdiri dari lima dimensi (Kelugasan, Ritme, Kepercayaan, Keaslian, Kepadatan), masing-masing 1–10, dengan total maksimal 50.

## Prinsip

- Suara penulis tidak dihapus. Frasa khas penulis cuma ditandai.
- Data tidak dikarang. Klaim kosong yang butuh angka ditandai `[perlu data]`.
- Konten teknis (kode, nama produk, angka, kutipan) tidak disentuh.

## Kontribusi

Ketemu slop khas bahasa Indonesia yang belum masuk daftar? Kirim PR ke `references/frasa.md` atau `references/struktur.md`, sertakan contoh kalimat dan penggantinya.

## Kredit

Terinspirasi dari [stop-slop](https://github.com/wunki/amplify) karya wunki, yang ditulis untuk bahasa Inggris. Skill ini ditulis ulang dari nol untuk bahasa Indonesia, bukan terjemahan.

## Lisensi

MIT
