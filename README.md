# Dharmadhatu (法界聖殿) — Master UI/UX & 3D Frontend Design Kit

> **For AI Agents & Designers (Open Design / Cursor / Lovable / v0 / Claude / Antigravity)**:
> Read this `README.md` first, then follow the exact reading order below. Every visual asset, design token, 66-station spatial spec, 22-amulet spec, and live backend API contract is in this repo.

---

## Agent Reading Order (Start Here)

1. **[`OPEN_DESIGN_KIT_AND_PROMPT.md`](./OPEN_DESIGN_KIT_AND_PROMPT.md)** — Visual design language (*Black Myth: Wukong*–grade Cinematic Mythic Realism + Fo Guang Shan liturgy), color/typography tokens (Obsidian Lacquer `#0d0c0b` & Antique Spun Gold `#d8b262`, **strictly no neon/purple-on-dark SaaS tropes**), and core screen layout rules.
2. **[`22_REALM_STATIONS_AND_FRONTEND_GUIDE.md`](./22_REALM_STATIONS_AND_FRONTEND_GUIDE.md)** — Complete engineering & UX specification:
   - Production stack (**Supabase Hybrid Auth/Postgres/Storage** + **Node/TS WebSocket Shard** + **Stripe Core Global**)
   - **Login → Date of Birth → "Where to Pray Most" 22-Realm Affinity Dashboard**
   - **All 66 Bespoke Sacred Stations** (`22 Realms × 3 Stations` with exact `stationId`, `cameraPos`, `lookAt`, `gestureType`, shader FX, and audio cues)
   - **All 22 Post-Ritual Printable Blessing Amulets** (gold-foil slips, omamori, ofuda, medallions + SVG/PDF print endpoints)
   - **Full REST & WebSocket API Contract** connecting directly to [`deusplusultra/dharmadhatu-backend`](https://github.com/deusplusultra/dharmadhatu-backend)
3. **Visual Reference Mockups (`ui-screens/` — 7 Screens)**:
   - `ui-screens/01_sanctuary_hud_ceremony.jpg` — Main 3D Sanctuary HUD & Regional Ceremony overlay
   - `ui-screens/02_lotus_mandala_atlas.jpg` — 22-Realm Lotus Mandala Atlas & intention filters
   - `ui-screens/03_offering_and_subscription.jpg` — Named Offering Shrine & Perpetual Merit Pass ($9.99 / $24.99 / $108)
   - `ui-screens/04_deity_voice_communion.jpg` — Scripture-Grounded Deity Voice Communion modal (zero upsells)
   - `ui-screens/05_merit_book_festivals.jpg` — Personal Merit Book, Relic Vault & 9 Annual Grand Festivals
   - `ui-screens/06_birth_mandala_reading.jpg` — Date of Birth → Natal Guardian & "Where to Pray Most" Dashboard
   - `ui-screens/07_three_station_ritual_switcher.jpg` — Right-edge 3-Station Waypoint Rail + Free Walk toggle + Bespoke Deity Ritual Card
4. **3D Environment Concept Plates (`3d-realms/` — All 22 Launch Realms)**:
   - `3d-realms/00_four_heavenly_kings_entrance_gate.jpg` through `3d-realms/21_eighteen_arhats_cloister.jpg`

---

## Companion Production Backend Repo (Live on Fly.io + Supabase)

- **Live Production API**: `https://dharmadhatu-backend.fly.dev` (Health: `https://dharmadhatu-backend.fly.dev/api/health`)
- **Live WebSocket Ceremony Shard**: `wss://dharmadhatu-backend.fly.dev/ws/sanctuary?realm=shakyamuni&tz=UTC`
- **GitHub**: [`deusplusultra/dharmadhatu-backend`](https://github.com/deusplusultra/dharmadhatu-backend)
- **Quick Local Run** (zero external keys needed — auto-runs in local SQLite + dev Stripe simulation):
  ```bash
  git clone https://github.com/deusplusultra/dharmadhatu-backend.git
  cd dharmadhatu-backend
  npm install && npm run build && npm run start
  # REST API: http://localhost:4000/api/health
  # WebSocket: ws://localhost:4000/ws/sanctuary?realm=shakyamuni&tz=UTC
  ```
- **Production Deployment**: Apply `supabase/migrations/001_dharmadhatu_init.sql` to Supabase, copy `.env.example` → `.env` with Supabase/Stripe/Gemini/ElevenLabs keys, and deploy the Node server to Railway or Fly.io.

---

## Core UX Rules (Do Not Violate)

- **Aesthetic**: Obsidian-lacquer translucency (`rgba(15, 13, 11, 0.78)`), hairline antique gold borders (`#d8b262`), serif display typography (`Cinzel` / `Noto Serif TC`), calm breathing motion. Never use generic SaaS cards, bright purple gradients, or noisy social feeds.
- **Spiritual Integrity**: Zero commercial upsells inside Deity Scripture Communion. No public text chat clutter inside 3D temples (use silent posture presence, bell resonance, and Mudita Rejoice arcs only).
- **Frictionless Onboarding**: Guest Pilgrims can enter their Date of Birth, see their `#1` Home Sanctuary ("Pray Here Most"), walk all 22 realms, perform any of the 66 bespoke rituals, and receive a printable Blessing Amulet immediately—prompting 1-click Supabase sign-in only to permanently save their Relic Vault or make an offering.
