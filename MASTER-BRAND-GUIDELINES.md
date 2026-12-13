# RCVR Supplements — Master Brand, Typography, Schema & Conversion Guidelines (v2.0)

**Version:** 2.0 (Gender-Neutral Electric Citrus-Bloom Edition — Zero Red)  
**Date:** December 13, 2026  
**Brand:** RCVR Supplements (`www.drinkrcvr.com`) · Austin, TX  
**Scope:** Shopify Storefront (Homepage, Unified PDP, Formula, 12-Week Protocol, Story, FAQ), Slide-Out Cart Drawer, Email Flows & Packaging-to-Web Parity.

---

## 1. Brand North Star, Official Wordmark & 70 / 22 / 8 Rhythm

**Official Wordmark:** Preserve RCVR’s exact condensed geometric block letterforms and angular notched `R`s (`assets/rcvr-wordmark-dark.png` in `#181D24` on light; `assets/rcvr-wordmark-light.png` in `#FFFFFF` on dark), updating only the flush vertical left accent bar from crimson red to the vertical Electric Citrus-Bloom spectrum (`#7AE82E → #FFA62B → #FF4D8D`).

**Brand Essence:** *Train hard today. Feel ready tomorrow.*  
Lead every headline with the **athlete benefit and outcome** (less next-day soreness, faster bounce-back, back-to-back readiness)—and use product mechanics (5 clinical doses, 1 scoop, tubs/sticks) as the *proof* underneath, never as the headline.
RCVR moves completely off aggressive crimson red into a **fresh, gender-neutral, modern athletic identity** anchored directly in its own packaging colors—Sour Apple neon green, Mango orange, and a complementary electric berry pink—set on warm sunlit neutrals so both women and men feel immediately welcomed.

- **70% Warm Alabaster & Crisp White (`#FAF8F4` / `#FFFFFF`):** Sunlit, open, inviting canvas that lets product photography breathe.
- **22% Soft Graphite Slate (`#171B22` / `#202630`):** Modern athletic anchor replacing harsh pitch-black `#000`.
- **8% Electric Citrus-Bloom Spectrum (`#7AE82E` · `#FF8A1E` · `#FF4D8D`):** High-energy conversion accents unified by a signature `3px` spectrum crest (`linear-gradient(90deg, #7AE82E 0%, #FF8A1E 52%, #FF4D8D 100%)`).

---

## 2. Color System & Measured WCAG Contrast Law (Zero Red)

| Token | Hex | Role | Measured WCAG Contrast |
| :--- | :--- | :--- | :--- |
| `--bg-light` | `#FAF8F4` | Primary 70% Warm Alabaster canvas | `15.97:1` AAA vs Charcoal Ink |
| `--bg-white` | `#FFFFFF` | Product configurator, cards, FAQ | `17.0+:1` AAA vs Charcoal Ink |
| `--bg-slate` | `#171B22` | Soft Graphite Slate dark sections & footer | `16.28:1` AAA vs Alabaster |
| `--ink-dark` | `#181D24` | Primary headlines & body copy on light | `15.97:1` AAA on Alabaster |
| `--ink-muted` | `#2F3742` | Supporting copy & subheads on light (zero washed gray) | `11.34:1` AAA on Alabaster |
| `--spectrum` | `#7AE82E → #FF8A1E → #FF4D8D` | ONE unified bright electric gradient across ALL display headlines (both light & dark) + crest bars | Zero olive muddiness |
| `--lime` | `#7AE82E` | **Electric Apple (Neon Green)** — Primary CTA fill, active toggles | `11.26:1` AAA (`#131B0E` ink) · `11.02:1` on Slate |
| `--lime-text-light` | `#21730A` | Botanical Apple text/badges on light canvas | `5.62:1` AA on Alabaster |
| `--mango` | `#FFA62B` | **Solar Mango (Bright Electric Orange)** — Hero proof stats (`5g / 0g / 10 cal / 30-Day`), stars, dark-card doses (`#FFB347` glow), milestones | `9.2:1` AAA (`#181D24` ink) · `9.4:1` on Slate |
| `--mango-text-light` | `#B54D00` | Sunlit Mango text on light canvas | `4.92:1` AA on Alabaster |
| `--pink` | `#FF4D8D` | **Raspberry / Electric Berry Pink** — Hero telemetry card (`FULL DOSE` badge + `#FF6BA0` clinical dose readouts), Save 20% pill, Free Ship tag, Bag badge, active Sub border | `5.51–6.4:1` AA on Slate |
| `--pink-text-light` | `#C2185B` | Berry Pink text/eyebrows on light canvas | `5.54:1` AA on Alabaster |

### Photography Scrim Law
Never place white copy directly over unmasked bright photography (fixes live dumbbell section contrast failure). Always apply a soft directional slate scrim (`94% → 76% → 34%`) so photography stays appetizing while copy clears WCAG AAA.

---

## 3. Typography Best Practices (Crisp 2-Face Geometric System — Zero Typewriter Mono)

Retire aggressive condensed all-caps, mixed `Inter + Archivo + GTStandard-M`, and narrow typewriter monospace on customer-facing UI. Standardize on two wide, crisp, modern geometric faces (`font-display: swap`):

1. **Display, Eyebrows & Commerce Figures (`Plus Jakarta Sans`, Weight `700/800`):**
   - **Headlines:** Sentence case (`-0.03em` tracking, `1.04` line-height) — confident, athletic, and welcoming.
   - **Kinetic Eyebrow Accents (No Pill Boxes):** Borderless `12.5px` `800` uppercase (`+0.13em` wide tracking) led by RCVR’s playful triple-slanted neon speed mark (`///` in `#7AE82E` · `#FF8A1E` · `#FF4D8D`) and a short spectrum accent bar underneath.
   - **Gradient Headline Descender Law:** Whenever `background-clip: text` is applied to display text, enforce `padding-bottom: 0.14em; margin-bottom: -0.14em; line-height: 1.14;` so descenders (`y`, `p`, `g`, `q`) never clip at the bottom of the line box.
2. **UI & Body (`Inter`, Weight `400/500/600/700`):** High-legibility body copy (`15–16.5px`, line-height `1.55–1.60`) in deep `#181D24` / `#2F3742` ink.

---

## 4. Soft-Athletic Geometry & Optical Centering

- **`8px`:** Tabs, segmented thumbs, utility badges.
- **`10px`:** All primary/secondary buttons, inputs, and variant cards.
- **`16px`:** Cards, product stages, banners, and panels.
- **`99px / 50%`:** Micro-status pills (`SAVE 20%`, `VERIFIED`, `IN STOCK`) and circular flavor swatches.

```css
.rcvr-btn {
  border-radius: 10px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
}
@supports (text-box-trim: trim-both) {
  .rcvr-btn {
    text-box-trim: trim-both;
    text-box-edge: cap alphabetic;
  }
}
```

---

## 5. Lean Copy Discipline (20%+ Reduction) & Compliance Law

1. **Lean Copy Budget:** Keep headlines `<= 8` words and card copy `<= 2` lines. Cut repetitive adjectives and fluff by `>= 20%` sitewide while preserving every clinical dosage, price, and guarantee.
2. **Exact Label Parity:** Match the printed Supplement Facts everywhere (`5g` OptiCreatine™, `3.5g` BCAAs 2:1:1, `480mg` Tart Cherry, `200mg` Di-Magnesium Malate, `25mcg` Vitamin D3; Sour Apple `12.6g`, Mango `12.3g`, Travel Stick `12.3g`).
3. **FTC & FDA Guardrails:** Keep co-founder reviews out of the `"Verified buyer"` rail (highlight Gus & James in the Austin Story block instead), use physician-consult wording in the pregnancy FAQ, and include the standard DSHEA footer disclaimer.

---

## 6. Shopify Conversion & Checkout Architecture

1. **Above-the-Fold CTA + Immediate Social Proof Order:** Hero CTA (`Shop RCVR — From $1.92/Day`) → Trust Strip → Unified Product Buy Box → **Verified Athlete Reviews directly underneath the buy box** so buyers hit 5.0★ proof right at the decision point.
2. **Unified Multi-Variant PDP:** Consolidate the 5 disconnected product URLs into one Format (`Tub` / `Travel Pack` / `Home + Bag Stack`) + Flavor (`Sour Apple` / `Mango` / `Variety`) + Cadence (`Subscribe & Save 20%` vs `One-Time`) buy box.
3. **Slide-Out AJAX Cart Drawer:** Replace the full-page `/cart` redirect with a slide-out bag featuring a live `$65` Free-Shipping spectrum meter, smart non-duplicate upsell, and Shop Pay / Apple Pay / PayPal express options.
4. **Mobile & Script Hygiene:** Remove double-stacked mobile logo, fix invisible mobile drawer prices and the accidental `$0.00 Free Gift` card, delay email popups, and remove duplicate Goaffpro script loading.

---

## 7. SEO & Shopify Schema.org Canon

- **Meta Fixes:** Add missing `<meta name="description">` on Homepage and `/collections/all`; add Homepage `og:image`; fix Sour Apple PDP’s copy-pasted Mango meta bug (`10.2 oz / 12.3g` → `11.2 oz / 12.6g`).
- **Complete `Product` JSON-LD:** Add missing `offers` (`price`, `priceCurrency`, `availability`, `hasMerchantReturnPolicy`), `sku`, `brand`, and `description` alongside `Organization`, `WebSite`, and `FAQPage`.
- **Asset Hygiene:** Rename auto-generated AI image filenames assets to descriptive kebab-case product filenames and populate `alt` text on all 54+ currently blank images.
