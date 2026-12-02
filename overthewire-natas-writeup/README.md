# OverTheWire Natas Writeup

Dokumentasi penyelesaian wargame [Natas](https://overthewire.org/wargames/natas/) (web security) oleh **[NAMA KAMU]**.

> ⚠️ Password dan flag sengaja disensor (`[REDACTED]`). Repo ini fokus pada metodologi dan pemahaman kerentanan, bukan jawaban.

## Ringkasan

- **Tujuan:** [contoh: melatih dasar web exploitation]
- **Tools:** [contoh: Browser DevTools, Burp Suite, curl, Python]
- **Progres:** Level 0 → [X] dari 34
- **Terakhir diperbarui:** [YYYY-MM-DD]

## Progres

Status: ✅ selesai · 🚧 dikerjakan · ⬜ belum

| Level | Kerentanan | Tingkat | Status | Writeup |
|-------|------------|---------|--------|---------|
| 0 → 1 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas00-01.md) |
| 1 → 2 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas01-02.md) |
| 2 → 3 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas02-03.md) |
| 3 → 4 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas03-04.md) |
| 4 → 5 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas04-05.md) |
| 5 → 6 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas05-06.md) |
| 6 → 7 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas06-07.md) |
| 7 → 8 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas07-08.md) |
| 8 → 9 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas08-09.md) |
| 9 → 10 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas09-10.md) |
| 10 → 11 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas10-11.md) |
| 11 → 12 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas11-12.md) |
| 12 → 13 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas12-13.md) |
| 13 → 14 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas13-14.md) |
| 14 → 15 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas14-15.md) |
| 15 → 16 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas15-16.md) |
| 16 → 17 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas16-17.md) |
| 17 → 18 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas17-18.md) |
| 18 → 19 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas18-19.md) |
| 19 → 20 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas19-20.md) |
| 20 → 21 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas20-21.md) |
| 21 → 22 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas21-22.md) |
| 22 → 23 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas22-23.md) |
| 23 → 24 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas23-24.md) |
| 24 → 25 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas24-25.md) |
| 25 → 26 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas25-26.md) |
| 26 → 27 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas26-27.md) |
| 27 → 28 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas27-28.md) |
| 28 → 29 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas28-29.md) |
| 29 → 30 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas29-30.md) |
| 30 → 31 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas30-31.md) |
| 31 → 32 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas31-32.md) |
| 32 → 33 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas32-33.md) |
| 33 → 34 | [isi] | [Mudah/Sedang/Sulit] | ⬜ | [Lihat](levels/natas33-34.md) |

## Rekap Kerentanan

Ringkasan pola kerentanan yang ditemui: [notes/vulnerability-index.md](notes/vulnerability-index.md)

## Tools

Daftar tools dan kegunaannya: [notes/tools.md](notes/tools.md)

## Disclaimer

Dibuat untuk tujuan edukasi di lingkungan legal (wargame). Jangan gunakan teknik ini pada sistem tanpa izin.

## Kontak

- LinkedIn: [link]
- Email: [email]
