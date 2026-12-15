# Dokumen Serah-Terima Proyek (Handoff) — SIMOP DPMPTSP

Dokumen ini disusun sebagai acuan tunggal bagi agen/pengembang penerus agar dapat melanjutkan pengembangan **SIMOP DPMPTSP (KP-SIMOP)** tanpa kehilangan konteks, keputusan arsitektural, maupun batasan teknis yang telah disepakati. Seluruh fakta di bawah ini diverifikasi langsung terhadap repositori aktual dan riwayat pengerjaan proyek.

---

## 1. Ringkasan Proyek

**SIMOP DPMPTSP** adalah aplikasi web operasional internal untuk **Dinas Penanaman Modal dan Pelayanan Terpadu Satu Pintu (DPMPTSP) Kabupaten Karawang** (penulisan ulang *greenfield* dari sistem lama Express/Prisma/MySQL ke arsitektur modern full-stack). Sistem ini mengelola penjadwalan tugas harian pegawai, verifikasi bukti laporan lapangan, katalog inventaris ATK/aset beserta tiket permohonan barang/kerusakan, serta monitoring ketetapan retribusi PBG dan pengingat jatuh tempo via WhatsApp. Pengguna sistem adalah aparatur dinas yang terbagi ke dalam 4 bidang (`SEKRETARIAT`, `PTSP`, `PM`, `PENGAWASAN`) dengan dua peran akses ketat: **`ADMIN`** (pengelola penuh operasional, verifikasi, inventaris, kepegawaian, PBG, dan bot WA) dan **`PEGAWAI`** (pelaksana tugas mandiri, pengaju tiket layanan, serta pengelola profil/kata sandi pribadi).

---

## 2. Stack dan Arsitektur

- **Framework & Bahasa**: Next.js `^16.4.3` (App Router, TypeScript strict, React 19). Build produksi wajib menggunakan `next build --webpack` (bukan Turbopack) sesuai konfigurasi `package.json`.
- **Database & ORM**: PostgreSQL di Neon (region Singapura) menggunakan Drizzle ORM `^0.40.0` + `drizzle-kit ^0.30.5`. Koneksi runtime memakai `pg.Pool` (`max: 5`, `idleTimeoutMillis: 30000`, SSL aktif) di `src/db/index.ts` agar mendukung transaksi interaktif penuh (`db.transaction()`), bukan driver `neon-http` yang *stateless*.
- **Struktur Modul (`src/modules/`)**:
  Setiap fitur bisnis diisolasi di `src/modules/<fitur>/` (`auth`, `dashboard`, `inventaris`, `jadwal`, `pbg`, `pegawai`, `profil`, `search`, `tiket`, `verifikasi`) dengan pemisahan `schema.ts` (Zod), `queries.ts` (baca server), `actions.ts` (`'use server'` RPC mutasi), `lib/` (logika domain murni), dan `components/` (UI spesifik modul).
- **Autentikasi & Guard Sesi**:
  Better Auth `^1.2.9` dengan plugin `username()` dan `admin()`, cookie sesi `HttpOnly` + `SameSite=Lax`, hashing Scrypt, dan *rate limiting* persisten di tabel `rate_limits` (10 req/menit pada endpoint login). Login memakai username yang dipetakan ke email sintetis `@simop.local` (`getSyntheticEmail`). Guard otorisasi di `src/lib/session.ts` (`requireAuth`, `requireRole`) dan `src/app/(app)/layout.tsx` melakukan validasi status aktif/banned langsung ke database (`checkDbActive: true`).
- **Alur Unggah & Pratinjau Cloudflare R2**:
  Bucket privat R2 diakses melalui `@aws-sdk/client-s3` + `s3-request-presigner` (`src/lib/storage.ts`). Klien meminta Presigned PUT URL lewat `POST /api/uploads/sign` (validasi peran, kepemilikan jadwal, ekstensi, dan batas 5 MB), mengunggah langsung dari browser ke R2, lalu `submitLaporanAction` memverifikasi objek nyata di R2 via `HeadObjectCommand` (`verifyR2Object`). Pratinjau menggunakan Presigned GET URL berumur 300 detik lewat `GET /api/uploads/preview`.
- **Abstraksi WhatsApp & Mode Dry-Run**:
  `src/lib/wa.ts` mendefinisikan `WaSender` dengan `FonnteWaSender` (`POST https://api.fonnte.com/send`, timeout 10 detik, header `Authorization: <FONNTE_TOKEN>`) dan `ConsoleWaSender` (*dry-run*). `resolveWaSender()` hanya memakai Fonnte bila `FONNTE_TOKEN` terisi **dan** pengaturan `wa_bot_aktif === 'true'`; selain itu otomatis fallback ke *dry-run*. Nomor WA disensor (`maskWaNumber`: `62812****7890`) di server dan di log.
- **Cron PBG & Idempotensi**:
  `GET /api/cron/pbg-reminder` (`vercel.json`: `"0 2 * * *"` = 09.00 WIB, `regions: ["sin1"]`) dilindungi header `Authorization: Bearer ${CRON_SECRET}` dengan `crypto.timingSafeEqual`. `runPbgReminder` (`src/modules/pbg/lib/reminder.ts`) mengunci target H s.d. H+3 WIB menggunakan `jatuhTempoSnapshot` deterministik (`YYYY-MM-DDT00:00:00+07:00`), menyisipkan baris `notifikasi_log` berstatus awal `'PENDING'` via `ON CONFLICT DO NOTHING`, dan mengklaim ulang secara atomik baris `'DRY_RUN'`, `'GAGAL'`, atau `'PENDING'` yang menggantung $> 10$ menit.
- **Penanganan Tanggal WIB**:
  Seluruh logika kalender menggunakan zona waktu `Asia/Jakarta` (WIB) melalui `src/lib/dates.ts` (`toWibDateString`, `formatDate`). Kolom tanggal di DB (`jadwal.tanggal`, `pbg.jatuh_tempo`) bertipe SQL `date` murni (`YYYY-MM-DD`) tanpa objek `Date` ber-offset jam.
- **Design Token & Tema**:
  Mengikuti `docs/DESIGN.md` ("Genesis") dengan token CSS 2 lapis (`:root` terang & `.dark` gelap) di `src/styles/globals.css`, dikelola oleh `next-themes` (`ThemeProvider`, `ThemeToggle`), serta arsitektur Sidebar yang dapat dilipat (`AppShell`, `Sidebar`, `TopHeader`, `MobileSidebarDrawer`).

---

## 3. Yang Sudah Berhasil Dibuat

| Modul / Fase | Fitur | File Utama | Status | Bukti |
| :--- | :--- | :--- | :---: | :--- |
| **Fase 0** | Fondasi Next.js 16, Drizzle ORM, env Zod, R2 helper, Design System Genesis | `next.config.ts`, `src/lib/env.ts`, `src/lib/storage.ts`, `src/styles/globals.css` | **Selesai** | `pnpm typecheck`, `pnpm check:tokens`, `pnpm build` |
| **Fase 1** | Auth Better Auth (username + `@simop.local`), rate limit DB, CRUD pegawai, deaktivasi atomik | `src/lib/auth.ts`, `src/lib/session.ts`, `src/lib/user-management.ts`, `src/modules/pegawai/*`, `src/db/seed.ts` | **Selesai** | Vitest (`auth.test.ts`, `session.test.ts`, `user-management.test.ts`, `trusted-origins.test.ts`), Playwright `smoke.spec.ts` |
| **Fase 2** | Generator jadwal WIB (`YYYY-MM-DD`), upload bukti R2 (foto/PDF), verifikasi ACC/Revisi | `src/modules/jadwal/*`, `src/modules/verifikasi/*`, `src/app/api/uploads/*` | **Selesai** | Vitest (`jadwal-generator.test.ts`, `storage-and-verifikasi.test.ts`, `dates.test.ts`) |
| **Fase 3** | Katalog barang, kode otomatis, stok_log (`stokSebelum`/`stokSesudah`), soft-archive, tiket atomik anti double-ACC | `src/modules/inventaris/*`, `src/modules/tiket/*`, `src/modules/tiket/lib/transitions.ts` | **Selesai** | Vitest (`inventaris-dan-tiket.test.ts`, `tiket-concurrency.test.ts`, `tiket-transitions.test.ts`) |
| **Fase 4** | CRUD PBG (SKRD unik, normalisasi WA `628xxx`, masking server), filter H-3 WIB | `src/modules/pbg/actions.ts`, `queries.ts`, `schema.ts`, `PbgTable.tsx`, `PbgFormDialog.tsx` | **Selesai** | Vitest (`pbg.test.ts`) |
| **Fase 4b** | Bot WA (`FonnteWaSender`/`ConsoleWaSender`), Cron `/api/cron/pbg-reminder`, UI 3 tab PBG, log pengiriman, aturan non-blocking `DRY_RUN`/`GAGAL` | `src/lib/wa.ts`, `src/app/api/cron/pbg-reminder/route.ts`, `src/modules/pbg/lib/*`, `PbgTabs.tsx`, `WaBotSettingsPanel.tsx`, `NotifikasiLogTable.tsx`, `vercel.json` | **Selesai** *(belum ada suite unit/E2E khusus Fase 4b)* | `pnpm typecheck`, `pnpm lint`, `pnpm check:tokens`, `pnpm build`, `pnpm test:e2e` (10/10) |
| **Fase 5** | Dashboard Admin (DonutChart tugas + Alert stok menipis) & Pegawai (ProgressRing + Timeline), Profil & ubah password, CommandMenu (⌘K), Security Headers & CSP | `src/modules/dashboard/*`, `src/modules/profil/*`, `src/modules/search/*`, `src/components/shared/CommandMenu.tsx` | **Selesai** | Vitest (`bertugas-hari-ini-db.test.ts`, `stok-menipis-db.test.ts`, `profil.test.ts`, `search.test.ts`), Playwright `smoke.spec.ts` |
| **Redesign (A/B/C + Mobile)** | Tema gelap/terang (`next-themes`), WCAG AA/AAA, Sidebar collapsible + TopHeader, hierarki tipografi, perbaikan dialog & tabel mobile 375px | `src/components/layout/*`, `src/components/ui/dialog.tsx`, `src/components/shared/*`, `scripts/contrast.mjs`, `e2e/mobile.spec.ts` | **Selesai** | Vitest (16 suite, 80/80 lulus), Playwright (10/10 lulus termasuk 4 tes mobile 375×667), `check:contrast` (28/28 lulus), `check:tokens`, `build` |
| **Dokumentasi Bab 4 & Audit** | Penyusunan & penyelarasan 6 dokumen Bab 4 + diagram UML (`use-case` 22 UC 1-ke-1 dengan FR, `class-diagram.html` tema gelap Neon, `class-diagram-uml.html` B&W terpusat `User`) + ekspor chat | `docs/bab4/*.md`, `docs/bab4/diagram/*`, `docs/chat-export.md` | **Selesai** *(commit `444919e`)* | Audit path (`audit_paths.mjs`: 0 missing path, 0 klaim usang) |

---

## 4. Riwayat Proses

Urutan fase dan keputusan penting yang telah dilalui:

1. **Fase 0 → 1 (Setup & Auth)**:
   - Sempat dipertimbangkan Next.js 15, namun langsung ditingkatkan ke Next.js `^16.4.3` dengan `next build --webpack` agar kompatibel stabil.
   - Autentikasi Better Auth dikonfigurasi menggunakan plugin `username()` dengan email sintetis `@simop.local` karena aparatur dinas login menggunakan username tanpa ketergantungan server SMTP.
   - Rate limit menggunakan tabel `rate_limits` di PostgreSQL agar persisten lintas instance serverless Vercel.
2. **Fase 2 → 3 (Jadwal, Verifikasi, Inventaris, Tiket)**:
   - *Yang dicoba lalu dibuang*: Generator jadwal sempat menyertakan jam dinas `08:00-16:00` dan memakai kolom `tanggalMulai`/`tanggalSelesai` bertipe `timestamptz` dengan objek `Date`. Hal ini memicu potensi pergeseran hari akibat perbedaan UTC/WIB, sehingga dibuang dan distandardisasi via migrasi `0004_canonical_jadwal_tanggal.sql` menjadi kolom tunggal `tanggal date NOT NULL` berisi string `'YYYY-MM-DD'`.
   - Penamaan kolom bukti disamakan menjadi `bukti_key` (bukan `foto_key`).
   - Penambahan `catatan_admin` di tiket (migrasi `0001`), `stok_sebelum`/`stok_sesudah` di `stok_log`, serta pola *Atomic Claim First* pada `accTiketAction` (`UPDATE tiket SET status='ACC' WHERE id=? AND status='MENUNGGU' RETURNING *`) untuk mencegah *double approval* saat permintaan konkurensi.
3. **Fase 4 → 5 (PBG & Dashboard)**:
   - Skema PBG distandardisasi via `0002_canonical_pbg_schema.sql` (`no_skrd`, `pemohon`, `lokasi`, `nominal numeric(14,2)`, `jatuh_tempo date`, `dibayar_pada`).
   - *Yang dicoba lalu diperbaiki*: `getPbgDueSoon` dilarang memakai `CURRENT_DATE` SQL; diubah memakai parameter tanggal WIB dari `dates.ts`. Skrip sekali pakai `scripts/sync-snapshot.mjs` dibuat untuk merapikan snapshot setelah migrasi manual, lalu dihapus permanen setelah `drizzle-kit generate` bersih.
   - Dashboard Admin sempat menyamakan angka pusat Donut Chart (tugas) dengan kartu "Bertugas Hari Ini" (pegawai unik), lalu dipisahkan tegas: kartu = `countDistinct(pegawaiId)`, Donut Chart = total penugasan (`count(jadwal.id)`) per `lokasi_tipe` tanpa warna indigo.
   - CSP produksi (`next.config.ts`) menghapus `'unsafe-eval'` di produksi dan mengizinkan host presisi R2 (`https://<accountId>.r2.cloudflarestorage.com` dan `https://<bucket>.<accountId>.r2.cloudflarestorage.com`).
4. **Redesign (Fase A, B, C & Mobile)** *(sudah di-merge ke `main` via PR #1 `845de1f`)*:
   - Memperbaiki kontras tombol `primary` di tema gelap (sebelumnya 4.47:1 < 4.5:1) dan kontras tema terang di `scripts/contrast.mjs`.
   - Mengganti `TopNav`/`NavLinks` lama dengan `Sidebar` collapsible + `TopHeader` + `MobileSidebarDrawer` (menghapus komponen top nav lama).
   - Memperbaiki *dialog clipping* di mobile dengan menambahkan `DialogBody` (`flex-1 min-h-0 overflow-y-auto overscroll-contain`) di `dialog.tsx` & `Modal.tsx`, serta memperbaiki *horizontal overflow* tabel dengan `[contain:paint]` dan pembungkus `TabsList` scrollable.
5. **Fase 4b (Cron & Bot WhatsApp)** *(sudah di-merge ke `main` via PR #2 `e50aeee`)*:
   - Memverifikasi API resmi Fonnte (`POST https://api.fonnte.com/send`, header `Authorization: <token>`, `multipart/form-data`).
   - Menambahkan migrasi `0005_pale_rawhide_kid.sql` (nilai enum `MANUAL`, `DRY_RUN`, `PENDING`).
   - *Bug yang ditemukan & diperbaiki*:
     - `0004_snapshot.json` memiliki `prevId` menunjuk ke dirinya sendiri sehingga menyebabkan *parent collision* saat `db:generate`; diperbaiki menunjuk ke ID snapshot `0003`.
     - Build error `Module not found: Can't resolve 'dns'` terjadi karena Client Component `WaBotSettingsPanel.tsx` mengimpor `renderWaReminderTemplate` dari `reminder.ts` yang mengimpor `@/db` (`pg`). Diperbaiki dengan memisahkan fungsi murni ke `src/modules/pbg/lib/template.ts`.
     - `jatuh_tempo_snapshot` untuk cron dikunci deterministik ke `YYYY-MM-DDT00:00:00+07:00` agar `unique_pbg_notifikasi` benar-benar mencegah kirim ganda.
6. **Branch Aktif Saat Ini (`chore/dryrun-rule`) & Sinkronisasi Bab 4**:
   - Memperbaiki aturan di `reminder.ts` agar baris `DRY_RUN` dan `GAGAL` tidak memblokir antrean pengingat saat bot diaktifkan, melainkan diklaim ulang secara atomik.
   - Memperbarui seluruh 6 dokumen `docs/bab4/*.md` dan `use-case.mmd`/`.puml` (termasuk memperbaiki klaim palsu adanya tautan `wa.me` di `03-backend.md` dan path salah `CommandMenu.tsx` di `daftar-nomor.md`, serta menyelaraskan 22 Use Case 1-ke-1 dengan `FR-01` s.d. `FR-22`), serta menambahkan diagram HTML `docs/bab4/diagram/class-diagram.html` (tema gelap Neon) dan `docs/bab4/diagram/class-diagram-uml.html` (UML hitam-putih terpusat pada `User`).
   - Seluruh perubahan telah di-commit pada branch `chore/dryrun-rule` melalui commit `444919e` (`feat: add humanizer skill, documentation, and WhatsApp bot reminder updates`).
   - Verifikasi lanjutan yang sudah dijalankan di `chore/dryrun-rule`: `pnpm test` (16 suite, 80/80 lulus), `pnpm build` (lulus, dengan catatan peringatan *security advisory* untuk `next@16.4.3`), dan `pnpm test:e2e` (10/10 lulus).
   - *Catatan perbedaan riwayat vs repo*: Di percakapan Fase 4b pekerjaan dilakukan di `feat/wa-cron`, namun di repositori aktual `redesign` dan `feat/wa-cron` sudah di-merge ke `main`, dan branch aktif saat ini adalah `chore/dryrun-rule` (commit terbaru `444919e`, belum di-merge ke `main`).

---

## 5. Keputusan Terkunci

Keputusan berikut **TIDAK boleh diubah** tanpa persetujuan eksplisit dari pemilik proyek:

1. **Jangan mengedit atau meregenerate migrasi lama (`0000` s.d. `0005`)**: Database sudah diterapkan secara bertahap. Perubahan skema baru wajib menambah file migrasi baru yang aman untuk data lama (`ALTER ... IF NOT EXISTS` / aman migrasi data).
2. **Jangan pernah menulis/menjalankan tes ke `DATABASE_URL` dev**: Seluruh tes DB wajib memakai `DATABASE_URL_TEST` dan menolak jalan jika `DATABASE_URL_TEST` kosong atau sama dengan `DATABASE_URL`.
3. **Kolom `jadwal.tanggal` wajib bertipe `date` murni (`YYYY-MM-DD` WIB)**: Jangan dikembalikan ke `timestamp` atau rentang `tanggalMulai`/`tanggalSelesai`.
4. **Tidak ada fitur *hard delete* pegawai**: Gunakan `togglePegawaiStatusAction` (`deactivateUser`: `aktif = false`, `banned = true`, hapus seluruh `sessions`) demi keutuhan audit log, tiket, dan jadwal.
5. **Status `jadwal_status.DITOLAK` bersifat pasif**: Penolakan verifikasi mengembalikan status jadwal ke `'BELUM_DIKERJAKAN'` disertai `catatan_verifikator` wajib ($\ge 5$ karakter) agar pegawai bisa merevisi dan mengunggah ulang bukti.
6. **Pola *Atomic Claim First* pada transaksi kritis**: Baik `accTiketAction` (`WHERE status='MENUNGGU'`) maupun `runPbgReminder` (`INSERT ... ON CONFLICT DO NOTHING` + klaim ulang atomik `UPDATE ... RETURNING`) wajib dipertahankan untuk mencegah *race condition*.
7. **Masking nomor WA & privasi UU PDP**: Daftar PBG, log konsol, dan kolom `notifikasi_log` hanya boleh menyimpan/menampilkan nomor tersensor (`62812****7890`). Nomor penuh hanya diambil via `getPbgFullContactAction` saat Admin membuka dialog edit.
8. **Indigo hanya untuk elemen interaktif & tanpa warna hex hardcoded**: Dilarang memakai indigo untuk segmen chart (`DonutChart`), dan dilarang menambah warna hex atau palet Tailwind mentah (`bg-white`, `text-gray-500`, dll.) di luar `src/styles/globals.css`.
9. **Komunikasi WhatsApp hanya satu arah (*outbound*) dengan batas aman**: Maksimal 50 target per eksekusi cron, jeda 1,2 detik antar pesan, batas 1 pesan `MANUAL` per PBG per jam, dan `DRY_RUN`/`GAGAL` tidak memblokir pengiriman nyata berikutnya.
10. **Jangan pernah meng-commit langsung ke `main`**: Kerjakan perubahan di branch fitur/perbaikan terpisah dan ajukan untuk ditinjau.

---

## 6. Konvensi Wajib

- **Bahasa**: Seluruh teks UI, pesan error ramah pengguna, toast, label validasi Zod, dan dokumentasi proyek menggunakan **Bahasa Indonesia**. Nama simbol kode, variabel, dan komentar teknis menggunakan Bahasa Inggris (atau penjelasan singkat yang konsisten dengan modul).
- **Arsitektur Komponen**:
  - Dependensi satu arah: `app → modules/components → components/shared → components/ui → lib`. Komponen `ui/` dan `shared/` dilarang mengimpor dari `modules/` atau `app/`.
  - Halaman `page.tsx` tipis ($\le 60$ baris), menyertakan `loading.tsx`, `error.tsx`, dan `metadata`.
  - Dilarang `alert()`/`confirm()` bawaan browser; gunakan `sonner` toast dan `ConfirmDialog`.
  - Seluruh dialog memakai `DialogHeader` + `DialogBody` + `DialogFooter` (`Modal.tsx`) agar aman di-scroll pada layar mobile.
  - Client Component (`'use client'`) dilarang keras mengimpor modul database (`@/db`, `drizzle-orm`, atau modul server yang mengimpornya). Letakkan fungsi murni/konstanta bersama di file terpisah (seperti `src/modules/pbg/lib/template.ts`).
- **Token Desain & Aksesibilitas**:
  - Gunakan CSS tokens dari `src/styles/globals.css` dan kelas semantik Tailwind (`bg-surface`, `text-text-primary`, `text-text-secondary`, `border-border`, `bg-primary`, dll.).
  - Teks metadata/sekunder gunakan `text-text-secondary` (bukan `text-text-neutral` yang dikhususkan untuk placeholder/disabled agar lulus kontras WCAG AA $\ge 4.5:1$).
  - Font `font-mono` (JetBrains Mono) hanya untuk kode barang, nomor SKRD, NIP, nomor tiket, nomor WA, dan waktu log—bukan untuk label/overline UI.
- **Perintah Verifikasi Wajib**:
  - `pnpm typecheck` (`tsc --noEmit`)
  - `pnpm lint` (`eslint .`)
  - `pnpm check:tokens` (`node scripts/check-tokens.mjs` — cek hex, palet Tailwind non-adaptif, dan `rgb`/`hsl` literal)
  - `pnpm check:contrast` (`node scripts/contrast.mjs` — validasi 28 pasangan kontras WCAG AA/AAA terang & gelap)
  - `pnpm test` (`vitest run` — menggunakan `DATABASE_URL_TEST`)
  - `pnpm build` (`next build --webpack`)
  - `pnpm test:e2e` (`playwright test` — dijalankan terhadap build produksi dengan `DATABASE_URL_TEST` dan kredensial env E2E)

---

## 7. Masalah Terbuka dan Utang Teknis

1. **Cakupan Uji Khusus Fase 4b & Sinkronisasi Migrasi `neondb_test`**:
   - `pnpm test` (16 suite, 80/80), `pnpm build`, dan `pnpm test:e2e` (10/10) sudah berhasil dijalankan pada branch `chore/dryrun-rule`. Namun, belum ada test suite unit/E2E otomatis khusus untuk `src/lib/wa.ts`, `src/modules/pbg/lib/reminder.ts`, `/api/cron/pbg-reminder`, maupun klaim ulang `DRY_RUN`/`GAGAL`.
   - Selain itu, saat pengujian live *black box* terhadap `GET /api/cron/pbg-reminder` menggunakan `DATABASE_URL_TEST`, terdeteksi error DB `invalid input value for enum notifikasi_status: "PENDING"`, yang menandakan migrasi `0005_pale_rawhide_kid.sql` belum diterapkan pada `neondb_test`.
   - *Langkah berikutnya yang disarankan*: Jalankan migrasi pada `neondb_test`, lalu tulis unit/integration test di `tests/` untuk `runPbgReminder` (idempotensi `jatuhTempoSnapshot`, klaim ulang `DRY_RUN`/`GAGAL`/`PENDING > 10m`, batas manual 1/jam, otorisasi `CRON_SECRET` `timingSafeEqual`).
2. **Status Branch `chore/dryrun-rule` & Peringatan Keamanan Next.js**:
   - Perubahan sebelumnya sudah di-commit pada `444919e` (mencakup kode Fase 4b, dokumentasi `docs/`, serta aset lokal seperti `.ua/`, `data/skills/`, `skills/`, dan `tsconfig.tsbuildinfo`), namun branch `chore/dryrun-rule` belum di-merge ke `main`.
   - `pnpm build` memunculkan peringatan bahwa `next@16.4.3` terdampak kerentanan keamanan yang telah diketahui (*known security vulnerability*); disarankan menjalankan upgrade Next.js pada branch/worktree terpisah sebelum rilis produksi.
3. **Utang Teknis Komponen Besar (> 200 Baris)** *(tercatat di `docs/DECISIONS.md` Bagian 15)*:
   - `TiketAdminTable.tsx`, `PbgTable.tsx`, `JadwalAdminTable.tsx`, `BarangTable.tsx`, dan `PegawaiTable.tsx` melebihi batas ideal 200 baris dan perlu dipecah menjadi sub-komponen di masa mendatang.
4. **Warning Lint Library Eksternal (2 Warning)**:
   - `pnpm lint` menyisakan 2 warning `react-hooks/incompatible-library` pada `DataTable.tsx` (`useReactTable`) dan `JadwalFormDialog.tsx` (`watch()` dari React Hook Form). Aturan lint tidak dimatikan; biarkan atau tangani saat upgrade library terkait.
5. **Fitur Lanjutan yang Ditangguhkan / Belum Dibangun**:
   - **Webhook Bot WhatsApp Dua Arah**: Balasan masuk dari pemohon belum diimplementasikan (saat ini murni *outbound*).
   - **Pengingat Jadwal Harian Pegawai via WA**: Kerangka `WaSender` sudah siap pakai, namun belum dihubungkan ke modul jadwal.
   - **Modul Arsip Penyimpanan Surat per Bidang**: Baru berada pada tahap pembahasan arsitektur awal (belum ada skema, migrasi, maupun kode yang disetujui). Jangan membuat implementasinya sebelum berdiskusi ulang dengan pemilik proyek terkait akses lintas bidang Sekretariat, detail kolom tata naskah, dan alur kerja disposisi.
