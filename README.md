<h1 align="center">Muhammad Uzair Abbasi</h1>
<p align="center"><b>Full-Stack Developer</b> · TypeScript · React / Next.js · Node.js / NestJS · PostgreSQL</p>

<p align="center">
  <a href="mailto:muhammaduzair25k@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/muhammad-uzair-abbasi-00054523a">LinkedIn</a> ·
  <a href="https://github.com/MuhammadUzairAbbasi?tab=repositories">All projects</a>
</p>

---

I build full-stack web products end to end — from multi-tenant backends and background job systems to the dashboards people use every day. CS graduate from **FAST-NUCES Karachi**, currently a Full-Stack Developer at **MarkyTech**, previously interned at **Folio3** and **DevelopersHub Corporation**.

**Currently:** building a WhatsApp messaging gateway that lets schools on a school-management SaaS message parents from their own number.

---

## Featured projects

### WhatsApp QR Gateway · [Code](https://github.com/MuhammadUzairAbbasi/whatsapp-gateway)
Multi-tenant service that lets each school link its own WhatsApp number by scanning a QR code, then sends messages through a REST API — no paid WhatsApp Business API.
- Encrypted (AES-256-GCM) sessions in Postgres that survive restarts; per-school BullMQ queues with rate limiting and a daily cap to avoid bans
- Duplicate-safe sending, signed webhooks with event replay, and a watchdog that self-heals drifted state
- 56 automated tests (unit + integration on real Postgres/Redis), Dockerized

`TypeScript` `Fastify` `Baileys` `Prisma` `PostgreSQL` `Redis` `BullMQ` `Docker` `Vitest`

### School Management SaaS (co-built) · [Code](https://github.com/k235511-collab/SMS)
Multi-tenant school platform: students, attendance, exams, timetable, finance and parent communication across multiple campuses.
- Built the WhatsApp integration: QR linking flow in the UI, bulk sending, signed webhook receiver and delivery tracking (Queued → Sent → Delivered → Read)
- Found and fixed a tenant-isolation bug that silently blocked the nightly fee/overdue jobs

`Next.js 15` `NestJS` `Prisma` `PostgreSQL` `Tailwind` `shadcn/ui`

### Chatty — Real-Time Chat · [Code](https://github.com/MuhammadUzairAbbasi/Chatty-App) · [Live](https://webchat-app-mauve.vercel.app)
Real-time messaging with online presence, image sharing and profiles.

`React` `TypeScript` `Node.js` `Socket.IO` `MongoDB` `JWT` `Cloudinary`

### E-Learning Platform — Folio3 internship · [Code](https://github.com/MuhammadUzairAbbasi/E-Learning-Platform) · [Live](https://e-learning-platform-green.vercel.app)
LMS with course creation, lecture uploads, enrollments, email notifications and an admin dashboard.

`React` `Node.js` `Express` `MongoDB` `Cloudinary` `Stripe`

### E-Commerce Store · [Code](https://github.com/MuhammadUzairAbbasi/ecommerce-fullstack-design.) · [Live](https://ecommerce-fullstack-frontend-gamma.vercel.app)
Storefront built from a Figma design: product listing with filters, product details, cart, auth and an admin dashboard.

`React` `Node.js` `MongoDB` `Zustand` `JWT`

### Admin Inventory & Orders Dashboard · [Code](https://github.com/MuhammadUzairAbbasi/Admin-Inventory-System) · [Live](https://admin-inventory-system.vercel.app)
Technical assessment: inventory, orders and sales dashboard with image uploads and validation.

`React` `Node.js` `Express` `MongoDB` `Cloudinary`

### More
- **[Career Recommendation System](https://github.com/MuhammadUzairAbbasi/Career-Recommendation-System)** — suggests career paths and learning roadmaps from a user's skills (React, Node.js, Python, Gemini API)
- **Lung Cancer Detection (Final Year Project)** — CNN and Vision Transformer models for detecting lung cancer in CT scans
- **Xademy** — academic LMS with media delivery and progress tracking (database course project)

---

## Tech

- **Frontend:** React · Next.js · TypeScript · Tailwind CSS · shadcn/ui · Zustand · Redux Toolkit · React Native / Expo
- **Backend:** Node.js · NestJS · Express · Fastify · REST · Socket.IO · JWT · BullMQ
- **Data:** PostgreSQL · Prisma · MongoDB · Redis
- **Tools & cloud:** Docker · Git · Vercel · Railway · Cloudinary · Postman
- **Also:** Python · C++ · SQL
