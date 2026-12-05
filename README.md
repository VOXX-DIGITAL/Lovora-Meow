<div align="center">
  <h1>LOVORA MEOW</h1>
  <h3>Interactive Surprise &amp; Digital Experience Studio</h3>
  <p>Designed &amp; Developed by <a href="https://github.com/VOXX-DIGITAL"><strong>VOXX DIGITAL</strong></a></p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0891B2?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Supabase-181818?style=for-the-badge&amp;logo=supabase&amp;logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Vercel" />
  <p><a href="https://lovorameowbysisirey.vercel.app"><img src="https://img.shields.io/badge/EXPLORE-LIVE_WEBSITE-EC4899?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Live website" /></a></p>
  <p><em>Turning personalized stories into memorable digital experiences.</em></p>
</div>

---

## Project Overview

Lovora Meow is a mobile-first digital experience builder for personalized celebrations, interactive greetings and shareable surprises. It combines animated storytelling with a visual editor and configurable cloud services.

## Key Features

- Multi-step experience editor with customizable themes and scene ordering.
- Animated cakes, balloons, wishes, envelopes, galleries and confetti.
- Personalized messages and user-provided media.
- Local draft management and interactive previews.
- Supabase account and publishing integrations.
- Optional AI-assisted writing and configurable checkout integrations.
- Seasonal templates, creator dashboard and owner scene settings.
- Touch-friendly controls and reduced-motion support.

## Technology Stack

<p align="center"><img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,supabase,vercel&amp;theme=dark" alt="Technology stack" /></p>

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Animation | Framer Motion |
| Backend and authentication | Supabase, server API handlers |
| Deployment | Vercel |

## Getting Started

Node.js 20+ and npm are recommended.

```bash
npm install
npm run dev
```

Production checks:

```bash
npm run typecheck
npm run build
npm run preview
```

## Live Deployment

[Visit Lovora Meow](https://lovorameowbysisirey.vercel.app)

## Configuration

Use `.env.example` as a starting point. Local drafts work in the browser; cloud publishing requires Supabase configuration and authentication. Apply the relevant migrations under `supabase/migrations/`. Consult `CHANGES.md` and `SETUP-PAYMENTS.md` for additional configuration. Keep service-role keys, payment secrets and AI API keys server-side and never commit private environment files.

## Architecture

| Directory | Responsibility |
| --- | --- |
| `src/` | Application UI and experience logic |
| `public/` | Static assets |
| `api/` | API entry points |
| `server/api-handlers/` | Server-side handlers |
| `supabase/` | Database configuration and migrations |
| `scripts/` | Development utilities |

## Privacy and deployment notes

Local drafts are device-specific and subject to browser storage limits. Published experiences may be accessible to anyone with their link. Only share media you have permission to publish. Cloud features and optional integrations depend on deployment configuration.

---

<div align="center">
  <img src="https://github.com/VOXX-DIGITAL.png" width="100" alt="VOXX DIGITAL logo" />
  <h2>VOXX DIGITAL</h2>
  <h3>BUILD · AUTOMATE · SCALE</h3>
  <p>Web Development · AI Integration · Automation · Digital Innovation</p>
  <a href="https://github.com/VOXX-DIGITAL"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub" /></a>
  <a href="https://voxx.site"><img src="https://img.shields.io/badge/Website-7C3AED?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Website" /></a>
  <a href="https://www.instagram.com/voxx_site/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&amp;logo=instagram&amp;logoColor=white" alt="Instagram" /></a>
  <a href="https://t.me/voxxsite"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&amp;logo=telegram&amp;logoColor=white" alt="Telegram" /></a>
  <p><strong>Beyond Code. Beyond Ordinary.</strong></p>
  <p>© 2026 VOXX DIGITAL</p>
</div>
