# Dharmadhatu — Open Design Frontend Kit & Backend API Contract

> [!TIP]
> **How to use this kit in Open Design**
> 1. Save or drag the **5 UI Screen Mockups** (Carousel 1) and **4 3D Realm Plates** (Carousel 2) below directly into Open Design as visual references.
> 2. Copy and paste the **Master Open Design Prompt** in Section 2 verbatim.
> 3. Wire the generated frontend to the live **Dharmadhatu Backend API & WebSocket Shard** (Section 3) built in `/home/antigravity/dharmadhatu-backend`.

---

## 1. Visual Design Reference Screens (Upload These to Open Design)

### A. Core UI Screen Mockups (5 Screens)
````carousel
![Screen 1 — Main 3D Sanctuary Viewport HUD & Live Regional Ceremony Sutra Stage](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/ui_sanctuary_hud_ceremony_1796543859507.jpg)
<!-- slide -->
![Screen 2 — Dual-Ring 13-Realm Sacred Lotus-Mandala Atlas Navigation Overlay](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/lotus_mandala_atlas_ui_1796184073431.jpg)
<!-- slide -->
![Screen 3 — Named Offerings & Fo Guang Perpetual Merit Pass Subscription Modal](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/ui_offering_and_subscription_1796543863247.jpg)
<!-- slide -->
![Screen 4 — Scripture-Grounded Deity Altar Audience & Voice Communion Overlay](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/ui_deity_voice_communion_1796543866923.jpg)
<!-- slide -->
![Screen 5 — My Merit Book (功德簿), Real-World Dana Impact & Grand Festival Calendar](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/ui_merit_book_festivals_1796543865774.jpg)
````

### B. 3D Impossible Nature-Architecture Backdrop Plates (4 Flagship Realms)
````carousel
![Realm 01 — Shakyamuni Buddha: Celestial Bodhi-Crown & Eight Waterfall Pagodas](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/bodhi_crown_sanctuary_1796183965894.jpg)
<!-- slide -->
![Realm 02 — Thousand-Armed Guanyin: Mount Potalaka Ocean-Mirror Cliffs](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/guanyin_ocean_mirror_1796183966157.jpg)
<!-- slide -->
![Realm 03 — Medicine Buddha: Vaidurya Lapis-Lazuli Waterfall Rainforest](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/medicine_buddha_lapis_1796184032285.jpg)
<!-- slide -->
![Realm 10 — Acala (Fudō Myōō): Volcanic Obsidian & Sacred Goma Fire Gorge](/home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/63259be9-4ee8-4c51-87e0-c0b87e1d7d8e/acala_fire_gorge_1796183973493.jpg)
````

---

## 2. Copy-Paste Master Prompt for Open Design

Copy the entire block below and paste it into **Open Design** along with the 5 UI mockups above:

```text
Design a museum-grade, serene web application UI for "Dharmadhatu" — a global 3D Digital Buddhist Sanctuary inspired by Fo Guang Shan's Humanistic Buddhism and Black Myth: Wukong–grade mythic realism.

VISUAL AESTHETIC & DESIGN SYSTEM:
- Palette: Deep warm obsidian lacquer (#100E0C at 78% opacity with 22px backdrop blur), subtle tactile surface grain, antique spun-gold hairlines (rgba(217, 174, 95, 0.24)), warm parchment ivory text (#F2ECE1), secondary mist text (#C9C0B0), and subtle jade (#4DB89E) accents for guided meditation.
- Strictly NO neon glow, NO purple-on-dark SaaS clichés, NO cluttered bento dashboards, and NO chat boxes inside shrines. Every pixel must feel reverent, calm, and architectural.
- Typography: Cormorant Garamond + Noto Serif TC for deity titles, Chinese sanctuary names, and sutra calligraphy; Plus Jakarta Sans for clean UI controls and telemetry.

DESIGN THESE 5 INTERCONNECTED SCREENS (DESKTOP 1440px + MOBILE 390px RESPONSIVE):

1. MAIN 3D SANCTUARY VIEWPORT HUD & LIVE CEREMONY STAGE
- Full-bleed 3D canvas backdrop (Shakyamuni Bodhi-Crown sanctuary over mirror water with floating golden lotus lamps).
- Top-left frosted obsidian-lacquer identity card: "REALM 01 OF 13 · AWAKENING", serif title "Shakyamuni Buddha", subtitle "本師釋迦牟尼佛 · Celestial Bodhi-Crown", live telemetry ("418 Practicing in Region · 42 Enshrined Lamps").
- Top-center slim regional ceremony pill: auto-detected timezone ("19:00 Local · Evening Pure Land Service") + "Join Ceremony Now" antique-gold CTA.
- Top-right minimal action pills: "13-Realm Mandala Atlas", "My Merit Book (功德簿)", and Sound toggle.
- Bottom-center floating Live Ceremony Sutra Stage (visible during ceremonies): current ritual phase (Phases I–VI), large golden Chinese/Sanskrit sutra verse, phonetic chanting guide, and italic English translation.
- Bottom-edge floating pill Ritual Dock with refined thin-line gold icons: Prostrate (頂禮), Circumambulate (繞佛), Sit Lotus (靜坐), Strike Bell (鳴鐘), Offer Lamp (獻燈), and Commune with Deity.
- Subtle floating 3D Lamp Inspector popover when clicking any glowing lotus lamp in the water, showing patron display name, traditional blessing category, and a non-verbal "Rejoice · 隨喜讚嘆" button that brightens the lamp.

2. SACRED 13-REALM LOTUS-MANDALA ATLAS OVERLAY
- Full-screen dark frosted modal triggered from the top bar, dissolving smoothly through golden clouds when switching worlds.
- Left pane: Interactive Dual-Ring 13-Node Golden Geometric Lotus Mandala (Center Heart: Shakyamuni; Inner Ring of 6: Guanyin, Medicine Buddha, Amitabha, Manjushri, Ksitigarbha, Samantabhadra; Outer Ring of 6: Tara, Maitreya & Guardians, Acala Fire Gorge, Guru Rinpoche, Vairocana, Theravada Forest).
- Intention filter chips above the mandala: All, Awakening, Compassion, Healing, Peace, Wisdom, Remembrance, Obstacle-Clearing.
- Right pane: Selected realm's concept image banner, architectural lore, live regional practitioner count, signature ritual offering, daily liturgy title, and "Dissolve into Sanctuary" primary gold CTA.

3. NAMED OFFERING & PERPETUAL MERIT REGISTRY MODAL (光明燈與功德登記)
- Two pill tabs: "Sanctuary Ritual Item" (Single Ceremony $4–$6 vs 30-Day Persistent Shrine $20–$32) and "All-Ceremony Monthly Pass".
- Monthly Pass tab displays 3 balanced side-by-side luxury tier cards:
  • Lotus Pass ($9.99/mo): 1 Living Name in all 3 Daily Ceremonies + 1 Persistent 3D Lamp + Extended Voice Communion.
  • Family Mandala ($24.99/mo, highlighted with warm antique-gold border): Up to 6 Living + 4 Ancestor Names + 3 Persistent Lamps + All 6 Monthly Lunar Holy Days.
  • Dharma Pillar ($108/mo): Up to 12 Names + Inner-Altar (內壇) in 8 Annual Grand Festivals + 5 Giftable Lamps/mo.
- Form fields: AI-moderated Inscribed Display Name(s), Traditional Blessing Plaque Category dropdown, and a lock-badged Private Heart Wish textarea ("Held strictly between you and the Buddha").
- Footer: Transparent "12.5% Real-World Dana Humanitarian Pledge" trust badge, "Gift-a-Blessing Link" button, and antique-gold primary submit button.

4. SCRIPTURE-GROUNDED DEITY ALTAR AUDIENCE & VOICE COMMUNION
- Centered obsidian-lacquer filigree card floating over a softly blurred crystal Guanyin waterfall sanctuary.
- Top-right pill: "Continuity Memory: 3 Vows · Wipe Memory".
- Centerpiece: Delicate concentric spun-gold voice resonance orb pulsing gently as the Deity speaks.
- Poetic serif Dharma reflection grounded strictly in canonical scripture, followed by a soft jade-tinted "60s Guided Breath & Mantra" card and a collapsible "Canonical Source: CBETA T0262 Universal Gate Chapter" citation scroll.
- Bottom bar: Microphone voice-input toggle and "Bow in Gratitude · 禮謝" button.

5. MY MERIT BOOK (功德簿) & ANNUAL GRAND FESTIVAL CALENDAR
- Top 3 summary cards: Perpetual Registry Tier, Active 3D Lamps & Ceremonies Attended, and Real-World Dana Humanitarian Impact ($ USD).
- Left column: List of user's enshrined lamps across realms with Patron Name, Deity Sanctuary, Rejoiced count, and "Visit 3D Lamp" jump button.
- Right column: 8 Fo Guang–inspired Annual Grand Dharma Festivals (Lunar New Year Thousand Buddhas, Guanyin Great Compassion Repentance, Monthly 28th Acala Goma Fire Rite, Qingming, Vesak, Ullambana, Medicine Buddha Birthday, and Autumn Water & Land Universal Service).
```

---

## 3. Live Backend API & WebSocket Contract (`/home/antigravity/dharmadhatu-backend`)

Your Open Design frontend connects directly to these endpoints (default `http://localhost:4000`, CORS enabled):

| Method & Endpoint | Purpose |
| :--- | :--- |
| `GET /api/health` | Service status, realm count (`13`), and Dana pledge rate (`12.5%`). |
| `GET /api/realms?intention=Healing` | Full 13-Realm World Bible metadata, palettes, sutras, and offerings. |
| `GET /api/realms/:id` | Single realm details + active 3D enshrined offerings (`x_pos`, `z_pos`, `rejoice_count`). |
| `GET /api/festivals` | 8 Annual Grand Dharma Festivals + 3 Perpetual Merit Subscription plans. |
| `GET /api/ceremonies/schedule?tz=Asia/Taipei` | Local sun-cycle daily ceremony schedule (06:30, 12:00, 19:00, 21:30) & deterministic 6-phase clock. |
| `GET /api/ceremonies/:realmId/sky-scroll` | Deduplicated list of subscribed + lamp-inscribed names for Phase VI Sky-Scroll Dedication of Merit. |
| `POST /api/offerings` | Enshrines a named lamp/Gomagi stick (AI etiquette check, AES-256 encrypted private wish, 12.5% Dana ledger entry, live WS broadcast). |
| `POST /api/offerings/:id/rejoice` | Increments `隨喜讚嘆` rejoice count and broadcasts golden light-arc over WebSocket. |
| `GET /api/gifts/:token` | Resolves a **Gift-a-Blessing** share URL to drop the recipient straight in front of their lamp. |
| `POST /api/subscriptions` | Activates `lotus_individual`, `mandala_family`, or `dharma_pillar` and enrolls up to 12 names in all daily ceremonies. |
| `GET /api/merit-book/:userId` | Returns user's subscription tier, enshrined lamps, personal Dana total, and continuity memory count. |
| `GET /api/dana/ledger` | Public transparent Real-World Dana humanitarian impact ledger. |
| `POST /api/deities/:realmId/commune` | 13-namespace canonical Scripture RAG communion, crisis safety guardrail, and encrypted continuity memory. |
| `DELETE /api/deities/memory/:userId` | Sovereign one-click wipe of all encrypted continuity memory for that user. |
| `WS /ws/sanctuary?realm=shakyamuni&tz=UTC&userId=...` | Real-time Sangha silhouettes (`posture_update`), `bell_strike`, `rejoice_lamp`, `offering_enshrined`, and 10s `ceremony_tick` sync. |
