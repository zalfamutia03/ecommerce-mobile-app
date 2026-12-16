# Panduan Kontribusi & Definition of Done (DoD)

Proyek: Aplikasi E-Commerce Mobile (Proyek Semester)
Berlaku untuk **semua** task/backlog item dalam Sprint. Disepakati secara aklamasi oleh seluruh anggota kelompok pengembangan.

## Definition of Done (inti)

Sebuah item dinyatakan **Done** hanya jika semua poin berikut terpenuhi:

- [ ] Kode telah lolos **Cross-Team Peer Review** (minimal 1 Approve dari kelompok lain).
- [ ] Lolos **Static Code Analysis** (SonarQube/Linter) tanpa error kritikal atau security vulnerability.
- [ ] **Unit Test** dieksekusi dengan minimal **80% code coverage**.
- [ ] **Dokumentasi API** (Swagger/Postman) sudah di-update sesuai endpoint terbaru.
- [ ] Lolos **UAT internal** (skenario login & add-to-cart sukses dijalankan tanpa crash).
- [ ] Tidak ada **Technical Debt kategori Reckless** yang ditinggalkan di branch utama.

## Quality Checklist Sprint Ready (tambahan)

- [ ] Semua Acceptance Criteria story diverifikasi sukses.
- [ ] Latensi API < 500 ms pada beban 100 concurrent users.
- [ ] Tidak ada kredensial hardcoded.
- [ ] Technical Wiki sudah di-update.

## Aturan Pull Request & Code Review

1. **Batasi scope:** satu Pull Request 200–400 baris kode (tidak lebih).
2. **Delegasikan ke mesin:** format, spasi, dan gaya kode diurus linter/analisis statis.
3. **Fokus manusia:** logika bisnis, keamanan (mis. SQL Injection), maintainability, arsitektur.
4. **Feedback konstruktif:** kritik kode, bukan pembuatnya; hindari "LGTM" tanpa inspeksi mendalam.
5. Author menganotasi kode kompleks sebelum review dimulai.
6. Merge ke branch utama hanya setelah minimal 1 Approve dari kelompok lain.

## Standar Engineering

- Branching: GitFlow (main, develop, feature, release)
- Penamaan variabel: CamelCase
- Struktur database: penamaan tabel/kolom seragam; perubahan skema lewat migrasi

## Technical Debt

Utang teknis wajib dicatat di Technical Debt Log/backlog. Alokasikan 15–20% kapasitas Sprint untuk refactoring dan pelunasan.
