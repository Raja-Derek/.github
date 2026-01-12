# Engineering Guidebook for IT LCC

Dokumen ini berisi panduan standar untuk developer di Lintas Cakra Cipta, meliputi workflow, coding standard, tools dan best practice yang wajib diikuti.

## Scope
Dokumen ini berlaku untuk:
- Backend Engineer
- Frontend Engineer
- Mobile Engineer
- DevOps / Infra Engineer

Jika terdapat aturan khusus per role, akan dijelaskan di bagian terpisah

## Engineering Principles
Dalam menyusun sebuah program, maka setidaknya harus mematuhi poin-poin berikut ini:
- Readability over cleverness
- Automate everything that repeats (reusability)
- Fail fast, recover faster
- Security is everyone's responsibility
- Code is a liability, not an asset

## Tech Stack
Saat menginisiasi sebuah projek maka diperlukan sebuah tools yang akan digunakan sebagai Framework agar pengerjaan lebih stabil, konsisten dan mudah dipahami. Alat-alat ini disebut dengan Tech Stack dan berikut merupakan alat-alat yang akan digunakan sepanjang pembuatan program.
- Backend : Node.js/Bun (Hono, Elysia, Express.js), Go (Native, Gin)
- Frontend : Nextjs, React
- Mobile : Flutter, Kotlin
- Database : PostgreSQL, Redis
- Infra : Kubernetes, Helm Chart
- CI/CD : Github Actions, Jenkins, ArgoCD

## Git Workflow
Berikut ini aturan-aturan untuk membuat branch dengan peruntukannya
- main/master - production
- dev/develop - staging
- feature/* - Branch pengembangan fitur
- fix/* - Branch fix non-urgent
- hotfix/* - Branch fix urgent

Untuk commit message haruslah mengikuti conventional commit [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/), minimum formatnya berbentuk seperti ini `<type>(optional scope): <description message>`. contohnya seperti :
- feat(api): implement user creation with IAM ✅
- fix: adjust configuration for nextjs ✅
- changing something ❌
- feat adjust user ❌

Untuk pola kerja ketika membuat fitur dan berkolaborasi dengan programmer lain, sebelum melakukan commit & push pastikan pull latest changes lalu ketika terjadi conflict maka stash terlebih dahulu , lalu pull dan pop stash. Conflict bersifat wajib untuk selesai dan gunakan `merge` dengan cara `git merge --no-ff <branch tujuan>`. 

Force push **HARAM HUKUMNYA!**


## Coding Style
### Backend (Node.js/Bun)
- Gunakan konsep OOP
- Tidak boleh menggunakan `any`
- Setiap response message haruslah berarti, tidak mengeluarkan Error yang general seperti "Error create user", tapi gunakan seperti "Email sudah digunakkan!", "Terjadi error saat sistem, mohon tunggu beberapa saat".
- Utamakan performance
- Pahami perbedaan setiap jenis loop, seperti for loop dan foreach, keduanya memiliki cara kerja yang berbeda di *behind the hood*
- Efisiensi Query dan Logic, pahami konsep reusability!

### Frontend (React/Nextjs)
- Setiap komponen yang bersifat global harus disimpan di komponen global
- Harus menggunakan Linter dan Formatter seperti eslint + prettier atau Biome sebagai Layer 0 proteksi error runtime.
- Setiap calling fetch harus terjadi di business logic terpisah, jika menggunakan nextjs maka implementasikan fetching di server-side (API atau Server Actions)
- Jika terdapat logic frontend yang cukup berat, maka jadikan custom hook ataupun utils function
- Web Insight Dev harus HIJAU
- Fetching harus optimal.
- Pahami cara render React (React Lifecycle)

## Code Review
Setelah melakukan pengembangan, wajib untuk meminta review kepada lead masing-masing dengan aturan seperti berikut
- Minimal 1 Approver
- Kode haruslah bisa dipertanggungjawabkan dan harus bisa dijelaskan.
- Fokus Review ke 
  - Logic
  - Efektifitas
  - Performance
  - Readability

## Environment
- Development
- Staging
- Production

Secret management untuk Staging dan Production menggunakan Infisical.

## CI/CD & Deployments
- Semua deployments harus melalui CI/CD (Github Actions dan ArgoCD)
- Deployments configuration terdapat di [lcc-deployments](https://github.com/Raja-Derek/lcc-deployments.git).
- Rollback harus tersedia

## Incident Handling
- Severity definition
- Escalation flow
- Postmortem wajib untuk incident besar

## Documentation
- API Documentation yang bisa digunakan sebagai HTTP Tester juga.
- README di setiap service/project.
