# Joshua Miguel D. Llanillo

**IT Student · Frontend & AI Developer · Based in the Philippines**

## Hi there! 
I'm an Information Technology student at the Technological University of the Philippines – Manila, focused on building thoughtful, well-designed software at the intersection of frontend engineering and AI. I learn quickly and deeply — give me one concept and I'll extend it into several — and I'm committed to outgrowing the developer I was yesterday.

Currently most interested in **AI-integrated web applications**, where strong UX meets real engineering rigor.

---

## Education

**Bachelor of Science in Information Technology** — Technological University of the Philippines, Manila
*Expected Graduation: 2027*

- **DOST-SEI Scholar** (Department of Science and Technology – Science Education Institute)
- **Consistent Dean's List / President's List** every semester from 1st year through 3rd year
- Most recent: **President's List, 3rd Year 2nd Semester**
- Graduated Senior High School *with Honors*; sustained academic distinction from elementary onward

---

## Technical Skills

### Languages
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white)

- **Strong:** TypeScript, JavaScript
- **Comfortable:** Java, C++, C, Arduino
- **Learning:** Python, Kotlin

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat&logo=shadcnui&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)

### Backend & Databases
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)

### Tools & Platforms
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white)

### Focus Areas — Currently Deepening
- **AI Application Development** — LLM integration, prompt engineering, AI-powered features via Anthropic Claude APIs and Supabase Edge Functions
- **Application Security** — authentication patterns (OAuth, 2FA/TOTP), Row-Level Security, input sanitization, secure coding practices
- **Modern Deployment & DevOps** — serverless architecture, edge functions, CI/CD pipelines on Vercel
- **System Architecture** — scalable database design, API design, role-based access control

---

## Featured Projects

### TUP-Manila Unified Student Management System (USMS)
A full-stack web platform unifying electronic registration and student affairs for TUP Manila, with **AI-powered concern summarization** that helps faculty triage student issues in seconds instead of minutes.

**Stack:** Next.js 16 · TypeScript · Tailwind CSS v4 · shadcn/ui · Supabase (PostgreSQL, Auth, Edge Functions, Realtime) · Anthropic Claude · Zod · React Hook Form · TanStack Table · Recharts

**Highlights:**
- Integrated Claude (claude-sonnet-4) via Supabase Edge Functions to auto-summarize student concerns into 2–3 sentence briefs with assigned urgency levels and routing suggestions
- Implemented defense-in-depth security: Row-Level Security at the PostgreSQL layer, dual-layer Zod validation, DOMPurify sanitization, rate limiting, and server-side MIME checks
- Designed for **RA 10173 (Philippine Data Privacy Act)** compliance with consent gating, append-only audit logs, and data minimization
- Webhook-driven async AI pipeline so submissions feel instant while summarization runs in the background

🔗 [Repository](https://github.com/jjoshua-sek/tup-usms) · Live demo pending Vercel deployment

---

### 18 Kaps Sweet Creatures — Point-of-Sale System
A production-oriented POS web app for a coffee and pastry shop, covering checkout, inventory, employee shift management, sales reporting, and role-based access for admins and cashiers.

**Stack:** React 18 · Vite 6 · React Router 7 · Tailwind CSS 4 · shadcn/ui · Recharts · Supabase (PostgreSQL, Auth, RLS, Deno Edge Functions)

**Highlights:**
- Authored complex RLS policies in PostgreSQL so employees see only their own shifts and sales while admins see everything — and debugged a classic RLS infinite-recursion bug using a `SECURITY DEFINER` helper
- Used **denormalized snapshots** in `sale_items` so deleting or renaming a product never corrupts historical receipts
- Built a Deno Edge Function to handle privileged admin user creation, keeping the `service_role` key off the client
- Designed a transparent `username → username@18kaps.local` mapping so cashiers get a clean login UX without changing the auth provider
- Admin dashboard with daily sales charts, top-product analytics, sales-by-category breakdowns, and a full audit log

🔗 [Repository](https://github.com/jjoshua-sek/POS-18Kaps-SweetCreatures)

---

### Music Marketplace E-Commerce Platform
A full-stack music-themed marketplace where users can browse albums and instruments, manage carts, and place orders, with full admin tooling.

**Stack:** React (JavaScript) · React Router · Context API · Node.js · Express 5 · MySQL · Multer · Speakeasy + QRCode (TOTP-based 2FA)

**Highlights:**
- Implemented **two-factor authentication** via TOTP and QR code provisioning
- Designed a REST API with role-based access control separating admin and customer capabilities
- Built an admin dashboard with user management, product CRUD, and an audit log with usage statistics
- Handled product image uploads through Multer with proper file validation
- Managed cross-context state (Auth, Cart, Alerts) cleanly via React Context

🔗 [Repository](https://github.com/jjoshua-sek/Ecommerce_Project)

---

## Experience

**Software Development Intern** — OnePlus Solutions
*Current · ~3-month internship*

**UI/UX Hawk-A-Thon** — Technological University of the Philippines, Manila
Participant in the university's UI/UX hackathon, collaborating on rapid design and prototyping under time constraints.

**DOST-SEI Scholar Club of TUP-M** — Active member of the scholar community at TUP Manila.

---

## Achievements

- **DOST-SEI Scholarship Recipient** — competitive merit-based scholarship from the Philippine Department of Science and Technology
- **President's List & Dean's List** — sustained academic excellence every semester from 1st to 3rd year college
- **With Honors** — Senior High School graduate; consistent honors recipient from elementary through senior high

---

## Let's Connect

I'm open to internship and entry-level opportunities in frontend development, full-stack engineering, and AI-integrated applications.

- 📧 **Email:** [joshuallanillo10@gmail.com](mailto:joshuallanillo10@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/joshua-llanillo](https://www.linkedin.com/in/joshua-llanillo-b74496386/)
- 🐙 **GitHub:** [github.com/jjoshua-sek](https://github.com/jjoshua-sek)
- 📍 **Location:** Biñan City, Philippines
