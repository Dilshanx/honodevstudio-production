# HonoDevStudio

Production digital agency web platform built with **Next.js 15 (Turbopack)**, **React 19**, **TypeScript**, interactive WebGL visuals, and an end-to-end validated contact pipeline.

**Live Demo:** [honodevstudio-production.vercel.app](https://honodevstudio-production.vercel.app)

---

### Highlights
- **Interactive Visual Craft:** Features a real-time 3D WebGL globe (`cobe`), Lenis smooth scrolling, GSAP and Framer Motion animations, and Swiper showcases.
- **Validated Contact Pipeline:** End-to-end contact flow using React Hook Form + Zod schema validation backed by a Next.js API route (`src/app/api/contact/`) delivering transactional email via Resend.
- **SEO & Production Readiness:** Structured metadata, dynamic `robots.ts` and `sitemap.ts`, and modular sections (`Hero`, `ServicesSection`, `FeaturedWork`, `OurProcess`, `Testimonials`).

### Tech Stack
- **Framework:** Next.js 15, React 19, TypeScript 5
- **Animation & 3D:** Cobe, GSAP, Framer Motion, Lenis, Swiper
- **Forms, Validation & Email:** React Hook Form, Zod, Resend
- **Styling:** Tailwind CSS, Radix UI, Lucide React

### Getting Started
```bash
npm install
npm run dev
```

Configure `RESEND_API_KEY` in `.env.local` to enable the `/api/contact` email delivery route.
