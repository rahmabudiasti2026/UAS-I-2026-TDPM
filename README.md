# Cara Menjalankan RuasSetara 

## 1. Prasyarat

- **Node.js** versi 20 atau lebih baru (disarankan LTS, mis. 22.x): https://nodejs.org
- **npm** (sudah termasuk bersama Node.js)
- Koneksi internet (aplikasi mengambil data dari Supabase)

Cek instalasi:

```bash
node --version
npm --version
```

## 2. Masuk ke folder project

```bash
# Windows (PowerShell / CMD)
cd ruassetara

# macOS / Linux
cd ruassetara
```

## 3. Install dependency

```bash
npm install
```

## 4. Environment variables

Buat file `.env.local` berisi kunci berikut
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
