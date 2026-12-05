# Honggon Kim (GonyLand)

Solo full-stack, mobile, and AI systems builder based in South Korea.
I design, ship, and operate production web platforms, cross-platform mobile apps, and AI-assisted automation systems end-to-end — from architecture and database design to mobile store releases and self-hosted observability.

- **Web**: [gonyland.com](https://gonyland.com)
- **Threads**: [@gonyland](https://www.threads.com/@gonyland)
- **X**: [@Red_Gony](https://x.com/Red_Gony)

---

## Shipped Products & Live Services

### 1. [GonyLand Platform](https://gonyland.com)
Production multi-domain operations & customer platform powering field services, real estate valuation/listings, and startup grant guidance.
- **Live Services**: [GonyLand Home](https://gonyland.com) · [Field Ops & Quote](https://gonyland.com/order) · [Real Estate & Valuation](https://gonyland.com/realty) · [Startup Guide](https://gonyland.com/startup)
- **Architecture**: Next.js 15, TypeScript, PostgreSQL 18 (Row-Level Security), Drizzle ORM, Redis, Astro 6 + Cloudflare Pages/D1, 24/7 AI voice/quote workflow & automated scheduling.

### 2. Daba (다봐) — Cross-Platform Document & CAD Viewer
Mobile utility app for viewing and converting PDF, Office, HWP/HWPX, CAD, and image documents with built-in Text-to-Speech (TTS) reading and privacy-first zero-IP-log architecture.
- **Live Releases**: [Apple App Store](https://apps.apple.com/kr/app/id6826087611) · [Google Play Store](https://play.google.com/store/apps/details?id=kr.gonyland.daba)
- **Stack**: Flutter (iOS & Android), Python FastAPI, isolated document/CAD conversion containers, Cloudflare Tunnel.

### 3. MemoryTicker (메모리티커) — AI Voice Memo & Hybrid STT *(iOS TestFlight · Android Closed Beta)*
Always-ready voice memo app built for instant recall — combining on-device speech recognition with a hybrid local/cloud AI transcription pipeline, encrypted local storage, and privacy-hardened APIs.
- **Stack**: Flutter (iOS & Android), Python FastAPI, PostgreSQL 18, hybrid on-device + GPU STT workers.

### 4. AI Media Automation & Self-Hosted Infrastructure
- **AI Documentary Pipeline**: End-to-end automated research, multilingual subtitle/voice production, and publishing workflow ([YouTube — Layered History](https://www.youtube.com/channel/UCPkYSFaxHrME5HkEwhlWfZA)).
- **Self-Hosted Observability & Operations**: Automated synthetic read/write health probes, encrypted multi-tier backups, and AI agent development tooling.

---

## Core Tech Stack

- **Web & Backend**: TypeScript, Next.js, React, Astro, Node.js, Python (FastAPI), PostgreSQL 18, Drizzle ORM, Redis
- **Mobile**: Flutter, Dart, Swift/Kotlin platform channels, App Store & Google Play CI/CD
- **AI & Automation**: LLM agent workflows, real-time voice/STT pipelines, multilingual media automation
- **Infrastructure**: Linux (systemd, Caddy), Docker, Cloudflare (Pages, D1, R2, Tunnel), GCP
