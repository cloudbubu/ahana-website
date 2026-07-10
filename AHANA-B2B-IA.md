# AHANA — B2B Information Architecture & Redesign Framework

> **Document status:** Design specification  
> **Platform:** B2B impact commerce (B2C → B2B transition)  
> **Audiences:** Product, design, engineering, content  
> **Languages:** EN (primary) · ID · JP

---

## Table of Contents

1. [Strategic Repositioning](#1-strategic-repositioning)
2. [Navigation Architecture](#2-navigation-architecture)
3. [Homepage Architecture](#3-homepage-architecture)
4. [Services Architecture](#4-services-architecture)
5. [Marketplace Architecture](#5-marketplace-architecture)
6. [Impact Architecture](#6-impact-architecture)
7. [Brand & Partner Architecture](#7-brand--partner-architecture)
8. [About / Company Architecture](#8-about--company-architecture)
9. [Insights / Content Architecture](#9-insights--content-architecture)
10. [Multilingual Architecture](#10-multilingual-architecture)
11. [AI & Technology Layer](#11-ai--technology-layer)
12. [User Journeys](#12-user-journeys)
13. [Security & Data Considerations](#13-security--data-considerations)
14. [Visual Identity & Design Tokens](#14-visual-identity--design-tokens)
15. [Implementation Sequence](#15-implementation-sequence)

---

## 1. Strategic Repositioning

AHANA transitions from a B2C lifestyle marketplace to a **B2B impact commerce platform**.

> **Positioning statement:** AHANA is the trusted procurement and supply chain partner for businesses that want their spend to create measurable social and environmental impact — across Southeast Asia and beyond.

### 1.1 Three Primary B2B Audiences

| Audience | Core Need | Primary Entry Point |
|---|---|---|
| **Corporate procurement teams** | Sustainable, artisan, and ethical products for gifting, events, and office supply chains | Services → B2B Procurement |
| **ESG / CSR departments** | Verified impact data, SDG alignment, and reportable outcomes tied to procurement | Impact → SDG Framework |
| **Supply chain & sourcing consultants** | Geographic expertise and vetted producer networks in Indonesia and the broader region | Services → Supply Chain Advisory |

### 1.2 B2C → B2B Transition Map

| Current B2C Element | B2B Equivalent |
|---|---|
| Hero product/season slider | Mission statement + impact photography hero |
| Category grid | Impact areas grid |
| Brand logo strip | Verified impact partner directory |
| Product grid (price-forward) | SDG-filtered procurement catalog |
| Add to cart | Add to procurement brief |
| Guest checkout | Corporate account / RFQ flow |
| About Us (single page) | Vision/Mission/Values + Team + Story (separate pages) |
| Blog (general) | Insights: case studies, reports, thought leadership |
| Instagram feed | Impact metrics / proof section |
| No services layer | Three service pillars: Procurement, Supply Chain Advisory, ESG Support |
| No AI layer | SDG-aware search + rule-based recommendations (V1) |
| Static inventory | Middleware-connected live stock (V2) |

### 1.3 Visual Identity

- **Photography:** Editorial-grade. Real photographs of artisans at work, entrepreneurs in their communities, products in context. **No stock imagery.**
- **SDG colour palette:** Used as a subtle accent system — not decorative, always meaningful.
- **Typography:** Refined, spacious, legible at all sizes. No display or decorative typefaces.
- **UI tone:** Clean, minimalistic. Confidence through restraint. No promotional clutter.

---

## 2. Navigation Architecture

### 2.1 Primary Navigation

```
AHANA [Logo]
├── Impact
│   ├── Our Mission
│   ├── Impact Areas
│   ├── SDG Framework
│   └── Impact Reports
├── Services
│   ├── B2B Procurement
│   ├── Supply Chain Advisory
│   └── ESG Support
├── Marketplace
│   ├── Browse by SDG
│   ├── Browse by Category
│   ├── Browse by Region
│   └── Impact Partners & Brands
├── About
│   ├── Vision, Mission & Values
│   ├── Our Story
│   ├── Team
│   └── Press & Media
├── Insights
│   ├── Blog & Articles
│   ├── Case Studies
│   └── Reports & Resources
└── Partner With Us   ← Primary CTA — always visible, never deprioritised
```

### 2.2 Utility Navigation (Top Bar)

| Element | Spec |
|---|---|
| Language switcher | EN \| ID \| JP |
| Currency | IDR / USD — add USD for international corporate buyers |
| Search | AI-powered, SDG-aware semantic search |
| Account | Corporate Login / Request Access |
| Contact shortcut | WhatsApp icon / Contact link |

> **Design rule:** "Partner With Us" must appear in the primary nav on every page at every viewport. It is not a footer link and must not be deprioritised on inner pages.

---

## 3. Homepage Architecture

The homepage functions as a **mission statement and proof point**, not a product catalog. No pricing, no cart, no promotional slider.

### Section 1 — Hero (Full Viewport)

- Full-width editorial photography: artisans, communities, entrepreneurs
- Headline: B2B value proposition in one sentence
- Sub-headline: clarifies the impact layer
- Two CTAs:
  - `Explore Procurement Solutions` → `/services/procurement`
  - `Browse by SDG` → `/marketplace`
- Multilingual: hero text renders in EN / ID / JP based on locale

### Section 2 — Impact Numbers Bar

A clean horizontal band, dynamically pulled from CMS, updated periodically.

| Metric | Example |
|---|---|
| Artisan producers supported | 340+ |
| Verified impact partners | 86 |
| SDGs actively addressed | 9 |
| Provinces / regions covered | 18 |
| Tonnes of sustainable materials sourced | 2,400t |

### Section 3 — Impact Areas

Four full-width tiles. Each: photography + one-line description + link to full Impact Area page.

1. Artisan Economy & Traditional Craft
2. Sustainable Materials & Circular Practices
3. Women's Economic Empowerment
4. Community Resilience & Rural Livelihoods

### Section 4 — Three Service Pillars

Clean card layout. Icon + title + one-sentence description + CTA.

| Card | Tagline | CTA destination |
|---|---|---|
| B2B Procurement | Source with Purpose | `/services/procurement` |
| Supply Chain Advisory | Build Responsible Supply Chains | `/services/supply-chain-advisory` |
| ESG Support | Report What Matters | `/services/esg-support` |

### Section 5 — SDG Product Explorer (Teaser)

- Headline: *"Find products aligned to your ESG priorities."*
- Filter chips: SDG 1 / SDG 5 / SDG 8 / SDG 12 / SDG 15
- Selecting a chip loads a filtered 4-product preview grid
- Full link: `Explore Marketplace →` → `/marketplace`

### Section 6 — Impact Partner Showcase

- **Not a logo strip.** Curated grid of 6–8 featured partners.
- Each card: brand photo (artisan or product), brand name, one-line verification rationale, link to brand page
- Explicit statement: *"We verify every partner against our Impact Standards — fair trade, traceable sourcing, community benefit, and SDG alignment."*

### Section 7 — Case Study / Proof Section

One featured case study:
- Corporate buyer type + procurement challenge + AHANA solution + impact generated
- Editorial photography + pull quote
- Quantified outcomes (units, producers, SDGs, provinces)
- Link to full case study

### Section 8 — Vision, Mission & Values Strip

Full-width editorial section. Dark or natural-toned background. Three elements laid out typographically. Clean and confident — no decorative elements.

### Section 9 — Insights Preview

Three latest cards from `/insights`. Topic mix: supply chain transparency, ESG reporting trends, artisan economy, regional sustainability.

### Section 10 — Partner With Us CTA

Full-width. Headline: *"Ready to align your procurement with purpose?"*

Two paths:
- `Request a Procurement Consultation` → `/services/procurement#brief`
- `Explore the Marketplace` → `/marketplace`

### Section 11 — Footer

| Zone | Content |
|---|---|
| Left | AHANA logo + one-line mission statement + social links |
| Centre columns | Services \| Marketplace \| About \| Insights \| Legal |
| Right | Language switcher \| Contact details \| Newsletter (*"Subscribe for Impact Insights"*) |
| Bottom bar | Certifications, SDG badge, privacy policy, copyright |

---

## 4. Services Architecture

### 4.1 B2B Procurement — `/services/procurement`

**Purpose:** Convert corporate buyers, event planners, and business gifting teams.

**Page structure:**

1. **Hero** — *"Procurement That Creates Impact"*
2. **Who This Is For** — Three buyer personas with icons:
   - Corporate Gifting Teams
   - Event Organizers
   - Sustainable Office Procurement
3. **How It Works** — 4-step visual process flow:
   ```
   Brief  →  Curated Selection  →  Verified Sourcing  →  Delivery + Impact Report
   ```
4. **Minimum Order / Custom Orders** — Honest MOQ information, lead times, customisation options
5. **Categories Available** — Filterable grid with SDG tags
6. **Client Logos / Case Studies** — Social proof from existing corporate clients
7. **FAQ** — Common B2B procurement questions
8. **CTA** — *"Submit a Procurement Brief"* → structured intake form (not a generic contact form)

**Procurement Brief intake form fields:**

| Field | Input type |
|---|---|
| Company name | Text |
| Contact name | Text |
| Email | Email |
| Phone / WhatsApp | Tel |
| Country | Select |
| Event / occasion type | Select: Corporate Gifting, Event/Conference, Office Procurement, CSR Initiative |
| Budget range (IDR or USD) | Text |
| Quantity required | Text |
| Preferred SDG focus | Select: SDG 1 / 5 / 8 / 12 / 15 / No preference — let AHANA curate |
| Delivery timeline | Text |
| Special requirements | Textarea |
| How did you hear about AHANA? | Select |

> **Design rule:** The SDG focus field should default to *"No preference — let AHANA curate"* for event planner and gifting personas. The structured form — not a generic contact form — is itself a trust signal.

---

### 4.2 Supply Chain Advisory — `/services/supply-chain-advisory`

**Purpose:** Position AHANA as a geographic expert and ethical supply chain consultant for businesses entering or expanding in Southeast Asia, with particular depth in Indonesia.

**Page structure:**

1. **Hero** — *"Navigate Responsible Sourcing in Southeast Asia"*
2. **Our Expertise** — Narrative on AHANA's on-ground presence and regional knowledge. Geographic focus visualised — illustrated or interactive map of 18 provinces covered (Sulawesi, Kalimantan, Java, Bali, NTT, Papua, etc.)
3. **Service Offerings** — Three tiers:
   - Producer Scouting & Vetting
   - Traceability & Certification Support
   - Sustainable Sourcing Strategy
4. **Methodology** — How AHANA vets producers. Five criteria:
   - Fair wages vs. regional benchmarks
   - Material traceability (evidence-based, not stated)
   - Community benefit (income distribution, cooperative structure)
   - Environmental practice (waste, chemicals, land, water)
   - SDG alignment (UNDP methodology, target-level)
5. **Impact Evidence** — Producers vetted, communities reached, materials traced
6. **Inquiry CTA** — *"Start a Supply Chain Conversation"* → consultative form with project type and scope fields

> **Design rule:** The province map is the highest-value trust asset for the supply chain consultant persona. Province-level specificity (Sulawesi, Kalimantan, NTT, Papua) signals actual field presence. A decorative placeholder map is immediately spotted and damages credibility. Methodology must be written with practitioner precision — not marketing copy.

---

### 4.3 ESG Support — `/services/esg-support`

**Purpose:** Serve ESG/CSR teams who need their procurement to be reportable, SDG-aligned, and audit-ready.

**Page structure:**

1. **Hero** — *"Make Your Impact Measurable"*
2. **The Problem We Solve** — ESG teams struggle to connect procurement decisions to verified impact outcomes. AHANA provides the evidence chain between spend and story.
3. **What We Provide:**
   - SDG-tagged procurement with verified producer data
   - Impact reports per purchase/project
   - Third-party verification partnerships
   - Integration support for ESG reporting tools (GRI, UNGC, TCFD, SASB)
4. **Reporting Sample** — Preview/mockup of impact report format. Designed to look like something an auditor would accept.
5. **SDG Alignment Matrix** — Visual showing which SDGs AHANA's product categories and producer communities address, at target level not goal level
6. **CTA** — *"Request an ESG Procurement Assessment"*

> **Design rule:** Language precision is non-negotiable for this persona. *"We support SDG 5"* must become *"We address SDG target 5.1 — end discrimination — through verified women-led cooperatives."* Every claim traceable to a specific target, not just a goal number.

---

## 5. Marketplace Architecture

**URL:** `/marketplace`

The marketplace is not removed — it is repurposed. Products are **procurement catalog items**, not impulse purchases. The UI must reflect this distinction at every level.

> **Reference implementation:** `ahana_demo.html` — the logic and look-and-feel for the marketplace follows this file. Key patterns are documented in full below.

---

### 5.1 Design Tokens (from demo reference)

**Base palette:**

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#faf7f1` | Page background — warm parchment |
| `--card` | `#ffffff` | Card surfaces |
| `--ink` | `#1a1a1a` | Primary text |
| `--muted` | `#6b6b6b` | Labels, captions, secondary text |
| `--line` | `#e6e1d8` | Borders, dividers |
| `--accent` | `#6b4f2a` | Primary brand — rich brown |
| `--accent2` | `#c69963` | Secondary accent — warm gold |
| `--hi` | `#fff7e0` | Highlight / hover state |
| `--good` | `#3d7a4a` | Impact indicators, positive states |
| `--warn` | `#bf8b2e` | Warning / caution |

**SDG colour system:**

| SDG | Hex | CSS variable |
|---|---|---|
| SDG 5 — Gender Equality | `#ff3a21` | `--sdg5` |
| SDG 8 — Decent Work | `#a21942` | `--sdg8` |
| SDG 10 — Reduced Inequalities | `#dd1367` | `--sdg10` |
| SDG 12 — Responsible Consumption | `#bf8b2e` | `--sdg12` |
| SDG 1 — No Poverty | `#e5243b` | — |
| SDG 15 — Life on Land | `#56c02b` | — |
| SDG 14 — Life Below Water | `#26bde2` | — |
| SDG 17 — Partnerships | `#19486a` | — |

SDG pill badges render in their respective colour when active (`.on` class). Inactive pills: white background, `--line` border.

---

### 5.2 Filter Bar

**Position:** Sticky below the main navbar. Visible at all times while browsing.

```
[ 🔍 Search: linen / batik / SDG 8… ]

Category:  [ All ]  [ Tops ]  [ Bottoms ]  [ Dresses ]  [ Outerwear ]
SDG:       [ All SDGs ]  [ SDG 5 ]  [ SDG 8 ]  [ SDG 10 ]  [ SDG 12 ]

Advanced:  [ Region ▾ ]  [ Material ▾ ]  [ Certification ▾ ]  [ MOQ ▾ ]
```

**Full filter taxonomy:**

| Filter | Options |
|---|---|
| SDG | Multi-select, SDG 1–17, only relevant ones active |
| Region of origin | Province / island: Java, Bali, Sulawesi, Kalimantan, NTT, Flores, Papua, etc. |
| Product category | Textiles & Apparel, Ceramics & Homewares, Food & Beverage, Wellness & Beauty, Jewellery, Stationery, Art & Décor, Custom Bundles |
| Material type | Natural fibre, Recycled, Upcycled, Organic, Agroforestry |
| Certification | Fair Trade, Organic, Rainforest Alliance, B-Corp aligned |
| Minimum order quantity | Single unit / Bulk 50+ / Custom MOQ |

**Filter behaviour (from demo):**

- Category pills and SDG pills are independent filter groups, each mutually exclusive within their group
- Search input filters against a pre-built lowercase string: `item_name + category + cooperative + region + sdg_tags` — all concatenated as `dataset.search`
- Unmatched cards receive `.hidden` class — no DOM re-render, CSS toggle only
- Active SDG pills render in their SDG brand colour (e.g. `.pill.sdg8.on { background: var(--sdg8) }`)

---

### 5.3 Product Grid

**Layout:** 4 columns desktop → 3 at 1080px → 2 at 760px

**Card structure:**

```
┌─────────────────────────────────┐
│  [SDG badge]  [SDG badge]       │  ← absolute top-left, on photo zone
│                                 │
│     [Product emoji / photo]     │  ← 160px height
│   bg: linear-gradient(135deg,   │
│       #f7eeda, #ede1c5)         │
│                                 │
├─────────────────────────────────┤
│  Product Name              700  │
│  Cooperative · Region      muted│
│                                 │
│  $Price              MOQ N units│  ← price: --accent; MOQ: muted right-aligned
│                                 │
│  🌿 N h fair-wage labor / unit  │  ← --good colour, tinted bg badge
└─────────────────────────────────┘
```

**Card interactions:**
- Hover: `transform: translateY(-3px)` + `box-shadow: 0 8px 22px rgba(0,0,0,.08)` + border to `#d4ccba`
- Click: navigate to product detail page

**B2B additions over demo baseline:**
- `Add to Procurement Brief` — primary CTA button
- `♡ Add to Sourcing Wishlist` — secondary action
- `Request Bulk Quote` — link for items above MOQ threshold

---

### 5.4 Product Detail Page

**Layout:** 2-column grid — product media panel left, tabbed data panel right.

#### Left panel — Product media

```
┌─────────────────────────────────┐
│                                 │
│     [Product emoji / photo]     │  ← 360px height, gradient bg
│                                 │
├─────────────────────────────────┤
│  Product Name                   │
│  SKU · Category · Cooperative, Region   ← sub, muted, 13px
│                                 │
│  [SDG 5 Gender Equality]        │  ← full SDG name in badge
│  [SDG 8 Decent Work]            │
│                                 │
│  $Price                         │  ← 26px, --accent
│  MOQ N units                    │  ← muted, 12px
│                                 │
│  🧵 N h fair-wage labor · made by [Cooperative]
│                                 │
│  [Qty ____]  [Add to Brief]  [← Keep browsing]
└─────────────────────────────────┘
```

#### Right panel — 4 data tabs

**Tab 1 — 📈 Sales Trend**

90-day daily sales bar chart, rendered client-side from `daily_sales.csv`:

- Weekday bars: `--accent` (`#6b4f2a`)
- Weekend bars: `--accent2` (`#c69963`)
- 7-day moving average: dashed line overlay (`#a89d80`)
- Y-axis: 5 gridlines at 0/25/50/75/100% of `yMax`
- X-axis: date labels every 15 points + final date
- Tooltip: `<title>` on each bar — date, qty, weekend flag
- Summary stats row below chart:
  - Total units (90-day)
  - Units / day average
  - Weekend lift % — green if positive, red if negative
  - Linear trend (units / month) — green/red by sign

**Tab 2 — 🔮 7-Day Forecast**

Method: lag-7 (same day-of-week, prior week) + linear trend term.

- Chart: last 30 days history (solid line, `--accent`) + 7-day forecast (dashed, `--accent2`)
- Dashed vertical separator at history/forecast boundary with *"↓ forecast"* label
- Weekend data points: larger radius (3.5px vs 2.5px), dark stroke
- Summary stats: next 7-day total, next Saturday forecast value, trend slope

**Tab 3 — 💡 Frequently Bought Together**

Co-purchase recommendations computed live from `transactions.csv`:

- **Algorithm:** For each customer who bought item A, P(B|A) = customers who bought both ÷ customers who bought A. Ranked by P(B|A).
- **Display:** Top 3 recommendations as mini-cards — photo, name, buy-back rate %, price, cooperative
- **Supporting table:** Full ranked co-buy matrix with count and P(B|A) for every item pair (*"Why these picks?"* — transparency for B2B buyers)
- Clicking a recommendation navigates to that product's detail page

**Tab 4 — 🤲 Maker**

Left side — Cooperative profile:
- Cooperative name + `story_short` narrative
- Factbox table:
  - Region / Country
  - Artisan count
  - Audit status + date (green `●` for passing status)
  - Certifications as pill badges (Fair Trade, GOTS, Rainforest Alliance, etc.)
  - Producer ID in monospace

Right side — SVG minimap (400×220px, background `#e8dfca`):
- All producer locations plotted as dots from `lat`/`lon` in `producers.csv`
- Target producer: larger dot (r=6) in `--sdg8`, name label
- All other producers: smaller dot (r=3.5) in `--accent`
- Grid lines at 2° intervals, `#dccfa9`
- Footnote: *"Coordinates from producers.csv (lat/lon)"*

Below map — *"Other items from the same cooperative"* mini-grid (sibling products from same `producer_id`)

---

### 5.5 Sourcing Wishlist (B2B cart)

Slide-in drawer from the right (380px wide, full viewport height). Opens on cart icon click; closes on ×, scrim click, or `ESC`.

```
┌──────────────────────────┐
│  ×                       │
│  Your Sourcing Brief     │
│                          │
│  [Icon]  Item name       │
│          [Cooperative]   │
│          [Qty input] [×] │
│  ────────────────────    │
│  [Icon]  Item name  ...  │
│                          │
├──────────────────────────┤
│  Units           N       │
│  Artisan hours   N       │  ← running tally across all items
│  Cooperatives    N       │
│  Est. amount     $N      │
│                          │
│  Primary SDGs            │
│  [SDG 5]  [SDG 8]        │
│                          │
│  [ Get a Formal Quote → ]│  ← maps to /services/procurement#brief
└──────────────────────────┘
```

> **Design rule:** The cart summary's **artisan hours counter** and **SDG tally** are the key B2B differentiators over a standard e-commerce cart. They make impact visible before commitment, reinforcing the value proposition at the highest-intent moment in the funnel.

---

### 5.6 Product Detail — Extended B2B Sections

In addition to the 4-tab data panel from the demo, B2B product detail pages include:

- **Materials & sourcing transparency** — origin of all primary materials, processing method, certification status. Provenance must be evidenced, not stated.
- **SDG impact breakdown** — *"By purchasing this product, you support..."* with specific SDG target names (not goal numbers) and metrics
- **Brand profile snippet** — cooperative photo, short story, verification badge, link to full brand profile
- **Quantity & customisation options** — MOQ, bulk pricing tiers, custom branding availability, lead time
- **`Add to Procurement Brief`** — primary conversion action
- **Related products** — V1: rule-based by SDG and region; V2: ML-based

---

## 6. Impact Architecture

### 6.1 Impact Areas — `/impact/areas`

Four deep-content pages, one per domain. Each page:

- Immersive editorial photography (full-width, no stock)
- Narrative on the specific problem AHANA addresses in this domain
- Producer / brand spotlights within the domain
- SDGs addressed — at target level, not goal level
- Quantified metrics and evidence
- Links to relevant products and brand profiles

| Domain | Primary SDG |
|---|---|
| Artisan Economy & Traditional Craft | SDG 8.3 — Decent work and livelihoods |
| Sustainable Materials & Circular Practices | SDG 12.2 — Sustainable use of natural resources |
| Women's Economic Empowerment | SDG 5.1 — End discrimination against women |
| Community Resilience & Rural Livelihoods | SDG 1.2 — Poverty reduction |

---

### 6.2 SDG Framework Page — `/impact/sdg-framework`

A visual, educational page. Not a list — a narrative. Answers: *"How does buying from AHANA connect to the Global Goals?"*

**Methodology must cover:**

1. **Producer-level mapping** — Each producer assessed at SDG target level using UNDP Business and SDG framework. Not goal-level ("we support SDG 5") — target-level ("we address SDG 5.1").
2. **Evidence-based verification** — SDG tags require documentation, site visits, certifications, or community data. Self-reported claims without evidence are not accepted.
3. **Purchase-to-outcome attribution** — SDG impact attributed per order (producers + quantities involved), not averaged across the platform.
4. **Reporting output** — Impact reports formatted to GRI Standards, UN Global Compact, TCFD, and SASB. Designed to go directly into client ESG disclosures.

**SDGs AHANA currently addresses:**

| SDG | Focus area |
|---|---|
| 1 — No Poverty | Rural producer income |
| 5 — Gender Equality | Women-led cooperatives |
| 8 — Decent Work | Fair wages, artisan employment |
| 10 — Reduced Inequalities | Geographic equity |
| 11 — Sustainable Cities | Urban craft economies |
| 12 — Responsible Consumption | Circular materials |
| 14 — Life Below Water | Coastal fishing communities |
| 15 — Life on Land | Agroforestry, forest protection |
| 17 — Partnerships | Multi-stakeholder networks |

---

### 6.3 Impact Reports — `/impact/reports`

- Downloadable annual and bi-annual impact reports
- **Gated with email capture** for B2B lead generation
- Gate fields: work email, company name, reporting framework (GRI / UNGC / TCFD / Internal / Not yet defined)
- Reports demonstrate aggregate procurement outcomes for corporate clients
- Format: PDF, white-labelable sections for direct inclusion in client ESG disclosures

---

## 7. Brand & Partner Architecture

### 7.1 Brand Profile Pages — `/brands/[brand-name]`

Not a logo page. Each impact partner gets a full profile:

| Section | Content |
|---|---|
| Photography | Artisan at work, product, community — no stock |
| Founding story | Brief, honest, first-person where possible |
| Geographic origin | Province, island, producer community |
| Materials & methods | Specific materials, process, certifications held |
| SDG contributions | Target-level SDG tags with evidence basis |
| AHANA verification | Status + specific criteria met |
| Featured products | Linked product cards |
| Inquiry CTA | Link to procurement brief form |

---

### 7.2 Impact Partner Directory — `/partners`

- Filterable grid of all verified brands
- Filters: SDG, region, product category, certification
- Each card: brand photo, name, SDG tags, region
- **Explicit positioning:** This is a curated, verified network — not an open marketplace. Curation criteria are published and transparent.

---

## 8. About / Company Architecture

### 8.1 Vision, Mission & Values — `/about/vision`

Standalone, content-rich page — not a sidebar. Primary destination for ESG teams doing vendor due diligence on AHANA.

| Section | Spec |
|---|---|
| Vision | Long-form aspirational statement |
| Mission | Operational statement |
| Values | 4–6 core values, each with a brief narrative |
| Founding story | Brief, honest, personal |

> **Design rule:** This page serves the ESG Officer persona and requires the same rigour as the SDG Framework page. It is a conversion page, not a brand page.

---

### 8.2 Our Story — `/about/story`

Narrative on AHANA's origins: what gap it addresses, who founded it, why. Honest and specific — no generic mission-statement language.

### 8.3 Team — `/about/team`

Photography and bios of key team members. Builds trust with corporate buyers evaluating a new procurement partner. Include languages spoken — relevant for regional trust signals (especially for ID and JP markets).

### 8.4 Press & Media — `/about/press`

Media coverage, awards, certifications, third-party recognition. B2B buyers use this page for supplier due diligence before internal approval.

---

## 9. Insights / Content Architecture

### 9.1 Blog & Articles — `/insights/blog`

Category-tagged thought leadership:
- Supply chain transparency
- SDG procurement
- Artisan economy
- Indonesia & SEA sustainability
- ESG reporting

**Primary function:** SEO layer and inbound discovery for B2B audience.

---

### 9.2 Case Studies — `/insights/case-studies`

Highest-value content for B2B conversion. Each case study:

| Field | Requirement |
|---|---|
| Client type | e.g. Technology company, Jakarta, 600 employees |
| Challenge | The specific procurement or ESG problem |
| AHANA solution | Which service, what was sourced |
| Impact outcome | Quantified: units, producers, SDGs, provinces |
| Procurement volume | Honest numbers |
| Pull quote | Named client representative |

> **Design rule:** These are proof, not promotion. No superlatives. Numbers only.

---

### 9.3 Reports & Resources — `/insights/resources`

Email-gated downloadables for lead capture:

| Type | Example titles |
|---|---|
| Sector guides | Indonesia Sustainable Sourcing Guide — Entry Playbook |
| Procurement checklists | SDG Procurement Checklist for Corporate Buyers |
| ESG templates | ESG Reporting Templates for Procurement Teams |
| Regional guides | Flores Agroforestry Sourcing Guide |

---

## 10. Multilingual Architecture

**Three languages:** English (primary) · Bahasa Indonesia · Japanese

### 10.1 Content Parity by Section

| Section | EN | ID | JP |
|---|---|---|---|
| Homepage | Full parity at launch | Full parity at launch | Full parity at launch |
| Services pages | Full | Full | Full |
| Product catalog | Full | Titles + descriptions | Titles + descriptions |
| Brand profiles | Full | Key fields (name, mission, SDG tags) | Key fields |
| Blog / Insights | Primary | Translated highlights | Translated highlights |

### 10.2 Language-Specific Considerations

| Language | Target audience | Notes |
|---|---|---|
| **English** | International corporate buyers, ESG consultants, global NGOs | Primary. All content originates here. |
| **Japanese** | Japanese corporations with CSR/ESG mandates; interest in SEA artisan goods | **Highest-value secondary market.** Phase 2 priority. Japanese corporate buyers expect elevated formality — consider a more formal inquiry pathway variant. |
| **Bahasa Indonesia** | Domestic Indonesian corporate procurement, government-adjacent buyers | Phase 3, after JP. |

### 10.3 Technical Requirements

- WPML plugin — license must be active and current before B2B relaunch
- `hreflang` tags correctly configured on all pages for SEO
- Currency: IDR for ID locale; USD for EN and JP
- Language-specific CTA variants (especially JP)

---

## 11. AI & Technology Layer

### 11.1 V1 — Launch

| Feature | Specification |
|---|---|
| **SDG-based product filtering** | Rule-based tagging. Every product manually tagged by AHANA team at target level using UNDP methodology. Filters surface prominently in marketplace (see §5.2). |
| **AI-powered search** | Semantic search — understands intent beyond keyword match. Query *"sustainable gifts for corporate events"* returns SDG-tagged products relevant to that use case, not literal keyword hits. |
| **Smart product recommendations** | Rule-based: *"products from the same region"*, *"products supporting the same SDG"*, *"frequently sourced together in bulk orders."* Uses co-purchase matrix from transactions data (see §5.4 Tab 3). |
| **Procurement brief assistant** | Guided form with conditional logic — helps buyers articulate their brief clearly before submission. Reduces back-and-forth with AHANA team. |

### 11.2 V2 — Post-Launch

| Feature | Specification |
|---|---|
| **Middleware stock integration** | Real-time inventory data from AHANA's backend connected via middleware API layer. Product availability reflects live stock. Prevents curating procurement lists from out-of-stock items. |
| **ML-based recommendation engine** | Trained on procurement history, SDG preferences, and buyer profile data. Surfaces relevant products, brands, and bundles based on what similar corporate buyers have sourced. |
| **Data scraping layer** | Automated monitoring of producer certifications, news coverage of partner brands, SDG indicator databases, and regional sustainability indices — keeps impact claims current and verifiable. |
| **Impact attribution engine** | Maps each purchase to specific SDG indicators. Generates automated per-purchase impact reports formatted for direct inclusion in corporate ESG disclosures. |

---

## 12. User Journeys

### Journey 1 — Corporate Procurement Manager

```
Homepage
  → Services / Procurement
    → Browse by SDG (Marketplace)
      → Product Detail (artisan story + SDG tags)
        → Add to Procurement Brief
          → Submit Brief (structured intake form)
            → AHANA follow-up within 48h
              → Custom quote
                → Order confirmed
                  → Delivery + impact report
```

| | |
|---|---|
| **Conversion point** | Submit Procurement Brief form |
| **Outcome** | Products delivered + purchase-specific SDG impact report ready for ESG disclosure |
| **Steps to convert** | 9 |
| **Key friction points** | Follow-up >48h kills trust; generic contact form signals non-specialist; SDG claims not evidenced causes drop at product detail |

---

### Journey 2 — ESG / CSR Officer

```
Homepage
  → Impact
    → SDG Framework (methodology review)
      → Services / ESG Support
        → Download impact report sample (email-gated)
          → Request ESG Procurement Assessment
            → Onboarded as ESG client
```

| | |
|---|---|
| **Conversion point** | ESG Assessment request form |
| **Outcome** | Ongoing procurement relationship with quarterly SDG attribution reports for GRI/UNGC/TCFD disclosure |
| **Steps to convert** | 6 |
| **Key friction points** | Vague SDG language causes immediate exit; no sample report to evaluate; assessment scope unclear in CTA |

---

### Journey 3 — Supply Chain Consultant

```
Homepage
  → Services / Supply Chain Advisory
    → Geographic focus section (province map)
      → Vetting Methodology
        → Submit advisory inquiry
          → Discovery call → engagement begins
```

| | |
|---|---|
| **Conversion point** | Consultative inquiry form |
| **Outcome** | Discovery call booked; advisory engagement scoped and contracted |
| **Steps to convert** | 5 |
| **Key friction points** | Decorative map with no data signals; methodology written as marketing copy not practitioner content; generic contact form undermines B2B advisory positioning |

---

### Journey 4 — Event Planner

```
Homepage
  → Services / Procurement ("Event Organizers" persona tile)
    → SDG Marketplace (filtered: category + MOQ)
      → Build Sourcing Wishlist
        → Submit Procurement Brief (occasion type: Event)
          → AHANA event pack quote within 48h
            → Event fulfilled + impact summary for event program
```

| | |
|---|---|
| **Conversion point** | Procurement Brief form (Event type) |
| **Outcome** | Curated artisan merchandise, custom branding, impact summary page for event program |
| **Steps to convert** | 7 |
| **Key friction points** | No events persona visible on procurement page; MOQ filter absent or buried; wishlist not available (only add-to-cart); 48h SLA miss is fatal for time-pressured event planners |

---

## 13. Security & Data Considerations

> These are **immediate actions** required before any B2B relaunch. They are not roadmap items.

| Issue | Required action | Priority |
|---|---|---|
| **PII in GTM dataLayer** | Remove full customer billing name, shipping address, email, and phone from HTML source. Replace with anonymised or hashed identifiers only. This is a GDPR / PDPA violation. | 🔴 Critical |
| **Broken Instagram token** | Rotate the token or remove the Instagram feed zone entirely. Silent failure in production is unacceptable. | 🔴 High |
| **WooCommerce Coming Soon mode** | Confirm whether this is intentional or accidentally left active. Exit before relaunch. | 🟡 Medium |
| **WPML license** | Review and renew if needed. Multi-language must be active and current for B2B relaunch. | 🟡 Medium |
| **Brand partner audit** | No brand should appear on the public B2B site without a current, active AHANA relationship. Stale listings directly damage verification credibility. | 🟡 Medium |

---

## 14. Visual Identity & Design Tokens

### 14.1 Full Token Reference

| Token | Hex | Context |
|---|---|---|
| Background | `#faf7f1` | Page background — warm parchment |
| Card | `#ffffff` | Card and panel surfaces |
| Ink | `#1a1a1a` | Primary body text |
| Muted | `#6b6b6b` | Labels, captions, secondary text |
| Line | `#e6e1d8` | Borders, dividers, separators |
| Accent (brown) | `#6b4f2a` | Primary brand — rich brown (marketplace) |
| Accent 2 | `#c69963` | Secondary accent — warm gold |
| Highlight | `#fff7e0` | Hover states, subtle backgrounds |
| Accent dark (green) | `#1b4332` | Hero sections, values strip |
| Accent mid (green) | `#2d6a4f` | SDG accent system, CTAs |
| Positive | `#3d7a4a` | Impact indicators, positive stats |
| Warning | `#bf8b2e` | Caution, warn states |

### 14.2 Typography Scale

| Level | Size | Weight | Usage |
|---|---|---|---|
| Display / H1 | `clamp(2rem, 5vw, 4rem)` | 700 | Hero headlines |
| H2 | `clamp(1.5rem, 3vw, 2.5rem)` | 700 | Section headings |
| H3 | `1.25rem` | 600 | Card titles, sub-sections |
| Eyebrow | `0.75rem` | 600 | Section labels, uppercase, letter-spaced |
| Body | `1rem / 1.6` | 400 | Paragraph text |
| Caption | `0.8rem` | 400–500 | Supporting text, metadata |
| Data | monospace | 600 | Producer IDs, codes, numeric data |

### 14.3 Photography Direction

| | |
|---|---|
| **Always** | Artisans at work, entrepreneurs in their communities, products in natural context, human faces visible, craft process visible |
| **Never** | Stock imagery, staged lifestyle photography, diversity-washing composites, generic "hands holding product" shots |
| **Style** | Editorial-grade, natural light, authentic setting |
| **SDG palette in UI** | Subtle accent system in interface elements — never imposed on photography |

---

## 15. Implementation Sequence

Designed for incremental delivery. Ship in this order:

### Phase 1 — Core B2B Platform

- [ ] Resolve all security issues (§13) before any public launch
- [ ] Homepage — all 11 sections
- [ ] Services pages: Procurement, Supply Chain Advisory, ESG Support
- [ ] Impact section: Areas, SDG Framework
- [ ] SDG Marketplace — V1: filtering, product cards, SDG tags, sourcing wishlist
- [ ] About section: Vision/Mission/Values, Story, Team

### Phase 2 — Content & Trust Layer

- [ ] Case studies — minimum 3 at launch
- [ ] Brand profile pages for all active verified partners
- [ ] Impact partner directory
- [ ] Email-gated impact report download
- [ ] Insights / blog — minimum 6 articles at launch
- [ ] Japanese language parity (EN → JP)

### Phase 3 — Intelligence & Scale

- [ ] Middleware stock integration
- [ ] ML-based recommendation engine
- [ ] Impact attribution engine (automated per-purchase reports)
- [ ] AI-powered semantic search
- [ ] Bahasa Indonesia language parity

---

> *This document is the authoritative IA specification for the AHANA B2B platform redesign. All page structures, navigation decisions, content rules, and design tokens in this document take precedence over prior B2C documentation.*
