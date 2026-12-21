# Pitch Deck Content — Pulse

**Project Title:** Development of a Web and Android-based Community-Driven Audiophile Listening Journal and Gear Pairing Platform using Next.js, Kotlin, and Supabase for Personal Audio Enthusiasts  
**Team:** Pulse Audio Collective  
**Period:** 2627S1 (2026-08-10 to 2026-12-21)  
**Editable Deck:** `pulse-specs/analysis/Pitch Deck.pptx`

## Design & Typography System

- **Aesthetic Direction:** Warm, minimalist studio-desk journal (*"Analog warmth, clean signal, studio desk, minimalist, journal, crisp"* — `business-logic-v1.1.md`).
- **Primary Font (Sans-Serif):** `Segoe UI` (titles, headings, key points, metrics, footnotes).
- **Secondary Font (Serif):** `Georgia` (hero tagline and italic editorial callouts).
- **Type Scale (LE 3 Compliant):**
  - Slide Titles: `34–40 pt` bold (`40 pt` on Cover, `34–36 pt` on content/CTA slides)
  - Tagline: `21 pt` italic (`Georgia`)
  - Headings / Card Titles: `24–26 pt` bold
  - Body / Key Points: `18–22 pt` (strictly `>= 18 pt` across every slide)
  - Footnotes / Source Citations: `10.5–12 pt`
- **Palette:** Warm Studio Paper (`#FAF8F4`), Studio Charcoal (`#1E242B`), Analog Copper (`#C77D2E`), Deep Forest Teal (`#2D6F6B`), Warm Olive (`#53713E`).

---

## Slide-by-Slide Content & Speaker Notes

### Slide 1 — Project Name, Tagline, and Team Contact
- **Project Name:** PULSE
- **Subtitle:** Community-Driven Audiophile Listening Journal & Gear Pairing Platform
- **Tagline:** *"Real ears, honest pairings. Discover how IEMs, DACs, and audio setups actually sound before you buy."*
- **Platform Highlights:** Web + Android (`Next.js`, `Kotlin`, `SQLite`, `Supabase`), Offline-First, RA 10173 Privacy-by-Design.
- **Team & Contact:** Pulse Audio Collective · Martin Benedict E. Ybas (`martin9876543219@gmail.com`).
- **Supporting Artifacts:** `pulse-specs/analysis/business-logic-v1.1.md`, `pulse-specs/planning/sense-making.md`.

### Slide 2 — Problem
- **Intimidating Jargon & Gatekeeping:** Newcomers face clinical frequency-response graphs and elitist peer repudiation rather than plain-language pairing advice. Peer repudiation reduces consistent contribution (Mustafa et al., 2023), whereas welcoming norms increase newcomer retention (Pethig et al., 2025).
- **Biased & Manipulated Reviews:** Unverified platforms suffer from promotional self-boosting and undisclosed incentives (Mayzlin et al., 2014; Cui et al., 2022). For experience goods like personal audio, moderate and detailed peer reviews are significantly more helpful (Mudambi & Schuff, 2010), and review credibility directly drives purchase intention among Filipino online consumers (Campos & Campos, 2024).
- **Connectivity & Privacy Exposure:** Uneven fixed broadband access in the Philippines forces reliance on intermittent mobile connections (World Bank, 2024). Meanwhile, small-cohort aggregates without $k$-anonymity risk re-identification (Sweeney, 2002), and location sharing risks trajectory inference without coarse obfuscation (Qing et al., 2025).
- **Real-World Stakes:** Global e-waste reached **62 million tonnes** in 2022 with low formal recycling of small electronics like earphones (ITU & UNITAR, 2024), including roughly **537,000 metric tons** in the Philippines (Sumaria & Sumaria, 2025); over **1 billion** young people worldwide face potential hearing loss from unsafe listening habits (WHO, 2021).
- **Supporting Artifacts:** `pulse-specs/planning/sense-making.md`, `pulse-specs/analysis/business-logic-v1.1.md`.

### Slide 3 — Solution (Pulse MVP)
- **1. Signal-Chain Rig Builder:** Build reusable personal audio chains (`Source → DAC/Amp → IEM/Headphone + optional Accessories`) and browse or submit missing gear to the crowdsourced catalog offline or online.
- **2. Offline-First Listening Journal & Sync:** Draft, edit, and soft-delete subjective listening notes locally in SQLite with UUID-native global identities and automatic last-write-wins (`updated_at` vs `synchronized_at`) cloud synchronization across Web and Android (Kleppmann et al., 2019; Klokmose et al., 2024).
- **3. Anti-Jargon Pairing Discovery:** Search and filter pairings by gear model, signal chain, music genre, reference track, budget tier, and curated plain-language synergy tags—no clinical measurement graphs required.
- **4. Structural Privacy & Gatekeep-Free Trust:** Time-limited (24h–14d TTL) coarse city-code audition pins (zero GPS), $k \ge 5$ anonymity-gated helpfulness counts, RA 10173 revocable consent/export/erasure portal, newcomer-consideration prompts, clear sponsorship disclosures, and private tiered `guideline_hit` moderation replacing public karma.
- **Visual Included:** Concept Web & Android UI mockup illustrating approved MVP flows (labeled clearly as a concept mockup; runtime UI not yet built).
- **Supporting Artifacts:** `pulse-specs/analysis/business-logic-v1.1.md`, `pulse-specs/analysis/business-requirements.md`, `pulse-specs/analysis/use-case-model.md`, `pulse-specs/design/db-design-choices.md`, `pulse-specs/design/db-schema/v1.0.0.sql`.

### Slide 4 — Market Opportunity
- **Target Beachhead (SOM):** Personal audio enthusiasts and newcomers in the Philippines and Southeast Asia evaluating IEMs, headphones, DACs/dongles, amplifiers, and portable setups on mobile-first connections.
- **Approved Obtainable Adoption Ramp (Years 1–10):**
  - **Pulse Plus Subscribers (`PHP 79/mo`):** `100` (Y1) → `250` (Y2) → `550` (Y3–Y5) → `1,000` (Y6–Y10)
  - **Journal Add-On Packs (`PHP 199` one-time):** `60` (Y1) → `150` (Y2) → `300` (Y3–Y5) → `500` (Y6–Y10)
  - **Contextual Audio Shop / Brand Sponsors:** `3` shops (Y2) → `6` shops (Y3–Y5) → `10` brands (Y6–Y10)
  - **Opt-In $k \ge 5$ Trend Report Partners:** `4` brands (Y3–Y5) → `8` brands (Y6–Y10)
- **Approved Market Evidence:** Credible, high-quality reviews drive Filipino consumer purchase intention (Campos & Campos, 2024); detailed experience-good reviews outperform extreme ratings (Mudambi & Schuff, 2010); belonging to hobbyist virtual communities drives peer word-of-mouth sharing (Royo-Vela & Casamassima, 2011); offline-first architecture matches Philippine mobile bandwidth constraints (World Bank, 2024).
- **Visual Included:** Approved 10-year user and partner adoption chart (`pitch-adoption.png`).
- **Flagged Missing Evidence:** External industry TAM/SAM dollar sizing and direct competitor market-share figures are **not present** in `pulse-specs/` and were intentionally omitted rather than invented.
- **Supporting Artifacts:** `pulse-specs/planning/feasibility-analysis.md`, `pulse-specs/planning/sense-making.md`, `pulse-specs/analysis/business-logic-v1.1.md`.

### Slide 5 — Business Model
- **Four Transparent, Non-Tracked Revenue Streams (Zero Clickstreams / Zero Silent Data Resale):**
  1. **Pulse Plus Supporter Subscription (`PHP 79/mo` via PayMongo GCash/Maya):** Extended cloud backup history & advanced pairing comparisons — `PHP 94,800` (Y1) → `PHP 237,000` (Y2) → `PHP 521,400/yr` (Y3–Y5) → `PHP 948,000/yr` (Y6–Y10).
  2. **Audio Journal Add-On Packs (`PHP 199` one-time):** Custom rig-card exports & offline comparison templates — `PHP 11,940` (Y1) → `PHP 29,850` (Y2) → `PHP 59,700/yr` (Y3–Y5) → `PHP 99,500/yr` (Y6–Y10).
  3. **Contextual Audio Shop Sponsorships (`PHP 3,500–5,000/mo`):** Clearly disclosed non-tracked sponsorships — `PHP 126,000` (Y2) → `PHP 324,000/yr` (Y3–Y5) → `PHP 600,000/yr` (Y6–Y10).
  4. **Opt-In $k \ge 5$ Pairing Trend Reports (`PHP 24,000–30,000/yr` per brand):** Anonymized aggregated insights — `PHP 96,000/yr` (Y3–Y5) → `PHP 240,000/yr` (Y6–Y10).
- **Verified Cost & Profitability Metrics (`10%` discount rate, Conservative `5%` growth, PHP):**
  - **Year 0 Upfront Investment:** `PHP 71,000` (DTI/Barangay/Mayor/BIR registration `PHP 9,500`, Play Console & domain `PHP 3,500`, 2 Android QA devices `PHP 28,000`, brand/UI kit `PHP 15,000`, RA 10173 legal review `PHP 15,000`).
  - **Lean Cost Discipline:** Supabase & Vercel free tiers in Y1, PayMongo gateway fees (`~2.5%`), 3% non-VAT percentage tax, and part-time PH bookkeeper.
  - **Base Conservative + Default Full Salaries (from Y4):** **NPV `PHP 192,376`** (Inflows > Outflows in Year 2; sustained payback Year 9).
  - **Best Scenario — Conservative + Conventional Tech Phased Founder Pay:** **NPV `PHP 1,303,853`** (sustained payback Year 3).
- **Visual Included:** Base annual stacked revenue ramp and NPV bar (`pitch-revenue.png`).
- **Supporting Artifacts:** `pulse-specs/planning/feasibility-analysis.md`, `pulse-specs/analysis/business-requirements.md`, `pulse-specs/analysis/business-logic-v1.1.md`.

### Slide 6 — Team
- **Organization:** Pulse Audio Collective — lean **conservative MVP structure** led by proponent **Martin Benedict E. Ybas** (`martin9876543219@gmail.com`), executing the documented Business Lead and Technical Lead founder roles in-house without outsourcing core application engineering (`feasibility-analysis.md`).
- **Documented Roles & Capabilities:**
  - **Business Lead (Founder Role):** Product positioning, Philippine DTI/BIR/RA 10173 compliance coordination, community seeding in PH/SEA audio groups, audio shop sponsorships, and brand partner relations.
  - **Technical Lead (Founder Role):** Full-stack execution across 4 coordinated repositories (`pulse-specs`, `pulse-api`, `pulse-web`, `pulse-android`) using Next.js, Kotlin/SQLite, Node.js/TypeScript, and Supabase PostgreSQL (`v1.0.0` baseline schema).
- **Execution Discipline:** Multi-method verified scope (**266 UFP**, **365.0 SFP**, **281 CFP** across 16 data groups & 33 use cases), maturity-based branching (`main → beta → release → production`), weekly ISO-week build tags (`WPLS/BPLS/APLS/SPLS`), and RA 10173 privacy-by-design gates.
- **Flagged Missing Evidence:** Formal personal resumes/qualifications and co-founder biography (if a second founder joins) are not stored in `pulse-specs/` and were not fabricated.
- **Supporting Artifacts:** `pulse-specs/planning/feasibility-analysis.md`, `pulse-specs/development/git-guidelines.md`, `pulse-specs/analysis/project-estimation.md`, `pulse-specs/analysis/project-estimation-sfp.md`, `pulse-specs/analysis/project-estimation-cosmic.md`, `pulse-specs/development/skills/01_ARCHITECTURE.md`, `pulse-specs/development/skills/10_DEPLOYMENT.md`.

### Slide 7 — Call to Action
- **Headline:** *Join Pulse — Build the Honest Home for Personal Audio*
- **Three Action Paths:**
  1. **Join Early Beta:** Invite everyday personal audio hobbyists in the Philippines to log their first signal chain on Android & Web during the 2627S1 MVP rollout.
  2. **Partner With Us:** Connect verified local audio shops and brands for non-tracked contextual sponsorships and opt-in $k \ge 5$ anonymized pairing trend reports.
  3. **Back Year 0 Launch:** Support the lean **PHP 71,000** upfront launch budget covering registration, Android QA test devices, brand identity kit, and RA 10173 legal compliance review.
- **Contact Bar:** Martin Benedict E. Ybas · `martin9876543219@gmail.com`.
- **Supporting Artifacts:** `pulse-specs/analysis/business-logic-v1.1.md`, `pulse-specs/planning/feasibility-analysis.md`.

---

## Artifact Traceability Matrix

| Slide | Repository Artifacts Used | Missing Evidence Flagged |
|---|---|---|
| **1. Title & Contact** | `analysis/business-logic-v1.1.md`, `planning/sense-making.md` | None (proponent name & contact email supplied by user) |
| **2. Problem** | `planning/sense-making.md`, `analysis/business-logic-v1.1.md` | None (all claims and numbers backed by approved APA references) |
| **3. Solution** | `analysis/business-logic-v1.1.md`, `analysis/business-requirements.md`, `analysis/use-case-model.md`, `design/db-design-choices.md`, `design/db-schema/v1.0.0.sql` | Real runtime app screenshots (apps not yet coded; concept mockup clearly labeled) |
| **4. Market Opportunity** | `planning/feasibility-analysis.md`, `planning/sense-making.md`, `analysis/business-logic-v1.1.md` | External TAM/SAM industry market-size dollar figures & direct competitor share data |
| **5. Business Model** | `planning/feasibility-analysis.md`, `analysis/business-requirements.md`, `analysis/business-logic-v1.1.md` | None (all pricing, inflows, capex, and NPVs verified from `feasibility-analysis.md`) |
| **6. Team** | `planning/feasibility-analysis.md`, `development/git-guidelines.md`, `analysis/project-estimation*.md`, `development/skills/01_ARCHITECTURE.md`, `development/skills/10_DEPLOYMENT.md` | Formal resumes/qualifications (not stored in `pulse-specs/`, intentionally not fabricated) |
| **7. Call to Action** | `analysis/business-logic-v1.1.md`, `planning/feasibility-analysis.md` | None (contact email supplied by user) |
