# MataMandor AI

Aplikasi web yang memperkirakan kebutuhan material bangunan dari satu foto ruangan. Unggah foto ruangan atau lahan yang belum jadi, lalu AI menuliskan perkiraan ukuran, tipe ruangan, tingkat finishing, dan daftar material dasar seperti semen, cat, dan keramik.

Dibuat untuk #JuaraVibeCoding dari Google.

> Hasilnya adalah perkiraan awal dari foto, bukan hitungan teknik. Ukur ulang di lokasi sebelum belanja material.

## Fitur

- Unggah foto JPG, PNG, atau WebP sampai 4 MB
- Foto yang bukan ruangan atau bangunan ditolak dengan alasan yang jelas
- Ringkasan ruangan: ukuran, tipe, perkiraan luas, dan tingkat finishing
- Tabel kebutuhan material lengkap dengan jumlah, satuan, dan alasannya
- Unduh hasil sebagai PDF

## Teknologi

- Next.js 16, React 19, TypeScript, Tailwind CSS 4
- Gemini 2.5 Flash lewat `@google/genai`
- jsPDF untuk ekspor PDF
- Docker, siap untuk Google Cloud Run

## Menjalankan di komputer sendiri

Butuh Node.js 20 atau lebih baru dan API key Gemini.

```bash
git clone https://github.com/ibraiiian/MataMandor-AI-.git
cd MataMandor-AI-
npm install
```

Buat file `.env.local`:

```env
GEMINI_API_KEY=isi_api_key_kamu
```

Lalu jalankan:

```bash
npm run dev
```

Buka http://localhost:3000. File `.env.local` sudah diabaikan Git, jadi API key tidak ikut ter-commit.

## Menjalankan dengan Docker

```bash
docker build -t mata-mandor-ai .
docker run -p 3000:3000 -e GEMINI_API_KEY=isi_api_key_kamu mata-mandor-ai
```

## Struktur

| Lokasi | Isi |
|---|---|
| `app/page.tsx` | Halaman utama dan unggah foto |
| `app/api/analyze/route.ts` | Pemanggilan Gemini |
| `app/components/` | Komponen unggah, hasil, dan tabel material |
| `app/cara-kerja`, `app/keunggulan`, `app/tentang` | Halaman informasi |
| `lib/download.ts` | Pembuatan PDF |

Folder `mata-mandor-ai/` adalah salinan lama dari sebelum struktur proyek dipindah ke root. Yang dipakai adalah kode di root.
