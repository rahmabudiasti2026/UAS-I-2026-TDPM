# Cara Menjalankan RuasSetara (PLSV) di Laptop Anda

Aplikasi **RuasSetara — Media Pembelajaran PLSV** (Next.js 15 + Supabase + Tailwind CSS).
Zip ini adalah salinan lengkap source code pada branch `arena/31e594ae-uas-media-digital`.

> ⚠️ File `.env.local` di dalam zip berisi kunci rahasia (Supabase service role key & kredensial demo).
> Jangan unggah zip ini ke tempat publik (repo GitHub publik, grup WA, dll.) dan jangan commit `.env.local` ke Git.

## 1. Prasyarat

- **Node.js** versi 20 atau lebih baru (disarankan LTS, mis. 22.x): https://nodejs.org
- **npm** (sudah termasuk bersama Node.js)
- Koneksi internet (aplikasi mengambil data dari Supabase)

Cek instalasi:

```bash
node --version
npm --version
```

## 2. Ekstrak & masuk ke folder project

Ekstrak `RuasSetara-PLSV-project.zip`, lalu buka terminal/command prompt di folder `ruassetara-plsv`:

```bash
# Windows (PowerShell / CMD)
cd ruassetara-plsv

# macOS / Linux
cd ruassetara-plsv
```

## 3. Install dependency

```bash
npm install
```

## 4. Environment variables

File `.env.local` **sudah disertakan** di dalam zip (lengkap dengan nilai Supabase & demo), jadi langkah ini bisa langsung dilewati.

Jika suatu saat Anda ingin membuatnya ulang, buat file `.env.local` berisi kunci berikut
(lihat `.env.example` untuk formatnya):

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
TEACHER_REGISTRATION_CODE=...
DEMO_GURU_EMAIL=...
DEMO_GURU_PASSWORD=...
DEMO_SISWA_EMAIL=...
DEMO_SISWA_PASSWORD=...
```

## 5. Jalankan mode development

```bash
npm run dev
```

Buka browser: **http://localhost:3000**

Halaman yang bisa dicoba:

- `/` — beranda
- `/daftar` — pendaftaran (gerbang kode demo: **1234** → pilih peran Siswa/Guru)
- `/masuk` — masuk (gerbang kode demo yang sama: **1234**)
- `/diskusi` — ruang diskusi kelas PLSV
- `/evaluasi`, `/materi`, `/latihan`, `/profil-pengembang`

## 6. (Opsional) Mode production

```bash
npm run build
npm start
```

Aplikasi berjalan di **http://localhost:3000**.

## 7. (Opsional) Cek kualitas kode

```bash
npm run typecheck   # cek TypeScript
npm test            # jalankan 68 unit test (vitest)
```

## 8. Catatan penting

- **Jangan commit `.env.local`** ke Git — file ini sudah masuk `.gitignore`.
- Data (auth, progres, dll.) tersimpan di project Supabase yang sama dengan yang dipakai versi production, jadi progres Anda di laptop dan di https://ruassetara-plsv.vercel.app berbagi database yang sama.
- Jika port 3000 dipakai aplikasi lain, jalankan dengan port berbeda: `npm run dev -- -p 3001` (dev script sudah memakai `-p 3000`; sesuaikan di `package.json` bila perlu).
- Folder `node_modules` dan `.next` sengaja tidak disertakan di zip — keduanya dibuat ulang otomatis oleh `npm install` / `npm run dev|build`.
