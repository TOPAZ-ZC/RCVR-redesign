# RCVR Supplements — Master Brand, UI Component & Commerce Style Guide (v2.3)

**Version:** 2.3 (Complete Visual, Voice, Audience, Compliance & Conversion Canon — Electric Citrus-Bloom · Zero Red)  
**Date:** December 13, 2026  
**Brand:** RCVR Supplements (`www.drinkrcvr.com`) · Austin, TX  
**Scope:** Complete Multi-Page Storefront (`index.html`, `shop.html`, `science.html`, `story.html`, `guarantee.html`, `contact.html`), Mobile (`390×844`), Slide-Out Cart Drawer, Email, Paid Social & Packaging-to-Web Parity.

---

## 1. Brand North Star & 70 / 22 / 8 Rhythm

**Brand Essence:** *Train hard today. Feel ready tomorrow.*  
RCVR pairs clinical sports nutrition credibility with warm, inviting, gender-neutral energy—moving completely off aggressive crimson red into the brightness already living on RCVR’s Sour Apple and Mango packaging, completed by Raspberry Pink.

- **70% Warm Alabaster & Crisp White (`#FAF8F4` / `#FFFFFF`):** Sunlit, open editorial breathing room.
- **22% Soft Graphite Slate (`#171B22` / `#202630`):** Modern athletic focal anchors (never brutal `#000`).
- **8% Electric Citrus-Bloom Tri-Accent (`#7AE82E` · `#FFA62B` · `#FF4D8D`):** Disciplined conversion energy—never competing:
  - **Electric Apple (`#7AE82E`):** Primary conversion CTAs (`Start Recovering`, `Add to Bag`, `Secure Checkout`).
  - **Solar Mango (`#FFA62B` / `#FFB347`):** Hero proof stats (`5g · 0g · 10 cal · 30-Day`), star ratings, and `FULL DOSE` status badge.
  - **Raspberry Pink (`#FF4D8D` / `#FF6BA0`):** Hero clinical dose readouts (`5,000 mg`, `3,500 mg`), `SAVE 20%` & `FREE SHIP` pills, Bag badge, and active Subscribe border.

---

## 2. Official Wordmark Suite & Logo Governance

Preserve the exact condensed geometric block letterforms and angular notched `R`s of RCVR’s official wordmark (`1024×459` aspect ratio). Recolor only the flush vertical left bar from red to the vertical Electric Citrus-Bloom spectrum (`#7AE82E → #FFA62B → #FF4D8D`).

- **Light Surfaces:** `assets/rcvr-wordmark-dark.png` (`#181D24` ink + vertical spectrum bar).
- **Dark Surfaces:** `assets/rcvr-wordmark-light.png` (`#FFFFFF` ink + vertical spectrum bar).
- **Sizing & Rules:** `28px` desktop header · `24px` mobile header · `20px` minimum height · `2×` bar-width clearspace · zero double-stacked logos on mobile.

---

## 3. Complete Color Token Matrix (WCAG Verified)

| Token | Hex | Role | Measured Contrast |
| :--- | :--- | :--- | :--- |
| `--bg-light` | `#FAF8F4` | Primary 70% Warm Alabaster canvas | `15.97:1` AAA vs Ink |
| `--bg-white` | `#FFFFFF` | Elevated cards, review bands, configurator | `17.0+:1` AAA vs Ink |
| `--bg-subtle` | `#F1EEE8` | Oat Mist insets, high-contrast cart close button | `14.6:1` AAA vs Ink |
| `--bg-slate` | `#171B22` | 22% Soft Graphite Slate anchor | `16.28:1` AAA vs Alabaster |
| `--bg-slate-elevated` | `#202630` | Elevated dark comparison/chart shells | `14.1:1` AAA vs White |
| `--ink-dark` | `#181D24` | Primary headlines & headings on light | `15.97:1` AAA on Alabaster |
| `--ink-muted` | `#2F3742` | Supporting body & subheads on light (zero washed gray) | `11.34:1` AAA on Alabaster |
| `--lime` / `--lime-btn` | `#7AE82E` / `#42B816 → #2D960C` | **Electric Apple** — Spectrum glow (`#7AE82E`) & Primary White-Text CTA fill (`#42B816 → #2D960C`, `#FFFFFF` bold ink) | `3.10–3.49:1` AA Bold White |
| `--lime-hover` | `#65D11C` | Primary CTA hover fill | `9.4:1` AAA Ink |
| `--lime-text-light` | `#1F7A0D` | Botanical Apple text/badges on light | `5.3:1` AA on Alabaster |
| `--mango` | `#FFA62B` | **Solar Mango** — Hero stats, stars, milestones | `9.2:1` AAA Dark Ink |
| `--mango-btn` | `#F58514 → #DF6500` | **Vibrant Mango Pill** — White-text `FULL DOSE` & orange CTA/badges (`#FFFFFF` bold ink) | `3.26:1` AA Bold White |
| `--pink` | `#FF4D8D` | **Raspberry Pink** — `SAVE 20%`, `FREE SHIP`, Bag count, Sub border | `5.51:1` AA on Slate |
| `--pink-bright` | `#FF6BA0` | **Raspberry Dose Glow** — Clinical dosages on dark slate | `6.85:1` AA+ on Slate |
| `--pink-text-light` | `#C2185B` | Berry Pink text on light | `5.54:1` AA on Alabaster |

---

## 4. Gradients, Glows & Photography Scrims

- **Unified Electric Spectrum (`--spectrum`):** `linear-gradient(90deg, #7AE82E 0%, #FFA62B 52%, #FF4D8D 100%)` — used identically on dark and light gradient headlines (zero muddy olive), top `3px` crest, cart free-shipping meter, and 12-week recovery SVG curve.
- **Descender-Safe Gradient Text Rule:** Always apply `display: inline-block; padding-bottom: 0.14em; margin-bottom: -0.14em; line-height: 1.14;` on `.hl` gradient spans so `y`, `p`, and `g` tails never clip.
- **Hero Scrim:** `opacity: 0.78` photo + `linear-gradient(95deg, rgba(23,27,34,0.94) 0%, rgba(23,27,34,0.78) 44%, rgba(23,27,34,0.24) 78%, rgba(23,27,34,0.45) 100%)`.
- **Travel Banner Scrim:** `opacity: 0.66` photo + `linear-gradient(95deg, rgba(23,27,34,0.84) 0%, rgba(23,27,34,0.54) 48%, rgba(23,27,34,0.28) 100%)` with subtle lime/mango radial studio glow behind floating `assets/rcvr-sticks-cutout.png`.

---

## 5. Crisp 2-Face Typography & Kinetic Eyebrows

Retire condensed all-caps and narrow typewriter monospace on customer-facing UI (`JetBrains Mono` is reserved strictly for developer JSON-LD code blocks).

1. **Display, Eyebrows & Commerce (`Plus Jakarta Sans` 600/700/800):**
   - Hero H1: `62px` desktop / `34px` mobile (`-0.03em`, `line-height: 1.08`).
   - Section H2: `44px` desktop / `30px` mobile (`-0.03em`, `line-height: 1.08`).
   - **Borderless Kinetic Eyebrow:** `12.5px` `800` uppercase (`+0.13em` tracking) led by RCVR’s triple-slanted neon speed mark (`///` in `#7AE82E` · `#FFA62B` · `#FF4D8D`) and a `34px × 2.5px` spectrum underline.
   - Doses & Pricing: `font-variant-numeric: tabular-nums` for zero number jitter.
2. **Body & Reading (`Inter` 400/500/600):** `15–16.5px` (`line-height: 1.55–1.60`) in `#181D24` / `#2F3742`.

---

## 6. Component Library & Mobile (`390×844`) Ergonomics

- **Radii:** `8px` tabs/inputs · `10px` all buttons & variant cards · `16px` panels & banners · `99px` status pills & trust badges.
- **Buttons:** Primary Electric Apple (`#7AE82E` / `#131B0E`), Outline Light Glass, Soft Slate Secondary, Compact Header Shop, Bag Trigger with Raspberry Counter, and High-Contrast Cart Close `×` (`36×36`, `#181D24` on `#F1EEE8`, inverted hover).
- **Mobile (`390×844`) Rules:** Zero double-stacked hero buttons (`1.38fr / 0.88fr` single row), 4-col hero stats, 3-col Format/Flavor/Guarantee rows, single-line `Subscribe & Save + SAVE 20%`, crisp `12px` clearance above `FREE SHIP` badge, and un-truncated anchored bottom CTA (`Add · $47.99`).

---

## 7. Benefit-First Copywriting, Label Truth & FTC/FDA Compliance

- **Lead With Athlete Outcome:** *"Train hard today. Feel ready tomorrow."* / *"Bounce back faster—every single day."* / *"Why your body bounces back faster."* Mechanics (`5g` OptiCreatine™, `3.5g` BCAAs, `480mg` Tart Cherry, `200mg` Di-Magnesium Malate, `25mcg` Vitamin D3) serve as the proof underneath.
- **Lean Word Budget:** `>= 20%` leaner than baseline (`1,206` visible words on homepage).
- **Founder & Review Separation:** Verified buyers only in testimonial rails; James Arcieri & Gus highlighted with individual athlete bios and a 3-slide photo carousel in the Founder Spotlight and `story.html`.
- **Medical/FDA Hygiene:** Physician-consult wording in pregnancy FAQ + standard DSHEA footer disclaimer on every page.

---

## 8. Multi-Page Site Map, CRO Flow & Schema.org

1. `index.html` — Homepage (`Hero → Trust Strip → Unified Buy Box → Verified Reviews → Value Math → Formula → 12-Week Protocol → Travel Banner → 3-Slide Founder Carousel + Bios → FAQ`)
2. `shop.html` — Full Catalog (`/collections/all`) with instant flavor filtering and slide-out cart drawer
3. `science.html` — The Science (`/pages/science`): 5 clinical ingredient deep-dives with published study citations, Supplement Facts switcher, category comparison matrix, and `"Creatine Myths, Busted"`
4. `story.html` — Our Story (`/pages/about`): Gus & James at ONNIT Gym Austin TX, 3-slide founder gallery, individual bios, 2025–2026 formulation timeline, PURE Manufacturing USA
5. `guarantee.html` — 30-Day Money-Back Guarantee (`/pages/guarantee`): 3-step no-return promise & plain-English terms
6. `contact.html` — Contact & Ambassador Athletes (`/pages/contact`): inquiry/ambassador form, `gus@drinkrcvr.com`, `@drinkRCVR`
7. **JSON-LD Required on Shopify:** Complete `Organization`, `WebSite`, `Product` (with `offers`, `sku`, `brand`, `hasMerchantReturnPolicy`), `BreadcrumbList`, and `FAQPage`.

---

## 10. v2.2 Positioning, Copy Discipline & Conversion UI Architecture

### 10.1 Category-of-1 Dual-Window Positioning (Zero Caffeine)
RCVR is intentionally **0mg caffeine**, unlocking two daily consumption moments that standard pre-workouts and electrolytes cannot touch:
- **Window 01 · Post-Training:** 5g OptiCreatine™ + 3.5g BCAAs + 480mg Tart Cherry for power output, faster repair, and less next-day soreness.
- **Window 02 · Evening Wind-Down:** 200mg Magnesium Malate + 480mg Tart Cherry + 0mg caffeine for calm muscles, nervous-system settle-down, and refreshed mornings.

### 10.2 Copy & Jargon Ceiling
- **Ingredient list appears in full ONCE** (the Hero Label Card + Supplement Facts panel). Every other section leads with **athlete outcomes** (*Stronger Sessions, Less Next-Day Soreness, Calmer Muscles & Joints, Deeper Evening Rest, Year-Round Resilience*) rather than repeating raw chemical nouns (`monohydrate`, `polyphenols`, `chelated`).
- **Lead with what IS inside** (`Fruit-protein sweetened · 0g sugar`), not defensive repetition of what is absent.

### 10.3 Flavor-Reactive Buy Box (`data-flavor-theme`)
The Buy Box responds dynamically to the active flavor selection without breaking contrast or hierarchy:
- **`sour-apple`**: Electric Apple top accent bar (`#7AE82E → #42B816`), soft green media halo, calibrated white-text Apple CTA (`#42B816 → #2D960C`, `3.10–3.49:1` AA bold).
- **`mango`**: Solar Mango top accent bar (`#FFB347 → #F58514`), warm mango media halo, calibrated white-text Mango CTA (`#F58514 → #DF6500`, `3.26:1` AA bold), `#B84D00` serving-cost highlight.
- **`variety` / `Both Tubs`**: Full Electric Citrus-Bloom spectrum top accent bar (`#7AE82E → #FFA62B → #FF4D8D`), Raspberry Pink active selection ring (`#FF4D8D`), calibrated white-text Apple CTA.
- **Zero Disabled Buttons:** The 3rd flavor slot adapts dynamically by format (`Both Tubs` on Tub, `Variety (5+5)` on 10-Day Trial, `Both Flavors` on Home + Bag).

### 10.4 Purchase Flow & Cart Drawer Engine
- **10-Day Trial Bridge:** Travel Pack merchandised as `10-Day Trial` with a `+$10 Credit` toward the customer's first full tub.
- **2-Tier Cart Progress Bar:** Tier 1 `$65` (Free US Shipping) → Tier 2 `$95` (Free RCVR Shaker Bottle), nudging single-tub orders toward AOV expansion.
- **1-Tap Cart Subscription Upgrade:** Every One-Time item in the cart drawer renders an instant `↻ Switch to Sub & Save — Save $X.XX today` pill that flips the line item to Subscribe & Save (20% off) in-place.
- **Verified UGC Photo Proof:** Review cards directly beneath the Buy Box pair verbatim verified buyer quotes with real customer product/pour photography (`16:10` rounded card banner).

---

## 11. Brand Voice, Positive Messaging, Audiences & Compliance (v2.3 Integrated)

> Curated from internal founder research and audited against RCVR's positive, value-first, conversion-driven Electric Citrus-Bloom identity. Negative/scolding direct-response hooks (e.g., *"Your stack has failed you"*, *"Have you accepted mediocrity?"*) and brooding red-era styling are explicitly retired.

### 11.1 Voice & Tone Doctrine
- **Archetype:** The smart, upbeat training partner who read the studies, skips the hype, and genuinely wants you to feel great tomorrow.
- **Lead with Positive Value, Never Guilt:** Sell momentum, readiness, ease, and feeling good tomorrow—not misery or shame. Contrast 5-tub friction as a *liberating simplification*, never an accusation.
- **Radical Honesty Builds Trust:** *"Sleep, protein, and training come first. RCVR makes the rest effortless."*
- **Plain, Crisp, Conversational:** Write to one person ("you"). Specific beats impressive (`5g` beats *"powerful dose"*, `$1.92/day` beats *"affordable"*). No space between number and unit (`5g`, `200mg`, `480mg`, `25mcg`, `3.5g`). Capitalize `Tub` and `Travel Pack`; always `RCVR` all caps.
- **Banned AI-Slop & Hype Words:** `delve`, `crucial`, `testament`, `unlock`, `elevate`, `game-changer` (brand voice), `supercharge`, `optimize`, `biohack`, `synergy`, `journey`, `miracle`, `cure`, `detox`, `overnight`, `clinically proven`, `cheap`, `bargain`.
- **Founder Heartbeat:** Alongside Austin gym roots (Gus & James at ONNIT Gym), James built RCVR's zero-stevia, zero-artificial-sweetener formula with his sister in mind—a traveling exec in her 40s, mom of two, triathlete, allergic to stevia. That explains *why* RCVR uses fruit juices + katemfe-fruit thaumatin without compromise.

### 11.2 The "Half-Full Tank" Mechanism & Honest Results Scale
- **Plain-English Retention Story:** Muscles store creatine as backup fuel for hard efforts. On food alone, that tank isn't full. Taking `5g` daily fills it steadily over a few weeks; skipping days lets it drift back down. **That is why crisp taste and travel sticks aren't extras—they're what makes daily consistency automatic.**
- **Retire False Biochemistry:** Never claim *"Monday drains the tank, Tuesday runs on empty"* (phosphocreatine refills within minutes).
- **Honest Results Timeline (Never claim "soreness gone overnight"):**
  - **Day 1:** A crisp 10-second ritual you actually look forward to drinking (post-workout or before bed).
  - **Weeks 1–2:** Creatine stores build; everyday recovery and post-session bounce-back feel noticeably steadier.
  - **Weeks 2–4:** Full saturation; consistent strength return across back-to-back training days. *(Individual results vary.)*

### 11.3 Positive 5-ICP Audience Map
| Audience | Core Need | Lead With | Key Question to Answer Upfront |
| --- | --- | --- | --- |
| **1. Daily Trainer (25–44, 50/50 M/F)** | Stay consistent 4–6 days/wk around work & life | One crisp daily scoop; full doses; travel sticks | Replaces 5 separate tubs for `$1.92/day` |
| **2. Longevity Lifter (Women 40–60)** | Back-to-back session recovery & feeling strong | Respect + evidence (`5g` creatine + lifting); zero "pink-tax" clichés | Answer "bulky or bloated?" calmly upfront |
| **3. Endurance Athlete (25–50)** | Absorb more training volume cleanly | Tart cherry, magnesium & D3 first, then `5g` daily creatine; travel sticks | Answer 1–2 lb water-weight trade-off honestly |
| **4. Shift / Short-Sleep Worker (30–60)** | Wake up feeling steadier on tough schedules | Travel sticks in cab/locker; zero caffeine; customer quotes | Never make driving-safety or sleep-aid drug claims |
| **5. GLP-1 Strength Buyer (Gated)** | Light, stomach-friendly daily scoop alongside lifting | Taste, light `10 cal` pour, honesty (no protein/HMB) | **Hold paid funnels until legal sign-off**; never name drug brands |

### 11.4 Calm Competitive Answers (Never Name Competitors in Paid Hooks)
- **vs. Transparent Labs Post Workout (`$1.67/srv`, stevia):** Yes, slightly less per scoop—RCVR adds Vitamin D3 + BCAAs, skips stevia for clean fruit-protein flavor, travels in sticks, and carries a 30-day open-tub guarantee.
- **vs. Momentous (NSF, multi-tub):** Still requires buying, scooping, and packing multiple separate tubs. RCVR is one complete scoop that travels anywhere.
- **vs. Cheap Amazon Creatine (`$0.21/srv`):** *"Creatine in your coffee covers 1 of 5."* RCVR covers all five recovery essentials in one crisp drink you look forward to.
- **vs. AG1 / Bloom:** Those are greens/wellness drinks—no `5g` creatine, no dedicated muscle recovery stack.

### 11.5 FDA, DSHEA, FTC & Meta Compliance Guardrails
- **Allowed Language:** `"supports normal muscle function"`, `"supports strength recovery"`, `"helps ease normal post-workout soreness"`, `"supports restful sleep"` (or verbatim customer quotes), `"third-party tested, COAs available"`, `"30-day money-back guarantee, even if opened — no need to ship it back (original shipping excluded)"`.
- **Strictly Prohibited:** `"reduces inflammation"`, `"anti-inflammatory"`, `"treats/prevents cramps"`, `"sleep aid"`, `"clinically proven"`, `"NSF certified"`, `"no questions asked"`, `"free returns"`, `"full refund including shipping"`, `"results within a week"`, recommending 2 scoops/day.
- **Meta Ad Rules:** Never state/imply the viewer's body or health status (`"I felt sore"` beats `"Are you sore?"`); disable Advantage+ AI text rewrites so Meta cannot hallucinate unapproved claims; disclose AI imagery if used.
- **FTC Endorsement Rules:** Obtain written permission before running named customer reviews in paid ads; disclose any friend/family/founder material connection; never run co-founder James as a customer review.

### 11.6 Channel Execution & Open Founder Decisions
- **Paid Social (Meta):** Static creatives outperformed video in initial testing (`$88` vs `$166` CPA)—lead with crisp product + comparison statics and positive benefit hooks, keeping the 30-day guarantee visible early.
- **Email (James's 1:1 Voice):** Warm first-person welcome sharing the origin story + guarantee; **Day-8 post-purchase check-in** tying daily taste to keeping the creatine tank full; switcher review asks for cold buyers.
- **4 Operational Items for James & Gus to Confirm Before Scaling Spend:**
  1. Confirm whether label `200mg` Di-Magnesium Malate is compound weight or elemental magnesium before publishing head-to-head mineral comparisons.
  2. Verify `Pause / Skip / Reschedule` and renewal reminder emails are toggled ON in Seal Subscriptions.
  3. Capture written ad permissions + relationship disclosures for existing network reviews, and prioritize collecting cold-buyer reviews.
  4. Keep GLP-1 targeted funnels paused until formal legal sign-off.


