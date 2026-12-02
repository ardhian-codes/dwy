# December, With You

**A Little World Made by Ian, for Aza.** Frontend satu `index.html` untuk GitHub Pages; backend memakai Supabase Auth, Postgres, dan Row Level Security (RLS).

## Konfigurasi awal

1. Buat project di https://supabase.com/.
2. Buka Project Settings → API.
3. Salin Project URL dan anon/publishable key.
4. Isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` di bagian atas script `index.html`.
5. Jangan pernah memasukkan `service_role` key ke HTML publik.
6. Jalankan SQL di bawah melalui Supabase → SQL Editor.

Login menggunakan email + password Supabase Auth, bukan password yang ditanam di JavaScript. Buat dua akun di Authentication → Users. Salin UUID masing-masing, lalu buat profil:
```sql
insert into public.profiles (id, username, display_name, role) values
('UUID-IAN', 'debugK.id', 'Ian', 'ian'),
('UUID-AZA', 'GembrotL.id', 'Aza', 'aza')
on conflict (id) do update set username=excluded.username, display_name=excluded.display_name, role=excluded.role;
```
Ganti UUID dengan UUID asli dari Supabase.

## Database schema + RLS

Jalankan SQL berikut:
```sql
create extension if not exists pgcrypto;

create table if not exists public.profiles (
 id uuid primary key references auth.users(id) on delete cascade,
 username text unique not null,
 display_name text not null,
 role text not null check(role in ('ian','aza')),
 created_at timestamptz not null default now()
);
create or replace function public.current_role() returns text
language sql stable security definer set search_path=public
as $$ select role from public.profiles where id=auth.uid() $$;
revoke all on function public.current_role() from public;
grant execute on function public.current_role() to authenticated;

create table if not exists public.letters (
 id uuid primary key default gen_random_uuid(),
 title text not null check(char_length(title) between 1 and 120),
 body text not null check(char_length(body) between 1 and 20000),
 is_published boolean not null default false,
 created_at timestamptz not null default now(),
 updated_at timestamptz not null default now()
);
create table if not exists public.incoming_letters (
 id uuid primary key default gen_random_uuid(),
 sender_id uuid not null references public.profiles(id) on delete restrict,
 subject text not null check(char_length(subject) between 1 and 100),
 body text not null check(char_length(body) between 1 and 10000),
 is_read boolean not null default false,
 created_at timestamptz not null default now()
);
create table if not exists public.memories (
 id uuid primary key default gen_random_uuid(), image_url text not null,
 caption text not null default '', memory_date date,
 sort_order integer not null default 0, created_at timestamptz not null default now()
);
create table if not exists public.songs (
 id uuid primary key default gen_random_uuid(), title text not null, artist text not null,
 cover_url text, audio_url text not null, sort_order integer not null default 0,
 created_at timestamptz not null default now()
);
create table if not exists public.reasons (
 id uuid primary key default gen_random_uuid(), title text not null, detail text not null,
 sort_order integer not null default 0, created_at timestamptz not null default now()
);
create table if not exists public.surprises (
 id uuid primary key default gen_random_uuid(), body text not null,
 is_active boolean not null default true, created_at timestamptz not null default now()
);
create table if not exists public.time_capsules (
 id uuid primary key default gen_random_uuid(), title text not null, body text not null,
 opens_at timestamptz not null, created_at timestamptz not null default now()
);

create index if not exists incoming_sender_idx on public.incoming_letters(sender_id,created_at desc);
create index if not exists letters_publish_idx on public.letters(is_published,created_at desc);
create index if not exists memories_sort_idx on public.memories(sort_order);
create index if not exists songs_sort_idx on public.songs(sort_order);
create index if not exists reasons_sort_idx on public.reasons(sort_order);
create index if not exists surprises_active_idx on public.surprises(is_active);
create index if not exists capsule_open_idx on public.time_capsules(opens_at);

alter table public.profiles enable row level security;
alter table public.letters enable row level security;
alter table public.incoming_letters enable row level security;
alter table public.memories enable row level security;
alter table public.songs enable row level security;
alter table public.reasons enable row level security;
alter table public.surprises enable row level security;
alter table public.time_capsules enable row level security;

create policy "profile own read" on public.profiles for select to authenticated using(id=auth.uid());

create policy "letters published or Ian" on public.letters for select to authenticated
using(is_published=true or public.current_role()='ian');
create policy "Ian manages letters" on public.letters for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');

create policy "Aza submits own incoming letter" on public.incoming_letters for insert to authenticated
with check(public.current_role()='aza' and sender_id=auth.uid());
create policy "Ian reads incoming letters" on public.incoming_letters for select to authenticated
using(public.current_role()='ian');
create policy "Ian updates incoming letters" on public.incoming_letters for update to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');
create policy "Ian deletes incoming letters" on public.incoming_letters for delete to authenticated
using(public.current_role()='ian');

create policy "authenticated read memories" on public.memories for select to authenticated using(true);
create policy "Ian manages memories" on public.memories for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');
create policy "authenticated read songs" on public.songs for select to authenticated using(true);
create policy "Ian manages songs" on public.songs for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');
create policy "authenticated read reasons" on public.reasons for select to authenticated using(true);
create policy "Ian manages reasons" on public.reasons for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');
create policy "active surprises or Ian" on public.surprises for select to authenticated
using(is_active=true or public.current_role()='ian');
create policy "Ian manages surprises" on public.surprises for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');

create policy "Ian manages capsules" on public.time_capsules for all to authenticated
using(public.current_role()='ian') with check(public.current_role()='ian');
create policy "Aza reads opened capsules" on public.time_capsules for select to authenticated
using(public.current_role()='aza' and now()>=opens_at);

grant select on public.profiles to authenticated;
grant select,insert,update,delete on public.letters to authenticated;
grant select,insert,update,delete on public.incoming_letters to authenticated;
grant select,insert,update,delete on public.memories,public.songs,public.reasons,public.surprises,public.time_capsules to authenticated;
```

PostgreSQL `now()` di policy time capsule memakai waktu server/database, bukan jam perangkat Aza. Aza tidak dapat membaca isi capsule sebelum `opens_at`.

## Menambahkan foto dan musik

Buat bucket di Supabase Storage, misalnya `memories` dan `music`. Untuk foto pribadi, gunakan private bucket + signed URLs; starter frontend ini menggunakan URL yang dapat dibuka browser, jadi bucket public lebih sederhana tetapi URL bisa diakses siapa pun yang memilikinya. Atur MIME type dan ukuran upload dengan hati-hati.

Tambahkan foto melalui Ian → Manage Memories, masukkan image URL, caption, tanggal, dan urutan. Tambahkan audio melalui Music Room. Siapkan file:
- `lagu1.mp3` — Panasea – rumah sakit
- `lagu2.mp3` — Kita Ke Sana – Hindia
- `lagu3.mp3` — Setengah Lima – sore
- `lagu4.mp3` — Kekal – Nadine Amizah

Masukkan URL audio masing-masing. Pastikan kamu memiliki izin yang diperlukan untuk mengunggah dan membagikan audio.

## Deploy GitHub Pages

1. Taruh `index.html` dan `README.md` di root repository.
2. Isi URL dan anon key Supabase pada `index.html`.
3. Commit dan push ke GitHub.
4. Repository → Settings → Pages → Deploy from branch → pilih branch utama dan `/ (root)`.
5. Di Supabase → Authentication → URL Configuration, masukkan URL GitHub Pages sebagai Site URL dan Redirect URL.

## Fitur frontend yang disiapkan

- Login Supabase Auth dan role profile.
- Navigasi serta halaman Ian dan Aza yang berbeda.
- Homepage Desember, timeline tanggal, surat utama dengan efek mengetik.
- Galeri polaroid/lightbox, playlist play/pause/next/previous/progress.
- Ten reasons, secret notes, mini challenge, write-back letter.
- Inbox Ian, penanda dibaca, polling notifikasi setiap 20 detik.
- CRUD dasar konten Ian dan editor time capsule.
- Time capsule dibatasi oleh RLS berbasis waktu database.

## Yang masih perlu disiapkan sebelum website live

- Isi kredensial project Supabase, buat akun, dan masukkan UUID ke tabel profiles.
- Jalankan SQL dan uji RLS dengan dua akun terpisah.
- Upload media, masukkan URL, dan tambahkan konten dari dashboard Ian.
- Notifikasi inbox saat ini polling 20 detik, belum push realtime.
- Upload file melalui Storage belum menjadi uploader langsung di UI; starter menerima URL file.
- Untuk produksi, aktifkan email verification, rate limiting/anti-spam, backup, dan policy Storage khusus. Jangan menganggap starter ini sudah diaudit keamanan.
