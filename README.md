<div align="center">

# LOVORA MEOW

### Interactive Surprise Studio

**Designed & Developed by VOXX DIGITAL**

<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" /> <img src="https://img.shields.io/badge/Supabase-181818?style=for-the-badge&logo=supabase" alt="Supabase" />

<a href="https://lovorameowbysisirey.vercel.app"><img src="https://img.shields.io/badge/EXPLORE-LIVE_DEMO-EC4899?style=for-the-badge&logo=vercel" alt="Live demo" /></a>

</div>

---

## Overview

Lovora Meow is a mobile-first digital experience builder for personalized celebrations, interactive greetings and shareable surprises. It combines animated storytelling with a visual editor and configurable cloud services.

## Features

- Multi-step experience editor with customizable themes and scene ordering.
- Animated cakes, balloons, wishes, envelopes, galleries and confetti.
- Personalized messages and user-provided media.
- Local draft management and interactive previews.
- Supabase account and publishing integrations.
- Optional AI-assisted writing and configurable checkout integrations.
- Seasonal templates, creator dashboard and owner scene settings.
- Touch-friendly controls and reduced-motion support.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Animation | Framer Motion |
| Backend and authentication | Supabase, server API handlers |
| Deployment | Vercel |

## Getting started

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

<img src="https://github.com/VOXX-DIGITAL.png" width="90" alt="VOXX DIGITAL" />

### VOXX DIGITAL

**BUILD · AUTOMATE · SCALE**

[GitHub](https://github.com/VOXX-DIGITAL) · [Website](https://voxx.site)

**Beyond Code. Beyond Ordinary.**

</div>
