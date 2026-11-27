# ASA — Product Requirements Document

**Versi:** 0.1 (draft awal) · **Platform:** Windows Desktop · **Tipe:** Personal application (single user)
**Tagline:** Your Life, Your Progress. · **Filosofi:** Turn everyday activities into meaningful progress.

## 1. Visi

ASA adalah *personal life operating system*: satu aplikasi desktop yang membantu pengguna memahami, mengelola, dan meningkatkan
aktivitas sehari-hari. ASA menyatukan productivity management, activity tracking, developer intelligence, lifestyle management,
analytics, dan AI companion dengan pengalaman visual ala Japanese gaming interface / game launcher.

Positioning: *a personal operating system that helps you understand, manage, and improve your everyday life.*
ASA bukan sekadar todo list, habit tracker, time tracker, game launcher, atau chatbot — ASA menghubungkan semuanya.

### 1.1 Tujuan produk

1. Satu aplikasi untuk mengelola kehidupan personal.
2. Membangun kebiasaan produktif lewat gamifikasi.
3. Memahami aktivitas komputer secara otomatis.
4. Integrasi aktivitas coding GitHub dan GitLab.
5. Menjaga keseimbangan kerja, hiburan, dan istirahat.
6. Rekomendasi berbasis data aktual.
7. Pengalaman offline-first.
8. Mengurangi perpindahan antar aplikasi.

### 1.2 Prinsip produk

| Prinsip | Arti |
|---|---|
| Progress Over Perfection | Perkembangan kecil tetap berarti. |
| Understand Before Optimizing | Pahami kebiasaan user sebelum memberi rekomendasi. |
| Productivity Without Pressure | Gamifikasi tidak boleh jadi sumber stres. |
| Personal and Private | Data aktivitas di bawah kendali user. |
| Lightweight by Design | Nyaman di komputer 8 GB RAM. |

### 1.3 Metafora game → kehidupan nyata

| Game | ASA |
|---|---|
| Character | Personal Profile |
| Level / XP | Personal Level / Productivity XP |
| Main Quest | Important Tasks |
| Side Quest | Habits & small activities |
| Daily / Weekly Quest | Daily / Weekly Goals |
| Achievement | Personal Milestones |
| Statistics | Life Analytics |
| Inventory | Rewards & Customization |
| Companion | ASA AI Assistant |
| Game History | Activity Timeline |

## 2. Pengguna & use case

Tahap awal hanya satu pengguna (pemilik perangkat). Tidak ada social networking, leaderboard publik, atau kolaborasi multi-user.

Use case utama: mengelola tanggung jawab (internship, freelance, kuliah, organisasi, proyek pribadi) · memantau aktivitas komputer ·
meningkatkan produktivitas · developer tracking · lifestyle management · refleksi personal.

## 3. Modul (12)

Command Center · Task Management · Project Management · Gamification · Activity Monitor · Developer Intelligence ·
Habit Management · Health & Lifestyle · ASA AI Companion · Life Analytics · Knowledge Vault & Journal · Automation & Reminder.
Semua terhubung lewat satu personal data system (SQLite lokal).

### 3.1 Command Center (halaman utama)

Komponen: Welcome Header (sapaan morning/afternoon/evening, tanggal, cuaca opsional, level, notification center) ·
Daily Progress Card (daily XP, completed/active quests, progress, focus duration) · Main Quest (title, project, priority, deadline,
estimasi, XP) · Daily Quest · Active Projects (nama, kategori, progress bar, deadline, jumlah task aktif) · Activity Overview
(Development, Work, Gaming, Entertainment, Learning, Communication, Other) · Statistics (productive time, gaming time, focus sessions,
completed tasks, XP) · ASA Companion (pesan kontekstual).
Quick actions: Create Task, Create Project, Start Focus, Add Habit, Log Activity, Open AI Companion.

### 3.2 Task Management

- Properti: title, description, project, category, priority (Low/Medium/High/Critical), status, start date, due date,
  estimated & actual duration, XP reward, tags, subtasks.
- Status: Backlog, Todo, In Progress, Review, Completed, Cancelled.
- View: Kanban, List, Calendar, Timeline.
- Smart prioritization (opsional): deadline, priority, estimasi, dependencies, workload, waktu tersedia, pola produktivitas.
- Task templates untuk pekerjaan berulang (Backend Development, Bug Fixing, Code Review, Assignment, Meeting Preparation, Weekly Report).

### 3.3 Project Management

- Kategori: Internship, Freelance, Academic, Organization, Personal Development, Personal Project, Life Administration.
- Properti: name, description, category, status, priority, start date, target completion, progress, related tasks, milestones,
  estimated/actual hours.
- Detail page: overview, progress, task board, milestones, activity history, time tracking, notes, analytics.
- Milestone dapat memberi XP saat selesai.

### 3.4 Gamification

- **XP default (configurable):** Small task 10 · Medium 25 · Large 50 · Daily quest 30 · Habit 10 · Focus session 20 · Weekly goal 100 · Workout 20 · Daily reflection 10.
  XP hanya untuk hal yang benar-benar diselesaikan, bukan sekadar waktu di depan komputer.
- **Level & rank:** 1–5 Beginner · 6–10 Explorer · 11–20 Adventurer · 21–30 Strategist · 31–40 Specialist · 41–50 Master · 51+ Legendary.
  Level membuka kosmetik (avatar accessories, profile frames, themes, badges, effects).
- **Quest:** Main, Side, Daily, Weekly, Personal. Properti: name, description, type, related task, progress, target value,
  reward XP, start/expiration date, completion. Progress bisa otomatis dari task/habit/activity.
- **Achievement:** First Step, Getting Things Done (100 tasks), Deep Focus (10 focus sessions), Code Warrior (50 coding sessions),
  Project Finisher, Consistent (habit 7 hari), Balanced Life, Explorer (semua modul utama).
- **Streak:** Planning, Coding, Workout, Reading, Journaling. Mendukung Rest Day, Streak Freeze, Flexible Weekly Target.
- **Rewards:** kosmetik saja; tidak ada fitur penting yang dikunci.
- **Safety:** tanpa XP negatif, tanpa penurunan level, tanpa hukuman quest terlewat, tanpa reward overwork, istirahat dihargai,
  target dapat disesuaikan, tanpa leaderboard publik wajib.

### 3.5 Activity Monitor

- Background agent ringan mendeteksi aplikasi aktif. Data: application name, process name, category, start/end, duration,
  idle status, project terkait (opsional).
- Kategori: Development, Work, Gaming, Learning, Entertainment, Communication, Personal, Uncategorized (dapat diubah manual).
- Deteksi via process name + active window metadata. Idle detection: waktu idle tidak dihitung sebagai aktif.
- Gaming detection via process (Valorant, Minecraft, Steam games, dll). Gaming bukan aktivitas negatif; hanya insight terhadap target/jadwal.
- Activity timeline dengan koreksi manual. Exclusion list & pause tracking.

### 3.6 Developer Intelligence

- GitHub API: repositories, commits, PR, issues, branches, releases, contribution activity.
- GitLab API: projects, commits, MR, issues, pipelines, releases, repository activity.
- Dashboard: total commits, active repos, PR/MR, completed issues, coding sessions, weekly coding hours, repo activity.
- Coding session tracking: hubungkan app coding (VS Code, Zed, Terminal) dengan project directory (mis. folder `aesi-lms` → project AESI LMS); dapat dikoreksi.
- Insight contoh: "You spent 12 hours coding this week, mostly on AESI LMS."

### 3.7 Habit Management

Kategori: Productivity, Learning, Health, Personal Development, Lifestyle, Finance. Properti: name, description, category, frequency,
target, reminder, XP, current streak, completion history. Tampilan: daily checklist, weekly calendar, monthly heatmap,
completion %, streak history. Habit dapat memberi XP dan menyelesaikan quest terkait.

### 3.8 Health & Lifestyle

Sleep (manual: sleep time, wake time, duration, quality, notes) · Workout (walking, running, gym, cycling, home, other; durasi,
intensitas, tanggal, notes) · Meal (breakfast/lunch/dinner/snack; nama, waktu, notes) · Water (target & log harian) ·
Mood (Very Good…Very Bad) & Energy (High/Medium/Low) · Break management (saran istirahat berdasarkan durasi kerja).
Bukan kompetisi; **tanpa diagnosis atau saran medis**.

### 3.9 ASA AI Companion

- Kapabilitas: Ask, Plan, Analyze, Suggest, Remind, Reflect.
- Konteks (hanya data yang diizinkan): tasks, projects, schedule, activity, GitHub, GitLab, habits, health, historical analytics.
- Proaktif: too much work, gaming reminder, unfinished tasks, workout reminder, end-of-day review.
- Personality: friendly, supportive, intelligent, slightly playful, tegas bila perlu; tidak terlalu formal/antusias; tidak merendahkan atau membuat user merasa bersalah.
- Otonomi: hanya baca data diizinkan, analisis, rekomendasi, notifikasi, usul perubahan jadwal, bantu rencana.
  **Tidak boleh membuat perubahan penting tanpa persetujuan** (boleh menyarankan memindah task ke besok, tidak boleh mengubah deadline langsung).
- Offline fallback: rekomendasi task via aturan lokal, reminder tetap jalan, daily summary dan insight dari statistik lokal, chat eksternal dinonaktifkan sementara.

### 3.10 Life Analytics

Harian (productive hours, coding, gaming, focus, tasks, XP, habit, rest) · Mingguan (produktivitas, completion rate, project progress,
coding, gaming, habit & sleep consistency) · Bulanan (tren, distribusi waktu, project achievements, habit development, milestones).
Life Balance: Work, Academic, Development, Organization, Health, Personal — menunjukkan penggunaan waktu, bukan skor yang menghakimi.

### 3.11 Knowledge Vault & Journal

Notes, ideas, learning materials, technical references, project docs, reminders (dengan tags & kategori).
Daily Journal: accomplished, learned, went well, could be better, focus tomorrow. AI dapat merangkum dan menemukan pola.

### 3.12 Automation & Reminder

Jenis: task deadlines, scheduled activities, habit, workout, meal, water, break, sleep, project milestones.
Trigger kontekstual: kerja terlalu lama, gaming melewati batas, deadline mendekat, belum daily planning, perubahan issue GitHub setelah sync.
Notification Center (Tasks, AI Insights, Activity, Health, Achievements, Integrations) dengan pengaturan frekuensi, prioritas, jenis.

## 4. UI/UX

Lihat `docs/DESIGN_SYSTEM.md`. Layout: sidebar kiri (Command Center, Tasks, Projects, Activity, Developer, Quests, Habits, Health,
Analytics, Knowledge Vault, Settings; bawah: Quick Add, Focus Mode, User Profile) · area tengah halaman aktif · panel kanan
kontekstual (ASA Companion, Daily Quest, Upcoming Events, Achievement Notifications, Quick Status) yang dapat disembunyikan.
Halaman: Dashboard, Tasks, Projects, Activity, Developer, Quests, Habits, Health, Analytics, Knowledge Vault, Profile, Settings.

## 5. Privasi, keamanan, kepemilikan data

- Local-first. Tidak ada keylogging, perekaman password/pesan, atau screenshot otomatis. Application exclusion list, pause tracking.
- Hanya metadata: application name, process name, duration, category, project association.
- Kredensial GitHub/GitLab/AI di Windows Credential Manager; tidak pernah plain text di SQLite.
- User dapat melihat, mengubah, menghapus, mengekspor data, menonaktifkan tracking, dan mengatur koneksi eksternal.

## 6. Offline & sinkronisasi

Offline: task, project, quest, XP/level, achievement, habit, activity monitoring, analytics lokal, journal, reminder.
Online: sync GitHub/GitLab, external AI, cloud backup, integrasi opsional.
Offline → simpan lokal, tetap catat event, update XP, reminder lokal. Online → sync sesuai konfigurasi, konflik diselesaikan dengan aturan jelas,
status sync terlihat.

## 7. Non-functional requirements

| Area | Target |
|---|---|
| Resource | Berjalan nyaman di 8 GB RAM; idle RAM dan CPU agent diukur lewat profiling (angka target ditetapkan di Phase 1 — lihat Open Questions). |
| Startup | Dashboard interaktif cepat; lazy loading modul berat. |
| Reliability | Data tidak hilang saat crash/offline; event agent di-flush batch dengan jaminan durabilitas. |
| Privacy | Semua aturan §5 lolos `asa-privacy-review`. |
| Accessibility | Animasi dapat dikurangi (reduced motion); kontras teks memenuhi WCAG AA pada palet ASA. |

## 8. MVP

| Fitur | Prioritas |
|---|---|
| Desktop app foundation | Critical |
| Dashboard | Critical |
| Task management | Critical |
| Project management | Critical |
| Daily quest | Critical |
| XP & level | Critical |
| Achievement | Critical |
| Habit tracking | High |
| Focus timer | High |
| Activity monitoring + timeline | High |
| Local analytics | High |
| GitHub / GitLab integration | Medium |
| AI companion | Medium |
| Health tracking | Medium |

**Kriteria sukses MVP:** (1) task & project dapat dikelola; (2) quest dapat dibuat dan diselesaikan; (3) XP/level konsisten;
(4) habit dapat dicatat dan dianalisis; (5) activity monitor mendeteksi aplikasi aktif; (6) data tetap tersimpan saat offline;
(7) dashboard menampilkan statistik aktual; (8) resource tetap ringan.

## 9. Di luar cakupan (saat ini)

Multi-user/kolaborasi, leaderboard publik, local LLM yang selalu aktif, screenshot/keylogging, saran medis.
Ekspansi masa depan: Android companion, cloud sync, advanced AI, voice assistant, advanced automation.

## 10. Open questions

1. **Axum vs Tauri IPC** — lihat ADR-002 di `docs/DECISIONS.md`. Rekomendasi: Tauri commands sebagai antarmuka utama; Axum hanya bila ada kebutuhan HTTP lokal.
2. Target resource konkret (idle RAM, CPU agent) — tetapkan setelah baseline profiling Phase 1.
3. Provider & model AI default, dan data apa saja yang boleh dikirim ke API eksternal (perlu consent per kategori data).
4. Aturan resolusi konflik sync (last-write-wins per field vs per record) — tentukan sebelum Phase 8.
5. Kurva level (rumus XP per level) dan batas XP harian agar tidak mendorong overwork.
6. Daftar awal kategori aplikasi (mapping process → category) dan format aturan yang dapat diedit user.
