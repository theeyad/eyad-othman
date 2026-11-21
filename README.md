# Eyad Othman | Personal Portfolio & Full-Stack Application

[![Next.js](https://img.shields.io/badge/Next.js-16.4-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.0-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![next-intl](https://img.shields.io/badge/i18n-next--intl-5C5C5C)](https://next-intl.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Auth-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![GSAP](https://img.shields.io/badge/Motion-GSAP-88CE02?logo=greensock&logoColor=white)](https://gsap.com/)

A modern, high-performance personal portfolio and full-stack application built with **Next.js 16 (App Router & Turbopack)**, **React 19**, **Tailwind CSS v4**, **next-intl**, and **Supabase (PostgreSQL & SSR Auth)**. Designed with bilingual internationalization (English & Arabic with natural RTL/LTR switching), high-impact editorial typography, accessible interactions, and custom administrative management.

Live Website: [https://eyad-othman.vercel.app](https://eyad-othman.vercel.app)

---

## Key Highlights

- **Bilingual i18n & Natural RTL/LTR Architecture**: Full internationalization powered by `next-intl` with dedicated locale paths (`/en`, `/ar`), strict CSS logical properties (`ms-`, `me-`, `start-`, `end-`), and bilingual typography (`Bebas Neue` + `Manrope` for English, `Cairo` for Arabic).
- **Dynamic Content & Custom Admin Dashboard**: Backed by Supabase PostgreSQL for dynamic project showcases, work experience timelines, and media management. Protected via Next.js Edge proxy middleware (`proxy.ts`) with cryptographic session checks.
- **Instant Telegram Contact Channel**: Interactive contact form with React Hook Form and Zod validation connected to Telegram Bot API for real-time mobile push notifications.
- **Accessible & High-Performance UI (WCAG 2.1 AA)**: Engineered with zero shadows and zero `cursor-pointer` (using `cursor-default`), keyboard-focusable headings, ARIA live region error alerts, single-recitation marquee loops, and mobile auto-zoom prevention (16px input thresholds).
- **Advanced SEO & Google Search Console Integration**: Fully indexed with dynamic multilingual `sitemap.ts`, crawler directives (`robots.ts`), localized OpenGraph & Twitter cards, and 48x48px Google-compliant favicon standards.

---

## Technical Challenges & Solutions

### 1. FOUC Elimination & Instant Theme Synchronization

- **The Problem:** In SSR and SSG architectures, the initial HTML shell is rendered on the server before client-side JavaScript executes. When a user selects Dark Mode, that preference is stored in `localStorage` on the client. Using client-side mounting hooks (`useEffect` or `useState`) to read storage and toggle dark mode classes causes an unsightly **Flash of Unstyled Content (FOUC)**—the browser paints a white screen for a split second before snapping to dark. Furthermore, mismatches between server-rendered class attributes and client DOM can trigger React hydration warnings.
- **The Solution:** Injected a blocking, synchronous script directly into the document `<head>` via `dangerouslySetInnerHTML`:
  ```html
  <head>
    <script
      dangerouslySetInnerHTML={{
        __html: `try{var t=localStorage.getItem('theme');if(t==='dark'){document.documentElement.classList.add('dark')}}catch(e){}`,
      }}
    />
  </head>
  ```
  Because scripts in the `<head>` execute synchronously before the browser parses the `<body>` or paints any pixels, the `'dark'` class is appended to `document.documentElement` before the first paint occurs. This guarantees a 100% flicker-free theme initialization on cold loads and hard refreshes without triggering React hydration mismatches.

---

## Project Structure

```
eyad-othman/
├── messages/               # Bilingual JSON translation dictionaries (en.json, ar.json)
├── public/                 # Static assets, 48x48 favicons, CV PDF, and webmanifest
├── src/
│   ├── app/
│   │   ├── [locale]/       # Localized route tree (/en and /ar)
│   │   │   ├── admin/      # Protected Admin Dashboard & Management Pages
│   │   │   ├── auth/login/ # Admin Authentication page
│   │   │   ├── contact/    # Contact page with Telegram bot push integration
│   │   │   ├── projects/   # Projects showcase and dynamic project detail views
│   │   │   ├── layout.tsx  # Root localized layout shell (HTML dir, metadata, fonts)
│   │   │   ├── page.tsx    # Dynamic Home Page
│   │   │   └── error.tsx   # Global localized error boundary
│   │   ├── globals.css     # Tailwind CSS v4 setup and design token variables
│   │   ├── robots.ts       # Search engine crawler policies
│   │   └── sitemap.ts      # Dynamic XML sitemap generator
│   ├── components/         # Modular presentation and interactive components
│   │   ├── admin/          # Admin CRUD forms (project, experience, profile)
│   │   ├── contact/        # Contact form and contact info card
│   │   ├── projects/       # Project filtering and pagination components
│   │   └── ui/             # Design system primitives (Toast, Dialog, Inputs, Buttons)
│   ├── hooks/              # Custom React hooks (useToast, useIsMobile)
│   ├── i18n/               # next-intl configuration, routing, and navigation wrappers
│   ├── lib/                # Database queries, Supabase clients, Zod schemas, utilities
│   └── proxy.ts            # Next.js Edge proxy middleware (RBAC session validation & i18n routing)
├── next.config.ts          # Next.js configuration
├── package.json
└── tsconfig.json
```

---

## Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js**: `v20.0.0` or higher
- **npm** or **pnpm**
- **Supabase Project** (Database & Storage buckets: `profile_media`, `project_media`)

### Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/theeyad/eyad-othman.git
   cd eyad-othman
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure Environment Variables**

   Create a `.env.local` file in the root directory:

   ```env
   # Supabase Project Configuration
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
   SUPABASE_SECRET_KEY=your_service_role_key

   # Admin Email Restriction (Only this email will be authorized to access /admin)
   ADMIN_EMAIL=your_admin_email@example.com

   # Telegram Bot (Contact notifications)
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   TELEGRAM_CHAT_ID=your_telegram_chat_id

   # Site URL
   NEXT_PUBLIC_SITE_URL=http://localhost:3000

   # Google Search Console Verification
   GOOGLE_SITE_VERIFICATION=your_google_verification_token
   ```

4. **Launch the development server**

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) to view the application.

---

## Available Scripts

In the project directory, you can run:

| Command         | Description                                                                        |
| :-------------- | :--------------------------------------------------------------------------------- |
| `npm run dev`   | Starts the Next.js Turbopack development server with Hot Module Replacement (HMR). |
| `npm run build` | Builds the optimized production bundle across all static and dynamic routes.       |
| `npm run start` | Starts the Next.js production server.                                              |
| `npm run lint`  | Runs Next.js ESLint checks across the codebase.                                    |
