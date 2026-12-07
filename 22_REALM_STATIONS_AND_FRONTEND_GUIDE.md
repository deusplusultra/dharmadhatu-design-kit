# Dharmadhatu (法界聖殿) — Full-Stack Infrastructure, 66-Station Spatial & 22-Amulet Frontend Guide

> **Purpose**: Feed this guide directly into **Open Design** or your frontend codebase alongside the 29 images in `3d-realms/` and `ui-screens/` to wire your UI/UX directly to the production **Dharmadhatu Backend** (`deusplusultra/dharmadhatu-backend`).

---

## 1. Production Infrastructure & Payment Rails (Locked Architecture)

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Auth & Onboarding** | **Supabase Auth** (Frictionless Guest First + 1-Click Google / Apple / Magic Email upgrade) | Anonymous pilgrims enter Date of Birth, walk all 22 realms, and perform rituals immediately; 1-click upgrade saves their Digital Relic Vault & Stripe offerings. |
| **Database & Storage** | **Supabase Postgres + RLS + Storage CDN** (with zero-config local SQLite dev fallback) | Profiles, AES-256-GCM encrypted DOB & private wishes, 3D offerings, 66-station ritual logs, consecrated amulets, and transparent 12.5% Real-World Dana ledger. |
| **Real-Time API & 3D Shard** | **Node.js 22 / TypeScript / Express 5 + WebSocket (`/ws/sanctuary`)** on Railway / Fly.io | Low-latency multiplayer presence, synchronized regional ceremonies, station ritual broadcasts, dynamic SVG/PDF amulet minting, and signed Stripe webhooks. |
| **Payment Rails** | **Stripe Core Global** (Cards, Apple Pay, Google Pay, Alipay, WeChat Pay, Link) | Single offerings ($4–$6), 30-day shrines ($20–$32), monthly Perpetual Merit Passes ($9.99 / $24.99 / $108), automatic 12.5% Dana ledger entry. |
| **Deity AI & Audio** | **Hybrid Live Gemini + ElevenLabs + Pre-Cached Chants** | Pre-cached ElevenLabs audio for all 22 realm chants & 66 station cues; live scripture-grounded Deity Communion (3 free/day, unlimited for subscribers). |
| **Blessing Amulets** | **Dynamic Server-Rendered Printable SVG & PDF Keepsakes** | Every completed station ritual mints a unique serialized, gold-foil-styled Blessing Talisman with the pilgrim's name, lunar date, mantra, and red cinnabar temple seal. |

---

## 2. Login → Date of Birth → "Where to Pray Most" Flow

1. **Gate Entry (`Realm 00 — Four Heavenly Kings`)**: Pilgrim enters their **Date of Birth** (`YYYY-MM-DD`) and optional **Birth Hour** (`0–23`).
2. **API Call**: `POST /api/alignment/reading` with `{ userId, birthDate, birthHour }`.
3. **Personalized Payload Returned**:
   - `prayHereMost`: Your **#1 Home Sanctuary** (100% match — lifelong *Mahāsaṃnipāta* Natal Guardian `本命佛`), why you should pray there most, and your daily/weekly ritual cadence.
   - `threeRealmPilgrimagePath`: Your 3-step triangle (**Daily Anchor** → **Weekly Element Harmony** → **New & Full Moon Protection**).
   - `full22RealmAffinityRanking`: All **22 realms** ranked 1–22 with affinity score (`100` down to supporting), tier badge, cadence, and personalized explanation.
   - `fiveElement.pilgrimAuraHex`: Tints the pilgrim's 3D silhouette aura across all 22 sanctuaries.

---

## 3. In-Realm Navigation: Free Walk + 3 Sacred Stations + Instant Amulet Minting

Every realm supports **both**:
- **Free Walk Mode** (`WASD` / touch joystick / drag-orbit) for unhurried exploration of the 3D sanctuary.
- **3-Station Waypoint Rail** (right-side translucent obsidian & antique-gold pill buttons, see `ui-screens/07_three_station_ritual_switcher.jpg`):
  - **Station 01 — Threshold Panorama**: Wide establishing arrival vista + introductory practice.
  - **Station 02 — Signature Deity Ritual Altar**: Bespoke interactive prayer unique to that deity.
  - **Station 03 — Secluded Communion Vantage**: Intimate contemplative overlook + voice/scripture communion.

Pressing a Station button lerps the 3D camera to `cameraPos` → `lookAt`, opens that station's bespoke gesture card, and on completion calls:

```http
POST /api/realms/:realmId/stations/:stationId/perform
Content-Type: application/json

{
  "userId": "pilgrim-uuid",
  "pilgrimName": "Lin Mei-Hua",
  "dedication": "Peace and health for my family"
}
```

The backend broadcasts the 3D shader/audio trigger to nearby pilgrims via WebSocket **and immediately returns a personalized `blessedAmulet`** with `svgUrl` (`/api/amulets/:id/svg`) and `printHtmlUrl` (`/api/amulets/:id/print`) for instant viewing, saving to the Digital Relic Vault, or printing as a PDF keepsake.

---

## 4. Complete 22-Realm × 3-Station & Blessing Amulet Master Catalog (All 66 Locations)

### Realm 01 — Shakyamuni Buddha (本師釋迦牟尼佛) [`shakyamuni`]
- **Intention**: Awakening · **Sanctuary**: Celestial Bodhi-Crown & Eight Pagodas
- **Post-Ritual Blessing Amulet**: **Golden Bodhi-Leaf Awakening Keepsake** (菩提金葉・萬佛光明印) — *Gilded Bodhi-Leaf Vellum Bookmark* (70mm × 180mm (Sacred Sutra Bookmark))
  - *Material*: Translucent ivory-gold Bodhi leaf vein filigree over deep sandalwood paper with crimson temple colophon.
  - *Mantra*: Tadyathā Oṃ Muni Muni Mahāmuniye Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `sk-1-pagodas` | **Way to Buddhahood Sky-Causeway** (成佛大道・八塔雲橋) | `tap` | **Three Steps, One Bow Pilgrimage** — Advance mindfully along the mirror-water causeway performing traditional Fo Guang prostrations. | `[0,5.4,26]` → `[0,7,-12]` |
| 02 | `sk-2-diamond-seat` | **Vajrasana Diamond Throne Altar** (大雄寶殿・金剛菩提座) | `trace_calligraphy` | **Trace Golden Heart Sutra & Bathe Buddha** — Trace sacred golden Heart Sutra characters and ladle fragrant starlight water to purify the mind. | `[0,6.2,1.5]` → `[0,7.8,-14]` |
| 03 | `sk-3-canopy` | **Upper Bodhi-Crown Star Balcony** (菩提樹冠萬佛閣) | `voice_commune` | **Sit in Bodhi Dharma Audience** — Enter private spoken Dharma reflection grounded in the Diamond Sutra and Dhammapada. | `[11,14,6]` → `[0,7.5,-14]` |

### Realm 02 — Thousand-Armed Guanyin (千手千眼觀世音菩薩) [`guanyin`]
- **Intention**: Compassion · **Sanctuary**: Mount Potalaka Ocean-Mirror Cliffs
- **Post-Ritual Blessing Amulet**: **Willow-Dew Silver-Lotus Compassion Slip** (楊枝甘露・觀音千手護身符) — *Moonlit Silver-on-Indigo Omamori Card* (85mm × 140mm (Wallet & Pocket Omamori))
  - *Material*: Deep indigo-slate silk texture traced with shimmering silver willow fronds and a pearl-white lotus emblem.
  - *Mantra*: Oṃ Maṇi Padme Hūṃ · 南無大悲觀世音菩薩

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `gy-1-bamboo` | **Purple Bamboo Ocean Cliff** (紫竹林海潮崖) | `tap` | **Attune Breath to Ocean-Tide Mantra** — Synchronize inhalation and exhalation with the bioluminescent ocean swells and Great Compassion mantra. | `[-12,8.5,22]` → `[0,7,-14]` |
| 02 | `gy-2-mirror-altar` | **33-Mirror Waterfall Sanctum** (三十三應身水鏡壇) | `hold_pour` | **Pour Willow-Dew Purification Vase** — Tilt the luminous jade vase so cool willow-dew pours into the mirror pool, soothing anxiety and family discord. | `[0,5.2,2]` → `[0,7.6,-14]` |
| 03 | `gy-3-grotto` | **Moon-Reflection Jade Grotto** (水月觀音靜心窟) | `voice_commune` | **Unburden Your Heart to Guanyin** — Private spoken communion grounded in the Lotus Sutra’s Universal Gate Chapter. | `[7.5,4.2,-6]` → `[0,7.2,-14]` |

### Realm 03 — Medicine Buddha (藥師琉璃光如來) [`medicine_buddha`]
- **Intention**: Healing · **Sanctuary**: Vaidurya Lapis Waterfall Rainforest
- **Post-Ritual Blessing Amulet**: **Lapis Lazuli Seven-Lamp Longevity Seal** (琉璃藥師・消災延壽寶印) — *Lapis-Gold Healing Certificate* (105mm × 148mm (A6 Printable Altar Card))
  - *Material*: Rich mineral ultramarine lapis parchment speckled with 24k gold dust and a seven-lamp constellation border.
  - *Mantra*: Tadyathā Oṃ Bhaiṣajye Bhaiṣajye Mahābhaiṣajye Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `mb-1-canopy-bridge` | **Botanical Dharma Suspension Bridge** (藥草螢光吊橋) | `tap` | **Twelve-Vow Healing Breath Walk** — Cross the rainforest bridge awakening the Twelve Healing Vows of Bhaisajyaguru. | `[14,11,20]` → `[0,6.5,-13]` |
| 02 | `mb-2-mineral-spring` | **Seven-Tiered Vaidurya Spring Altar** (七層琉璃藥泉壇) | `hold_pour` | **Float Vaidurya Crystal Healing Bowl** — Inscribe a name for physical or emotional recovery and set a glowing azure crystal bowl into the mineral spring. | `[0,4.6,2.5]` → `[0,7.2,-14]` |
| 03 | `mb-3-lapis-pavilion` | **Cantilevered Lapis Cliff Pavilion** (琉璃懸空養生閣) | `voice_commune` | **Receive Vaidurya Healing Visualization** — Spoken healing guidance and body-scan meditation from the Medicine Buddha Sutra. | `[-8.5,9.2,-4]` → `[0,7.2,-14]` |

### Realm 04 — Amitabha Buddha (阿彌陀佛) [`amitabha`]
- **Intention**: Peace · **Sanctuary**: Sukhavati Sunset-Gold Lotus Ocean
- **Post-Ritual Blessing Amulet**: **Sunset-Gold Lotus Remembrance Scroll** (極樂金蓮・無量光報恩箋) — *Burnished Sunset-Gold Memorial Slip* (105mm × 210mm (Ancestral & Dedication Slip))
  - *Material*: Warm amber-vermilion dusk parchment framed with nine-grade golden lotus petals and serene calligraphic margins.
  - *Mantra*: Oṃ Ami Deva Hrīḥ · 南無阿彌陀佛

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `am-1-jeweled-grove` | **Seven-Treasure Chime-Tree Promenade** (七寶行樹金橋) | `tap` | **Breeze Through Seven-Treasure Chimes** — Stir a gentle Pure Land breeze so the jeweled trees play pentatonic Dharma chords of peace. | `[-10,6.2,24]` → `[0,8,-14]` |
| 02 | `am-2-lotus-pier` | **Sukhavati Golden Mirror Pier** (極樂金蓮放燈台) | `hold_pour` | **Set Golden Lotus Boat Adrift** — Release an inscribed golden lotus boat toward the western sunset horizon for inner peace or a departed loved one. | `[0,3.8,4]` → `[0,8.5,-14]` |
| 03 | `am-3-sandalwood-deck` | **Floating White-Lotus Sandalwood Pavilion** (白蓮檀香觀想亭) | `voice_commune` | **Contemplate the Thirteen Sunset Visions** — Spoken Pure Land reflection grounded in the Amitabha & Contemplation Sutras. | `[8,4.5,-3]` → `[0,8,-14]` |

### Realm 05 — Manjushri Bodhisattva (大智文殊師利菩薩) [`manjushri`]
- **Intention**: Wisdom · **Sanctuary**: Wutai High-Altitude Aurora Monoliths
- **Post-Ritual Blessing Amulet**: **Prajna Sword & Dawn-Aurora Scholar Seal** (文殊慧劍・文昌開智金符) — *Obsidian-Gold Examination & Wisdom Talisman* (70mm × 180mm (Desk & Study Bookmark))
  - *Material*: Crisp mountain-night slate inlaid with a flaming golden sword motif and geometric Sanskrit calligraphy.
  - *Mantra*: Oṃ A Ra Pa Ca Na Dhīḥ · 南無大智文殊菩薩

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `mj-1-sky-bridge` | **Five-Terrace Alpine Sky-Bridge** (五台雪嶺雲橋) | `tap` | **Cleave Mental Fog with Prajna Wind** — Invoke crisp Mount Wutai clarity to part drifting clouds and reveal the starry aurora sky. | `[0,7.5,25]` → `[0,9,-14]` |
| 02 | `mj-2-astrolabe` | **Rotating Dharma Astrolabe Altar** (文昌般若星盤壇) | `spin_wheel` | **Align Wisdom Astrolabe & Ignite Sword** — Rotate the bronze astrolabe rings into alignment for exams, decisive clarity, and deep study. | `[0,5.6,2]` → `[0,8.2,-14]` |
| 03 | `mj-3-sutra-pavilion` | **Floating Monolith Sutra Pavilion** (懸空藏經靜思閣) | `voice_commune` | **Seek Prajna Counsel on a Decision** — Spoken discernment inquiry grounded in the Prajnaparamita sutras. | `[-9,10.5,-4]` → `[0,8,-14]` |

### Realm 06 — Ksitigarbha Bodhisattva (大願地藏王菩薩) [`ksitigarbha`]
- **Intention**: Remembrance · **Sanctuary**: Jiuhua Bodhi-Root Cavern & Lantern River
- **Post-Ritual Blessing Amulet**: **Six-Ring Khakkhara Lantern Vow Slip** (地藏錫杖・幽冥報恩明燈符) — *Warm Amber Cavern-Lantern Keepsake* (105mm × 210mm (Remembrance Lantern Slip))
  - *Material*: Deep basalt paper illuminated by warm glowing lantern-gold rings and six monastic staff chimes.
  - *Mantra*: Oṃ Ha Ha Ha Vismaye Svāhā · 南無大願地藏王菩薩

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ks-1-root-arch` | **Bodhi-Root Skylight Cavern Arch** (菩提金根天窗崖) | `strike_resonance` | **Sound the Cavern Bell of Remembrance** — Send a warm, comforting bronze resonance through the cavern to honor ancestors and all beings. | `[-8,9,23]` → `[0,6,-13]` |
| 02 | `ks-2-river-bank` | **Subterranean Lantern River Pier** (忘川慈光放燈岸) | `hold_pour` | **Sound Pewter Staff & Release River Lantern** — Chime the six-ringed Khakkhara staff and release a warm memorial lantern for departed family or beloved pets. | `[0,3.6,3.5]` → `[0,6.8,-14]` |
| 03 | `ks-3-cintamani-alcove` | **Cintamani Wish-Jewel Grotto** (摩尼明珠靜思龕) | `voice_commune` | **Sit in Gratitude & Grief Healing** — Gentle spoken solace and filial dedication grounded in the Earth Store Bodhisattva Sutra. | `[6.5,4.2,-5]` → `[0,6.8,-14]` |

### Realm 07 — Samantabhadra Bodhisattva (大行普賢菩薩) [`samantabhadra`]
- **Intention**: Awakening · **Sanctuary**: Emei Sea-of-Clouds Golden Summit
- **Post-Ritual Blessing Amulet**: **Six-Tusked Cloud-Summit Vow Certificate** (普賢十大願王・雲海行願帖) — *Cloud-Brocade Vow Scroll* (105mm × 148mm (A6 Vow Card))
  - *Material*: Mist-ivory and antique gold brocade border framing the Ten Great Vows calligraphy seal.
  - *Mantra*: Oṃ Samaya Sāṃ · 願行圓滿 普賢雲海

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `sm-1-alabaster-stair` | **Golden Summit Cloud-Sea Stairway** (峨眉金頂雲海階) | `tap` | **Awaken the Summit Rainbow Halo (佛光)** — Step to the cliff balustrade as sunlight refracts through summit mist into a circular 7-color halo. | `[12,9.5,22]` → `[0,7.5,-14]` |
| 02 | `sm-2-ten-censers` | **Six-Tusked White Elephant Altar** (六牙白象十大願王壇) | `tap` | **Kindle the Ten Great Vows Censers** — Ignite fragrant cloud-incense across all ten floating thuribles to commit to steady daily practice. | `[0,5.4,2.5]` → `[0,8,-14]` |
| 03 | `sm-3-cliff-pavilion` | **Cantilevered Cloud-Edge Gazebo** (萬里雲海行願亭) | `voice_commune` | **Renew Your Personal Life Vow** — Spoken reflection on perseverance and purposeful action from the Flower Ornament Sutra. | `[-8.5,6.8,-5]` → `[0,7.5,-14]` |

### Realm 08 — Green & White Tara (聖救度佛母（綠度母・白度母）) [`tara`]
- **Intention**: Compassion · **Sanctuary**: Himalayan Turquoise Sky-Lakes & Meadows
- **Post-Ritual Blessing Amulet**: **Emerald Turquoise-Lake Swift Protection Amulet** (綠度母・翡翠蓮華迅疾護符) — *Malachite-Gold Pocket Omamori* (85mm × 140mm (Travel & Courage Omamori))
  - *Material*: Deep Himalayan pine-emerald background laced with turquoise wave filigree and a blooming utpala lotus.
  - *Mantra*: Oṃ Tāre Tuttāre Ture Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `tr-1-flag-bridge` | **Lungta Prayer-Flag Chasm Bridge** (風馬經幡雪山橋) | `tap` | **Hang Silk Wind-Horse Prayer Flag** — Tie an inscribed five-element silk Lungta flag so every Himalayan breeze carries your blessing. | `[-11,8,22]` → `[0,7,-13]` |
| 02 | `tr-2-turquoise-terrace` | **Twenty-One Taras Turquoise Pool** (二十一度母松石聖湖壇) | `spin_wheel` | **Spin 21-Tara Prayer Wheel & Butter Lamps** — Spin the engraved copper-and-turquoise Mani wheel for swift protection, courage, and safe travel. | `[0,4.4,3]` → `[0,7.2,-14]` |
| 03 | `tr-3-utpala-meadow` | **Snow-Lotus Chorten Meadow** (雪蓮白塔靜心坪) | `voice_commune` | **Seek Swift Courage & Fear-Release** — Compassionate spoken reassurance grounded in the Praises to the Twenty-One Taras. | `[8.5,6.2,-4]` → `[0,7,-14]` |

### Realm 09 — Maitreya & Dharma Guardians (彌勒菩薩・韋馱與伽藍護法) [`maitreya_guardians`]
- **Intention**: Peace · **Sanctuary**: Banyan Cloud-Gate & Harmony Sanctuary
- **Post-Ritual Blessing Amulet**: **Banyan-Courtyard Spacious Joy Blessing Card** (彌勒布袋・大肚能容歡喜箋) — *Sunlit Saffron-Gold Joy Slip* (85mm × 140mm (Joy & Harmony Card))
  - *Material*: Warm saffron-terracotta textured paper with smiling golden banyan-leaf motifs and abundant coin-knot corners.
  - *Mantra*: Oṃ Maitri Mahāmaitri Maitrīye Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `mg-1-root-bridge` | **Living Banyan Aerial Root-Bridge** (千年古榕飛根橋) | `tap` | **Chime the Four-Givings Banyan Bells** — Awaken Fo Guang Shan’s Four Givings—giving faith, joy, hope, and convenience to others. | `[-9,7,22]` → `[0,6.5,-13]` |
| 02 | `mg-2-courtyard` | **Joyful Maitreya & Twin Protectors Courtyard** (歡喜彌勒・韋馱伽藍護法庭) | `tap` | **Offer Joy Garland & Guardian Banner** — Offer lotus garlands for household forgiveness and invoke Sangharama’s blessing over honest work. | `[0,4.5,3]` → `[0,6.8,-14]` |
| 03 | `mg-3-bastion` | **Upper Banyan Tea Terrace** (榕蔭春風觀景台) | `voice_commune` | **Cultivate Forgiveness & Spacious Joy** — Spoken reflection on releasing resentment and welcoming new beginnings. | `[8,8.5,-3]` → `[0,6.5,-14]` |

### Realm 10 — Acala (Fudō Myōō) (不動明王) [`acala`]
- **Intention**: Obstacle-Clearing · **Sanctuary**: Volcanic Obsidian & Sacred Goma Fire Gorge
- **Post-Ritual Blessing Amulet**: **Sacred Goma-Fire Unshakeable Vajra Seal** (不動明王・護摩降魔金剛符) — *Charred-Cedar & Crimson-Gold Ofuda* (80mm × 220mm (Traditional Japanese Ofuda))
  - *Material*: Smoked volcanic obsidian paper ringed with stylized crimson-gold Garuda flames and an iron-vajra rope border.
  - *Mantra*: Namaḥ Samanta Vajrāṇāṃ Caṇḍa Mahāroṣaṇa Hūṃ Traṭ Hāṃ Māṃ

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ac-1-trestle` | **Hinoki Cliffside Waterfall Trestle** (黑曜飛瀑棧道) | `strike_resonance` | **Sound Yamabushi Horagai Conch** — Blow the resonant mountain conch shell to rouse unshakable resolve before approaching the fire altar. | `[-12,9.5,20]` → `[0,7,-10]` |
| 02 | `ac-2-gomadan` | **Octagonal Gomadan Wisdom-Fire Hearth** (不動明王八角護摩火壇) | `drag_cast` | **Cast Inscribed Cedar Gomagi into Flames** — Write the habit, fear, or misfortune you wish to sever onto a cedar Gomagi stick and cast it into the hearth. | `[0,4.6,1.5]` → `[0,7.5,-13]` |
| 03 | `ac-3-bedrock` | **Immovable Basalt Meditation Slab** (不動磐石止觀台) | `voice_commune` | **Forge Unshakable Resolve with Acala** — Direct, compassionate spoken counsel from the Mahavairocana Homa tradition on cutting through procrastination and fear. | `[7.5,4.2,-5]` → `[0,7.5,-14]` |

### Realm 11 — Guru Rinpoche (Padmasambhava) (蓮花生大士) [`guru_rinpoche`]
- **Intention**: Obstacle-Clearing · **Sanctuary**: Zangdok Palri Copper-Colored Mountain
- **Post-Ritual Blessing Amulet**: **Copper-Colored Mountain Vajra-Guru Thangka Slip** (蓮花生大士・銅色吉祥山金剛印) — *Crimson-Copper Himalayan Talisman* (105mm × 148mm (A6 Mini-Thangka Print))
  - *Material*: Deep Tibetan maroon and burnished copper-gold brocade pattern crowned with a crossed double-vajra (Visvavajra).
  - *Mantra*: Oṃ Āḥ Hūṃ Vajra Guru Padma Siddhi Hūṃ

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `gr-1-ruby-lake` | **Ruby-Lotus Lake Causeway** (紅蓮鏡湖朝聖道) | `tap` | **Chant Seven-Line Rainbow Invocation** — Recite the Seven-Line Prayer to awaken five-colored Vajrayana rainbow arcs around Copper Mountain. | `[-10,5.8,24]` → `[0,9,-15]` |
| 02 | `gr-2-tsog-altar` | **Lotus-Born Throne & 108 Butter-Lamp Tier** (銅色吉祥山薈供酥油燈壇) | `hold_pour` | **Offer White Silk Kata & Golden Butter Lamp** — Drape an auspicious white silk Kata and kindle golden Himalayan butter lamps for spiritual transformation. | `[0,5.2,2.5]` → `[0,7.8,-14]` |
| 03 | `gr-3-palace-eave` | **Upper Dharmakaya Rainbow Balcony** (法身虹光密意閣) | `voice_commune` | **Transform Adversity in Altar Audience** — Spoken Vajrayana wisdom on turning turbulent life mud into blooming realization. | `[9.5,11.5,-5]` → `[0,8,-14]` |

### Realm 12 — Vairocana Buddha (毗盧遮那佛（大日如來）) [`vairocana`]
- **Intention**: Wisdom · **Sanctuary**: Avatamsaka Cosmic Starlight & Indra’s Net
- **Post-Ritual Blessing Amulet**: **Indra’s Net Celestial Mandala Prism Seal** (大日如來・因陀羅網法界星印) — *Astral White-Gold Geometric Mandala Plate* (120mm × 120mm (Square Mandala Plate))
  - *Material*: Midnight-cosmos obsidian etched with fine golden star-lattice reflections and a central Eight-Spoked Dharma Wheel.
  - *Mantra*: Oṃ Amogha Vairocana Mahāmudrā Maṇi Padma Jvala Pravarttaya Hūṃ

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `vr-1-outer-net` | **Outer Ring of Indra’s Jewel Net** (因陀羅網星海迴廊) | `tap` | **Send Light Pulse Across Indra’s Net** — Touch a single star-pearl and watch light refract simultaneously through every jewel in the cosmos. | `[14,10,24]` → `[0,7.5,-13]` |
| 02 | `vr-2-meteorite-lotus` | **Black-Meteorite Lotus Treasury Altar** (華藏世界黑曜蓮台) | `hold_pour` | **Suspend Inscribed Star-Pearl for Peace** — Elevate a luminous crystal pearl carrying your name into the cosmic lattice of universal interconnectedness. | `[0,4.8,2.5]` → `[0,8,-14]` |
| 03 | `vr-3-galaxy-heart` | **Ocean-Seal Samadhi Floating Seat** (海印三昧虛空座) | `voice_commune` | **Contemplate One-in-All Interdependence** — Spoken Huayan contemplation dissolving isolation and reconnecting with the whole cosmos. | `[-7.5,7.2,-5]` → `[0,8,-14]` |

### Realm 13 — Forest Monastery Buddha (南傳森林禪林（金佛・玉臥佛）) [`theravada_forest`]
- **Intention**: Peace · **Sanctuary**: Moonlit Bamboo, Banyan & Teak Vihara
- **Post-Ritual Blessing Amulet**: **Forest-Vihara Mindful Breath Sutta Card** (森林精舍・清淨正念安般箋) — *Teak-Leaf & Gold-Ink Sutta Keepsake* (85mm × 140mm (Meditation Cushion Card))
  - *Material*: Natural dark-teak olive paper with delicate bamboo-node framing and serene Pali calligraphy.
  - *Mantra*: Namo Tassa Bhagavato Arahato Sammāsambuddhassa

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `tf-1-walking-path` | **Moonlit Bamboo Cankama Walking Path** (月影竹林經行道) | `tap` | **Practice Mindful Forest Walking (經行)** — Walk slowly beneath moonlit bamboo noting lifting, moving, and placing of each step in pure presence. | `[-9,4.2,22]` → `[0,5.5,-13]` |
| 02 | `tf-2-teak-sala` | **Hand-Carved Teak Sala & Alms Altar** (南傳柚木禪堂・托缽花供壇) | `hold_pour` | **Offer Fragrant Jasmine & Dawn Alms Dana** — Place fresh white jasmine garlands and warm oil lamps in the spirit of early Buddhist simplicity and Metta. | `[0,3.8,2]` → `[0,6.2,-14]` |
| 03 | `tf-3-jade-reclining` | **White-Jade Reclining Buddha Stream Bank** (緬甸白玉臥佛月光岸) | `voice_commune` | **Sit in Breath & Loving-Kindness Guidance** — Simple, direct spoken guidance from the Pali Nikayas on breath mindfulness and letting go. | `[6.8,3.4,-6]` → `[0,5.5,-14]` |

### Realm 00 — Four Heavenly Kings — Grand Entrance Gate (四大天王・天王山門) [`heavenly_kings_gate`]
- **Intention**: Peace · **Sanctuary**: Celestial Mountain Threshold & Maitreya Archway
- **Post-Ritual Blessing Amulet**: **Four-Directions Safe Passage Imperial Seal** (風調雨順・四方護法金符) — *Gold-Foil Threshold Talisman Slip* (105mm × 210mm (Traditional Vertical Temple Slip))
  - *Material*: Obsidian lacquer parchment bordered with four directional cloud knots and embossed bronze-gold foil.
  - *Mantra*: Om Vaiśravaṇāya Svāhā · 風調雨順 國泰民安

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `hk-1-bridge` | **Cloud-Sea Approach Bridge** (雲海迎賓橋) | `tap` | **Align Natal Birth-Mandala** — Enter or review your birth date at the mountain threshold to illuminate your 3 personal guardian realms. | `[0,6.5,30]` → `[0,8,-10]` |
| 02 | `hk-2-drum` | **Four-Directions Harmony Plaza** (風調雨順護法壇) | `strike_resonance` | **Sound Four-Directions Peace Drum** — Strike the ceremonial threshold drum so the Four Kings bless safe travels, calm weather, and household stability. | `[0,4.8,4]` → `[0,7.5,-14]` |
| 03 | `hk-3-maitreya` | **Maitreya’s Sunlit Archway** (彌勒歡喜門庭) | `voice_commune` | **Hang Threshold Peace Lantern** — Offer a warm threshold lantern and receive Maitreya’s welcoming teaching on spacious joy. | `[2.8,3.6,-6]` → `[0,6.2,-16]` |

### Realm 14 — Yellow Jambhala & Vaiśravaṇa (God of Wealth) (黃財神・財寶天王) [`jambhala_wealth`]
- **Intention**: Abundance · **Sanctuary**: Golden Waterfall Jewel Treasury
- **Post-Ritual Blessing Amulet**: **Yellow Jambhala Golden-Cascade Abundance Talisman** (黃財神・金泉甘露聚寶金符) — *24K Gold-Foil Treasure-Vase Slip* (85mm × 140mm (Wallet & Desk Treasure Slip))
  - *Material*: Sumptuous imperial-amber obsidian paper embossed with cascading gold-leaf water ripples, wish-fulfilling jewels, and a treasure vase.
  - *Mantra*: Oṃ Jambhala Jalendrāya Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `jw-1-emerald-overlook` | **Emerald-Basin Golden Waterfall Overlook** (翡翠蓮池金瀑觀景台) | `tap` | **Awaken Five-Directions Abundance Flow** — Set an intention of honest livelihood and generous sharing before approaching the Golden Treasury. | `[-11,8.5,22]` → `[0,7,-13]` |
| 02 | `jw-2-water-puja` | **Yellow Jambhala Water-Pouring Altar** (黃財神淋浴水供寶壇) | `hold_pour` | **Hold to Pour Luminous Nectar Water (水供)** — Perform the authentic Tibetan Jambhala Water Puja—pouring golden water to remove scarcity and multiply Dana. | `[0,4.6,2.5]` → `[0,7.4,-14]` |
| 03 | `jw-3-vaisravana-vault` | **Vaiśravaṇa Jewel-Pagoda Cliff Pavilion** (財寶天王福慧靜思閣) | `voice_commune` | **Reflect on Ethical Livelihood & Generosity** — Spoken Buddhist teaching on overcoming scarcity anxiety through integrity and generous circulation. | `[8.5,6.8,-4]` → `[0,7.2,-14]` |

### Realm 15 — Vajrasattva (金剛薩埵) [`vajrasattva`]
- **Intention**: Purification · **Sanctuary**: Diamond-Ice Purification Glacier & Silver Springs
- **Post-Ritual Blessing Amulet**: **Glacial-Crystal Hundred-Syllable Purity Seal** (金剛薩埵・百字明琉璃淨心符) — *Frost-Silver & Moonstone Purification Card* (85mm × 140mm (Renewal Keepsake))
  - *Material*: Cool glacial-slate vellum etched with crystalline silver vajra-bell geometry and a pure white moon disc.
  - *Mantra*: Oṃ Vajrasattva Hūṃ · 清淨業障 還歸本初

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `vs-1-ice-arch` | **Cathedral Diamond-Ice Archway** (金剛冰川琉璃拱門) | `strike_resonance` | **Ring the Silver Vajra-Bell of Clarity** — Sound the clear high-frequency silver Vajra-bell to cut through heaviness and self-reproach. | `[0,6.8,24]` → `[0,7.5,-14]` |
| 02 | `vs-2-silver-spring` | **Hundred-Syllable Silver Spring Altar** (百字明甘露淨業壇) | `hold_pour` | **Pour Crystal Nectar to Release Past Regret** — Pour luminous white nectar into the glacier pool, dissolving dark smoke of past mistakes into clear light. | `[0,4.2,2.5]` → `[0,7.2,-14]` |
| 03 | `vs-3-marble-stupa` | **White-Marble Stupa Stillness Ledge** (白玉佛塔初心台) | `voice_commune` | **Begin Anew in Purification Audience** — Compassionate spoken guidance on the Four Opponent Powers—turning remorse into a clean fresh start. | `[7.5,4.8,-4]` → `[0,7.2,-14]` |

### Realm 16 — Mahasthamaprapta Bodhisattva (大勢至菩薩) [`mahasthamaprapta`]
- **Intention**: Wisdom · **Sanctuary**: Starlit Pure Land Bell-Tower
- **Post-Ritual Blessing Amulet**: **Starlight Belltower Inner-Strength Seal** (大勢至菩薩・星光無邊智慧印) — *Starlight-Indigo & Gold Bell Talisman* (85mm × 140mm (Focus & Courage Card))
  - *Material*: Deep nocturnal navy parchment adorned with a gleaming golden wisdom-bell and radiating concentric sound waves.
  - *Mantra*: Oṃ Vajra Caṇḍa Mahāroṣaṇa Hūṃ · 都攝六根 淨念相繼

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ms-1-star-bridge` | **Arched Indigo Star-Bridge** (星海步月拱橋) | `tap` | **Gather the Six Senses on Star-Bridge** — Draw scattered attention inward from digital noise into unbroken, single-pointed presence. | `[-10,6.5,23]` → `[0,8,-12]` |
| 02 | `ms-2-belfry` | **Soaring Pure Land Belfry & Lotus Altar** (大勢至星辰鐘樓寶壇) | `strike_resonance` | **Swing Wooden Beam to Strike Star-Bell** — Swing the suspended timber beam against the colossal bronze bell to awaken unshakable inner strength. | `[0,5.5,3]` → `[0,8.2,-13]` |
| 03 | `ms-3-lotus-terrace` | **Floating Starlight Lotus Terrace** (淨念相繼觀星台) | `voice_commune` | **Strengthen Focus & Inner Resilience** — Spoken guidance from the Shurangama Sutra on unbroken mindfulness amidst busy life. | `[7.8,3.8,-5]` → `[0,8,-14]` |

### Realm 17 — Cundi Bodhisattva (準提菩薩（七俱胝佛母）) [`cundi`]
- **Intention**: Awakening · **Sanctuary**: Eighteen-Mirror Moon-Lake Floating Pavilion
- **Post-Ritual Blessing Amulet**: **Cundi Eighteen-Mirror Fulfillment Talisman** (準提佛母・十八臂寶鏡滿願符) — *Bronze-Mirror Circular Seal Print* (120mm × 120mm (Sacred Mirror Medallion))
  - *Material*: Luminous bronze-black lacquer paper centered on an engraved antique Cundi Dharma Mirror reflecting the full moon.
  - *Mantra*: Namaḥ Saptānāṃ Samyaksaṃbuddha Koṭīnāṃ · Oṃ Cale Cule Cundī Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `cd-1-moon-skiff` | **Misty Moon-Lake Approach** (滿月煙波鏡湖岸) | `tap` | **Illuminate Moon-Lake Lotus Path** — Kindle a trail of floating silver-gold lotuses leading toward Cundi’s island pavilion. | `[0,5.2,25]` → `[0,7.5,-14]` |
| 02 | `cd-2-eighteen-mirrors` | **Ring of Eighteen Sacred Bronze Mirrors** (十八寶鏡準提圓壇) | `trace_calligraphy` | **Inscribe Wholesome Vow in Cundi’s Mirror** — Gaze into the spotless bronze mirror and seal a wholesome career, family, or life vow. | `[0,4.6,2.5]` → `[0,7.2,-14]` |
| 03 | `cd-3-jade-veranda` | **White-Jade Moonlit Veranda** (白玉臨水望月廊) | `voice_commune` | **Seek Counsel on Career & Household Path** — Compassionate spoken guidance for lay practitioners balancing worldly responsibilities with spiritual clarity. | `[-7.2,4.4,-5]` → `[0,7.2,-14]` |

### Realm 18 — Amitayus Buddha (無量壽佛（長壽佛）) [`amitayus`]
- **Intention**: Healing · **Sanctuary**: Ruby-Sunset Longevity Mountain & Elixir Falls
- **Post-Ritual Blessing Amulet**: **Ruby-Nectar Immortal Longevity Vase Slip** (無量壽佛・紅玉甘露長壽寶瓶箋) — *Crimson-Gold Longevity Certificate* (105mm × 148mm (A6 Elder & Health Blessing))
  - *Material*: Imperial cinnabar-burgundy paper inlaid with a golden longevity nectar vase and flowering ashoka branches.
  - *Mantra*: Oṃ Amarani Jīvantiye Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ay-1-blossom-steps` | **Peach-Blossom Crimson Cliff Steps** (仙桃紅霞長壽階) | `tap` | **Stir Auspicious Blossom Breeze for Elders** — Send drifting luminous blossom petals across the valley in gratitude for parents and elders. | `[-11,8,22]` → `[0,7.5,-14]` |
| 02 | `ay-2-kalasha-vase` | **Golden Kalasha Longevity Vase Altar** (無量壽甘露寶瓶壇) | `hold_pour` | **Kindle Red-Silk Longevity Lamp & Nectar Vase** — Dedicate a ruby-gold longevity lamp for a parent’s birthday, elder’s health, or vital recovery. | `[0,4.8,2.5]` → `[0,7.6,-14]` |
| 03 | `ay-3-red-lacquer-balcony` | **Sunset Elixir Waterfall Balcony** (流霞甘露靜養閣) | `voice_commune` | **Nourish Vitality & Filial Peace** — Warm spoken reflection on cherishing time, caring for aging loved ones, and gentle vitality. | `[8.5,6.5,-4]` → `[0,7.5,-14]` |

### Realm 19 — Vajrapani & Mahakala (金剛手菩薩・大黑天護法) [`vajrapani_mahakala`]
- **Intention**: Obstacle-Clearing · **Sanctuary**: Lightning-Crowned Basalt Citadel
- **Post-Ritual Blessing Amulet**: **Thunder-Citadel Lightning Vajra Shield** (金剛手菩薩・雷霆金剛護身印) — *Storm-Cobalt & Gold-Lightning Ofuda* (80mm × 220mm (Protective Threshold Ofuda))
  - *Material*: Deep storm-indigo vellum crossed by a gleaming five-pronged golden thunderbolt vajra and mountain-fortress borders.
  - *Mantra*: Oṃ Vajrapāṇi Hūṃ Phaṭ

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `vp-1-suspension-chasm` | **Thunder-Cloud Suspension Rampart** (雷雲黑曜懸索橋) | `strike_resonance` | **Invoke Protective Vajra Thunder-Shield** — Awaken a protective sphere of diamond resolve before crossing into the storm altar. | `[-13,9,21]` → `[0,8,-12]` |
| 02 | `vp-2-brazier-peak` | **Obsidian Brazier & Thunderbolt Altar** (金剛手除障火鼎壇) | `drag_cast` | **Offer Juniper Sang Smoke into Brazier** — Cast fragrant Himalayan juniper branches into the bronze braziers for fearless protection and strength. | `[0,5,2.5]` → `[0,8.2,-14]` |
| 03 | `vp-3-citadel-watch` | **Mahakala Citadel Watchtower Alcove** (大黑天無畏望樓) | `voice_commune` | **Stand Firm in Courage Audience** — Spoken empowerment on uniting fierce courage with compassionate restraint. | `[9,8.2,-4]` → `[0,8,-14]` |

### Realm 20 — Akashagarbha Bodhisattva (虛空藏菩薩) [`akashagarbha`]
- **Intention**: Wisdom · **Sanctuary**: Star-Ocean Floating Sutra & Music Library
- **Post-Ritual Blessing Amulet**: **Morning-Star Space-Treasury Genius Scroll** (虛空藏菩薩・求聞持明星金卷) — *Starlight-Gold Astronomical Keepsake* (70mm × 180mm (Creator & Scholar Bookmark))
  - *Material*: Deep astral velvet-black paper crowned with a blazing eight-rayed Morning Star and orbiting golden scripture rings.
  - *Mantra*: Namo Ākāśagarbhāya Oṃ Ārya Kamari Mauli Svāhā

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ak-1-star-causeway` | **Curved Star-Pool Library Bridge** (星海藏經曲橋) | `strike_resonance` | **Play the Suspended Pagoda Bronze Bells** — Sound the hanging temple bells along the library eaves to attune ear, memory, and creative harmony. | `[-10,6.2,23]` → `[0,7.8,-14]` |
| 02 | `ak-2-morning-star-altar` | **Morning-Star Gumonji Wisdom Altar** (求聞持明星智慧壇) | `trace_calligraphy` | **Illuminate Morning-Star Memory & Art Scroll** — Dedicate a golden scroll to the Space-Treasury for exam recall, music, writing, coding, or artistic mastery. | `[0,5,2.5]` → `[0,7.8,-14]` |
| 03 | `ak-3-pagoda-gallery` | **Upper Cedarwood Sutra Gallery** (凌虛翰墨靜讀閣) | `voice_commune` | **Reflect on Creative Flow & Clear Memory** — Spoken contemplation on unhurried mastery, spacious memory, and creative devotion. | `[8.5,7.5,-4]` → `[0,7.6,-14]` |

### Realm 21 — Eighteen Arhats Cloister & Water-Drop Teahouse (十八羅漢・雲海滴水坊) [`eighteen_arhats`]
- **Intention**: Peace · **Sanctuary**: Hanging Cliffside Bamboo Monastery & Teahouse
- **Post-Ritual Blessing Amulet**: **Eighteen Arhats Bamboo-Cloister Wisdom Bamboo Slip** (十八羅漢・竹林悟道福慧竹簡) — *Engraved Bamboo-Strip Fortune & Wisdom Slip* (70mm × 200mm (Carved Bamboo-Style Slip))
  - *Material*: Warm weathered bamboo-parchment grain with carved ink calligraphy, mountain mist ink-wash, and vermilion monastic seal.
  - *Mantra*: Namo Aṣṭādaśa Arhat · 隨緣自在 竹影清風

| # | Station ID | Viewpoint Title | Gesture | Unique Deity Activity | Camera `[x,y,z]` → LookAt |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `ar-1-mossy-steps` | **Misty Bamboo & Arhat Grotto Trail** (翠竹羅漢雲山徑) | `tap` | **Offer the Three Acts of Goodness Salute** — Honor the noble Sangha by affirming Fo Guang Shan’s Three Acts of Goodness: do good, speak good, think good. | `[-10,6.5,22]` → `[2,6,-10]` |
| 02 | `ar-2-teahouse-deck` | **Water-Drop Cliffside Teahouse Deck (滴水坊)** (雲海滴水坊奉茶台) | `hold_pour` | **Pour Warm Mountain Tea & Sangha Dana** — Pour fragrant mountain oolong tea on the open cliff deck—repaying a single drop of kindness like a flowing spring. | `[4.5,4.8,2]` → `[4.5,5.2,-10]` |
| 03 | `ar-3-crane-pavilion` | **Cloud-Crane Cliffside Gazebo** (松鶴觀雲歇心亭) | `voice_commune` | **Rest in Everyday Humanistic Dharma** — Warm, grounded spoken reflection from early Arhat verses and Humanistic Buddhism on finding peace in ordinary days. | `[-6,9.5,-6]` → `[0,6.5,-16]` |

---

## 5. Complete Backend REST & WebSocket API Contract

| Method & Endpoint | Purpose |
| :--- | :--- |
| `GET /api/health` | Service health, storage/payment mode, counts (22 realms, 66 stations, 22 amulets) |
| `GET /api/realms` | Full 22-realm catalog with nested `stations[3]` and `amuletSpec` |
| `GET /api/realms/:id` | Single realm + 3 stations + `amuletSpec` + active 3D offerings |
| `GET /api/realms/:id/stations` | The 3 sacred stations & camera waypoints for a realm |
| `POST /api/realms/:id/stations/:stationId/perform` | Perform bespoke station ritual → triggers 3D FX + mints personalized Blessing Amulet |
| `GET /api/amulets/catalog` | All 22 bespoke realm amulet specifications |
| `GET /api/amulets/vault/:userId` | Pilgrim's Digital Relic Vault of earned Blessing Amulets |
| `GET /api/amulets/:amuletId/svg` | High-resolution dynamic SVG Blessing Amulet |
| `GET /api/amulets/:amuletId/print` | Print-ready / Save-as-PDF Keepsake page |
| `POST /api/alignment/reading` | DOB + optional birth hour → `prayHereMost`, 3-Realm Path, & `full22RealmAffinityRanking` |
| `GET /api/alignment/:userId` | Retrieve saved encrypted Natal Dharma Alignment |
| `POST /api/payments/checkout` | Create Stripe Core Global Checkout (Cards, Apple/Google Pay, Alipay, WeChat Pay, Link) |
| `POST /api/webhooks/stripe` | Verified Stripe webhook handler (auto-records 12.5% Real-World Dana ledger) |
| `POST /api/offerings` & `POST /api/offerings/:id/rejoice` | Enshrine named 3D lamp/offering & Mudita Rejoice |
| `POST /api/subscriptions` | Activate Perpetual Merit Pass ($9.99 / $24.99 / $108) |
| `POST /api/deities/:realmId/commune` | Scripture-grounded Deity Communion + encrypted memory |
| `DELETE /api/deities/memory/:userId` | Sovereign 1-click continuity memory wipe |
| `WS /ws/sanctuary?realm=<id>&tz=<iana>&userId=<id>` | Real-time pilgrim presence, bell strikes, rejoice arcs, and `visit_station` / `perform_station_ritual` sync |

---

## 6. Ready-to-Paste Open Design Prompt Add-On (Stations + Amulet Reveal + DOB Ranking)

```text
Extend the Dharmadhatu Obsidian-Lacquer & Antique Spun-Gold UI system with three connected screens:
1. Birth-Mandala "Where to Pray Most" Dashboard (Reference: ui-screens/06_birth_mandala_reading.jpg):
   - Date of Birth + optional Birth Hour selector at the Four Heavenly Kings Gate.
   - Hero "Your Home Sanctuary (Pray Here Most — 100% Match)" card highlighting the user's Lifelong Guardian Buddha, daily ritual cadence, and pilgrim aura color ring.
   - Expandable 22-Realm Affinity List sorted by resonance score with Daily / Weekly / New & Full Moon badges.
2. In-Realm 3-Station Switcher & Bespoke Ritual HUD (Reference: ui-screens/07_three_station_ritual_switcher.jpg):
   - Right-edge vertical glassmorphic pill rail with Station 01 (Threshold Panorama), Station 02 (Signature Deity Ritual Altar), Station 03 (Secluded Communion Vantage), plus a "Free Walk Mode" toggle.
   - Bottom-center interactive gesture card adapted to the station's gestureType (tap, hold_pour, drag_cast, spin_wheel, trace_calligraphy, strike_resonance, voice_commune).
3. Post-Ritual Sacred Blessing Amulet Reveal Modal:
   - Unfurls the freshly consecrated vertical gold-foil Blessing Talisman SVG (with the user's name, lunar date, mantra, and red cinnabar temple seal) immediately after any ritual completes.
   - Actions: "Save to Relic Vault", "Print / Save PDF Keepsake", and "Share Blessing Card".
```
