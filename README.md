# 🧠 Sinapsis (Frontend)

Frontend untuk **Sinapsis**, aplikasi catatan belajar bertenaga AI. Pengguna menulis catatan dengan editor *rich text*, lalu AI membantu mengubahnya menjadi materi belajar seperti **flashcard**, **kuis**, dan **mind map**.

## ✨ Fitur

- Autentikasi pengguna
- Editor catatan *rich text* (Tiptap)
- Panel AI: flashcard, kuis, dan mind map dari isi catatan
- Mode belajar (*study*) per catatan
- Tempat sampah (*trash*) untuk catatan yang dihapus
- Berbagi catatan dan tautan antar catatan
- Tema terang/gelap

## 🛠️ Teknologi

- Next.js 16 (App Router, Server Actions) + TypeScript
- Tailwind CSS 4 + shadcn/ui
- Tiptap (editor), Zustand (state), Zod (validasi)
- Vercel AI SDK
- Drizzle ORM
- Laravel Echo / Reverb (real-time), Uploadthing (unggah file)

Dokumentasi teknis lengkap ada di [GUIDES.md](GUIDES.md).

## 🚀 Menjalankan Secara Lokal

```bash
git clone https://github.com/JeffryVisnu/sinapsis-ai-notes-web.git
cd sinapsis-ai-notes-web
bun install        # atau npm install
# buat file .env.local dan isi variabel lingkungan (lihat bagian Environment Configuration di GUIDES.md)
bun dev            # atau npm run dev
```

Buka `http://localhost:3000`.

## 📁 Struktur Singkat

```
src/
├── app/          Halaman (auth, notes, study, trash)
├── actions/      Server Actions (notes, ai, studyTools, sharing, links)
├── components/   Komponen UI & panel AI
├── stores/       Zustand store
└── types/        Tipe & skema Zod
```
