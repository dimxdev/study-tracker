[English](README.md) | **Bahasa Indonesia**

# Study Tracker

Study Tracker (di antarmukanya aplikasi ini menamai dirinya "Crawl") adalah pelacak web pribadi untuk mencatat dan memantau hal-hal yang ingin dipelajari. Pengguna menyimpan topik atau tugas, memindahkan masing-masing dari To Learn ke In Progress lalu Done, dan melihat kemajuannya dalam satu dasbor.

Aplikasi ini dibuat untuk satu pengguna pada satu peramban. Tidak ada backend, basis data, maupun login: seluruh data disimpan di `localStorage`, dan semua operasi CRUD serta statistik dihitung di sisi klien.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/study-tracker-1.webp" width="100%" alt="Study Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/study-tracker-2.webp" width="49%" alt="Study Tracker" />
  <img src="docs/screenshots/study-tracker-3.webp" width="49%" alt="Study Tracker" />
</p>

## Fitur

- Membuat, mengubah, dan menghapus item, masing-masing dengan status: To Learn, In Progress, atau Done.
- Setiap item memiliki judul, deskripsi, kategori, prioritas (low, medium, high), dan sejumlah tautan sumber belajar dengan label singkat.
- Pencarian, filter berdasarkan status, kategori, dan prioritas, serta pengurutan berdasarkan terbaru, prioritas, atau abjad.
- Empat tampilan: Beranda, Kategori, Analitik, dan Riwayat.
- Kategori kustom (bawaan: Frontend, Backend, Mobile, System Design, DevOps) yang dapat diganti nama atau dihapus. Saat kategori dihapus, item di dalamnya dapat dipindahkan ke kategori lain.
- Statistik: ringkasan per status, bilah kemajuan keseluruhan, grafik per kategori, dan jumlah item selesai per bulan.
- Streak hari aktif berturut-turut dan kutipan motivasi acak.
- Animasi konfeti saat sebuah item ditandai selesai.
- Data dari format lama (satu string `resourceLink`) dimigrasikan otomatis saat dimuat.

## Teknologi

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS v4
- [Motion](https://motion.dev) untuk animasi
- `localStorage` peramban untuk penyimpanan (kunci `crawl-tracker-data`)

Grafik per kategori berupa komponen CSS ringan, sehingga tidak memakai pustaka grafik.

## Struktur proyek

```
app/            # layout, gaya global, dan satu halaman
components/     # kartu, formulir, modal, toolbar, grafik, konfeti, navigasi samping
components/views/   # tampilan Beranda, Kategori, Analitik, dan Riwayat
hooks/          # useTracker: state, sinkronisasi localStorage, dan aksi
lib/            # konstanta, filter, format, kutipan, dan helper penyimpanan
types/          # tipe TypeScript
```

## Memulai

Prasyarat: Node.js dan npm.

```bash
git clone https://github.com/dimxdev/study-tracker.git
cd study-tracker
npm install
npm run dev
```

Buka http://localhost:3000. Skrip lainnya:

```bash
npm run build   # build produksi
npm run start   # menjalankan hasil build produksi
npm run lint    # menjalankan ESLint
```

## Konteks

Proyek pribadi, dibuat untuk mencatat dan memantau kemajuan belajar di satu tempat.
