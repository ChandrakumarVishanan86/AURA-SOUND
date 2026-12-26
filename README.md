<div align="center">

# AURA SOUND

### Sound, sculpted in light.

An immersive, **real-time 3D headphone storefront** — built with vanilla JavaScript, Three.js and hand-written CSS, and shipped as **one self-contained HTML file** that runs offline.

<br>

[![Three.js](https://img.shields.io/badge/Three.js-0.180-0b1020?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![Vite](https://img.shields.io/badge/Vite-7.1-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Vanilla JS](https://img.shields.io/badge/JS-Vanilla_ES2020-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Single File](https://img.shields.io/badge/Build-Single_File_897_KB-3f6bff?style=for-the-badge)](#build-and-offline-shipping)
[![Offline](https://img.shields.io/badge/Runtime-100%25_Offline-0ea5a4?style=for-the-badge)](#build-and-offline-shipping)
[![WebGL](https://img.shields.io/badge/WebGL-3_Stages-7b5cff?style=for-the-badge)](#how-the-3d-works)

![Crafted by Chandrakumar Vishanan](https://img.shields.io/badge/Crafted_by-Chandrakumar_Vishanan-ff6b1a?style=for-the-badge&labelColor=0b1020)

*Designed, engineered and rendered by **Chandrakumar Vishanan**.*

</div>

![AURA SOUND — desktop hero with live 3D headphones](docs/screenshots/hero-desktop.png)

> **Live 3D, no shortcuts.** Every headphone on this site is procedural geometry rendered in real time by Three.js — no downloaded models, no image sprites, no CDN. Even the product thumbnails in the shop are rendered by an offscreen WebGL studio at runtime.

---

## At a glance

| | |
| --- | --- |
| **Brand** | AURA SOUND — a fictional flagship headphone store |
| **Author & owner** | **Chandrakumar Vishanan** (credited in the announcement bar, loader, mobile menu, About modal and footer) |
| **Stack** | Vanilla JavaScript (ES modules) · Three.js `0.180` · Vite `7` · hand-written CSS |
| **3D** | Three WebGL stages — Hero viewer, Experience story stage, offscreen Thumbnail studio |
| **Output** | `dist/index.html` — one file, ~897 KB (~300 KB gzipped), zero external requests |
| **Persistence** | `localStorage` — bag, wishlist, compare, accounts, session, orders, newsletter, messages |
| **Responsive** | Desktop `1366×768`, tablet, mobile `390×844` (no horizontal overflow) |
| **Fallbacks** | Static studio render when WebGL is unavailable · `prefers-reduced-motion` respected |

**Table of contents:** [Quick start](#quick-start) · [Screenshot tour](#screenshot-tour) · [Feature tour](#feature-tour) · [Controls](#controls-cheat-sheet) · [How the 3D works](#how-the-3d-works) · [Architecture](#architecture) · [Project structure](#project-structure) · [Shop catalogue](#shop-catalogue) · [Persistence](#persistence) · [Build & shipping](#build-and-offline-shipping) · [Quality checklist](#verified-quality-checklist) · [Browser support](#browser-support) · [Credits](#credits)

---

## Quick start

### 1 · Just open it (zero setup)

Double-click **[`dist/index.html`](dist/index.html)**. That's it — it works offline, straight from `file://`, a USB stick, or any static host. Fonts, styles, scripts and product renders are all inlined.

### 2 · Preview the production build

```powershell
cd C:\Users\VISHANAN\aura-sound
npm.cmd install
npm.cmd run preview        # → http://127.0.0.1:4173
```

### 3 · Develop and rebuild

```powershell
npm.cmd run dev            # → http://127.0.0.1:5173 (hot reload)
npm.cmd run build          # → rebuilds the single-file dist/index.html
```

> **Windows tip:** use `npm.cmd` if PowerShell's execution policy blocks `npm.ps1`.
> Live link to try right now while the preview server is running: **http://127.0.0.1:4173/**

---

## Screenshot tour

### Hero — *"Sound, sculpted in light."*

| Standard viewer | Fullscreen viewer |
| --- | --- |
| ![Hero viewer](docs/screenshots/hero-desktop.png) | ![Fullscreen viewer, crisp and unblurred](docs/screenshots/hero-fullscreen.png) |
| Live WebGL headphones with ribbons, hotspots, five viewer controls and four finishes. | The same viewer expands edge-to-edge **above** the blurred backdrop — sharp at any size. Exit with the ✕, `Esc`, or a click outside. |

### The 3D Experience — four scrolling chapters

A `460vh` pinned section turns scroll position into a camera, lighting and explode animation. Scroll naturally, jump with the chapter tabs, or press **Play the 3D experience** in the header to auto-play the tour.

| `01 / 04` · The drop — **Feel the unheard.** | `02 / 04` · Soundscape — **Beyond sound.** |
| --- | --- |
| ![Scene 1 — electric blue](docs/screenshots/experience-01-feel.png) | ![Scene 2 — deep navy particle waves](docs/screenshots/experience-02-sound.png) |
| Electric-blue stage. The silver Zenith Max floats centre-right over layered light ribbons and the first spec callout. | Deep-navy stage. The headphone turns while particle waves and silk ribbons sweep around it. |

| `03 / 04` · Anatomy — **Precision engineered.** | `04 / 04` · Finish studio — **Choose your finish.** |
| --- | --- |
| ![Scene 3 — exploded view with copper coil](docs/screenshots/experience-03-anatomy.png) | ![Scene 4 — light studio finish picker](docs/screenshots/experience-04-studio.png) |
| Blueprint-blue stage. The model explodes into cushions, caps, drivers, magnets and a glowing copper voice coil, with four legible glass callouts. | Light studio stage. A clean product shot with Silver / Matte Black / Sport Orange swatches, ‹ › arrows, replay and **Add to bag** for the chosen finish. |

### Product modal, bag and mobile

| Product modal | Cart drawer |
| --- | --- |
| ![Product modal for AURA Zenith Max](docs/screenshots/product-modal.png) | ![Cart drawer with shipping meter](docs/screenshots/cart-drawer.png) |
| Live variant switching, quantity stepper, wishlist, tabs (Specifications / In the box / Shipping & returns) and Add to bag. | Bag lines with finish, quantity ±, remove, free-shipping meter and a direct route to checkout. |

| Mobile hero (`390×844`) | Mobile finish studio |
| --- | --- |
| <img src="docs/screenshots/mobile-hero.png" width="300" alt="Mobile hero"> | <img src="docs/screenshots/mobile-studio.png" width="300" alt="Mobile finish studio"> |
| Single-column hero with full-width CTAs and the live viewer below. | Swatches, price and Add to bag sit above the assembled headphone. |

---

## Feature tour

| Area | What works |
| --- | --- |
| **Announcement bar & header** | Free-shipping/warranty ticker, owner credit, sticky header with scrollspy, search, quick-demo play button, sound jump button, wishlist & bag badges with counters, Sign in, account button, mobile menu. |
| **Hero 3D viewer** | Drag-to-orbit with inertia, wheel zoom, auto-rotate toggle, zoom toggle, exploded view, inside view (driver & coil exposed), 360° spin, double-click reset, pulsing hotspots with spec cards, four finishes with live label/subtitle, fullscreen mode. |
| **Featured collection** | Three flagship cards (Zenith Max, One Pro, Halo X Gaming) with live colour swatches, add-to-bag, wishlist, compare checkbox and product modal. |
| **3D Experience** | Four scroll-pinned chapters with per-chapter camera, lighting, background and typography; chapter tabs, Explore 3D, Next, Replay, procedural sound toggle, finish picker with arrows and Add to bag. |
| **Best sellers** | Four cards (Solo On-Ear, Pulse Gaming, Air Lite, Nova Sport) with per-card finish switching, add-to-bag, wishlist and compare. |
| **Why Aura · Reviews** | Four feature pillars and three editorial reviews with star ratings and avatars. |
| **Shop** | Full catalogue modal: 7 products, live category filters (ALL / OVER-EAR / ON-EAR / WIRELESS / GAMING / WIRED), search-query chip with clear, quick add, open product modal. |
| **Live search** | Header and mobile search with instant results, keyboard navigation (`↑` `↓` `Enter` `Esc`), product modal on select, and "shop with query" pre-filtering. |
| **Product modal** | Large live render, finish swatches, quantity stepper, wishlist toggle, add to bag (opens the bag drawer), Specifications / In the box / Shipping & returns tabs. |
| **Compare** | Pick 2–3 products from any card; floating tray appears once two are selected; side-by-side table with product renders, 8 attribute rows and per-column remove. |
| **Bag & checkout** | Quantity ±, remove, subtotal, shipping (free over $150), total, animated free-shipping meter, validated checkout form (contact, address, card formatting, expiry, CVC), order confirmation, saved order, confetti and cleared bag. |
| **Wishlist** | Heart any product; wishlist drawer lists saved items with move-to-bag and remove. |
| **Accounts** | Sign up / sign in with validation, account panel with initials avatar, order history and wishlist count, sign out; session persisted locally. |
| **About, contact & info** | Story modal with the owner card, contact form with validation and success state, plus shipping and warranty pages from the footer. |
| **Newsletter** | Email validation, inline error styling, success state and subscriber saved to `localStorage`. |
| **Sound** | Fully procedural Web Audio ambience in the Experience — no audio files. Toggle shows "Sound on" / "Sound off". |
| **Quick demo** | Header play button smooth-scrolls to the Experience and auto-advances through the first chapters; any manual scroll or wheel input stops it. |
| **Footer** | Category shortcuts that open the shop pre-filtered, newsletter, legal/info links, social buttons and payment chips. |

---

## Controls cheat sheet

### Hero 3D viewer

| Action | How |
| --- | --- |
| Orbit | Drag the headphones (pointer or touch; inertia on release) |
| Zoom | Mouse wheel over the viewer, or the **Zoom** button |
| Auto-rotate | **Rotate** button (also switches the status pill to "Manual orbit · drag to rotate") |
| Exploded view | **Exploded view** — layers separate and three callouts appear |
| Inside view | **Inside view** — outer cup turned to show driver & coil |
| 360° spin | **360° view** — quick full turn |
| Reset pose | Double-click / double-tap the viewer (clears explode, inside, zoom, restores auto-rotate) |
| Finish | Swatches — **Lunar Silver · Matte Black · Cobalt Blue · Sport Orange** |
| Hotspots | Click a pulsing dot for its spec card; click elsewhere to close |
| Fullscreen | Expand icon. Exit with ✕, `Esc`, or clicking the dimmed edge |

### 3D Experience & global

| Action | How |
| --- | --- |
| Move through chapters | Scroll the pinned section, use the top/right chapter tabs, **Next**, or **Replay** |
| Finish studio | Click a swatch or use the ‹ › arrows; **Add to bag** adds the chosen finish |
| Sound | "Sound off / Sound on" button in the Experience header |
| Stop quick demo | Any wheel, touch or scroll input |
| Close things | `Esc` closes fullscreen, mobile menu, drawers, modals and search |
| Search | Type to see results, `↑` `↓` to highlight, `Enter` to open, `Esc` to close |

---

## How the 3D works

**1 · One procedural headphone, built from code.**
`src/three/headphones.js` models every visible part — swept headband arcs, machined aluminium caps with concentric brush rings, cushioned pads with seams, baffles, drivers, magnet rings, voice coil and the stepped "exploded" offsets. Surface detail (brushed metal, perforated grilles, cushion grain) comes from canvas-generated textures and a procedurally built studio environment map, so the whole model adds almost nothing to the bundle.

**2 · Three dedicated WebGL stages.**

- **`HeroStage`** — the hero viewer. Handles orbit physics, damping, auto-rotation, zoom clamping, explode/inside interpolation, 360° boost, variant material swaps, resize observation, visibility pausing and a fallback when WebGL is missing.
- **`ExperienceStage`** — the pinned story. Each chapter has its own camera, model orientation, lighting, background, particle density and explode/finish state; scroll progress is eased into smooth motion. Scenes 1–2 show the silver sign-off, scene 3 is the exploded anatomy, scene 4 switches to the light studio with the finish chosen by the user.
- **`ThumbnailStudio`** — an offscreen renderer that produces crisp transparent WebGL product shots for featured, best-seller, shop and compare cards, caches them per product/finish, and exports them as data URLs. No product photography is downloaded.

**3 · Finishes are shared materials.** Six finishes are defined once in `src/data.js` (`silver`, `black`, `blue`, `red`, `violet`, `orange`) and drive metalness, roughness, accent and cushion colours across the hero, the story stage and the thumbnails. The studio chapter exposes three curated finishes: **Silver**, **Matte Black**, **Sport Orange**.

**4 · Motion as narrative.** The Experience section is `460vh` tall with a sticky full-viewport stage. Scroll progress maps to four chapter zones (`≈ 2%`, `27%`, `52%`, `77%`), switching the active copy, callouts, chapter tabs, background layer and 3D state. Mobile keeps the same sequence with a stacked layout, and `prefers-reduced-motion` tones down auto-motion, confetti and particles.

**5 · Resilience.** If WebGL is unavailable, the hero swaps in a static studio render instead of failing; shop cards fall back gracefully; resize observers keep canvases pixel-accurate (pixel ratio capped at `1.85` for crisp Retina output without wasting GPU).

---

## Architecture

```mermaid
flowchart TB
    subgraph PAGE["index.html — semantic markup + data-action hooks"]
        direction LR
        P1["Hero"] --> P2["Featured"] --> P3["3D Experience"] --> P4["Best Sellers"] --> P5["Why · Reviews · Newsletter · Footer"]
        P6["Drawers & modals: cart, wishlist, product, shop, compare, checkout, auth, info"]
    end

    subgraph APP["src/*.js — application modules"]
        M["main.js<br/>boot · action table · scroll · quick demo"]
        UI["ui.js<br/>loader · overlays · toasts · confetti · focus trap"]
        STORE["store.js<br/>state · localStorage · orders · auth"]
        HERO["hero.js<br/>viewer controls · swatches · hotspots · fullscreen"]
        EXP["experience.js<br/>chapters · finish studio · Web Audio"]
        CAT["catalog.js<br/>featured · best sellers · shop · product · compare"]
        BAG["bag.js<br/>cart · wishlist · checkout"]
        ACC["account.js<br/>auth · account · about · contact · info"]
        SEARCH["search.js<br/>live search · newsletter"]
        DATA["data.js<br/>brand · products · variants · copy"]
    end

    subgraph GL["src/three/*.js — WebGL"]
        HS["HeroStage.js"]
        ES["ExperienceStage.js"]
        TS["ThumbnailStudio.js"]
        HP["headphones.js<br/>procedural model + environment"]
        RB["ribbons.js<br/>ribbons · dust · curtains"]
    end

    M --> UI & HERO & EXP & CAT & BAG & ACC & SEARCH
    HERO --> HS --> HP
    EXP --> ES
    ES --> HP & RB
    CAT -->|"imageFor() data URLs"| TS --> HP
    CAT & BAG & ACC & SEARCH & HERO & M --> STORE
    STORE --> DATA
```

**Request flow at a glance**

1. `index.html` loads with all icons, cards, drawers, modals and section shells already in the markup; icons are hydrated from `icons.js`, and dynamic grids are rendered from `data.js`.
2. `main.js` boots the loader, store, UI, search, catalog, bag, account, hero and experience, then exposes a single delegated `[data-action]` click table — so re-rendered markup keeps working without rebinding listeners.
3. Module-specific logic lives beside its data: `hero.js` owns the viewer, `experience.js` owns chapters, `catalog.js` owns products, `bag.js` owns checkout, `account.js` owns auth/info pages.
4. `store.js` is the single source of truth for commerce state and persists to `localStorage` on every mutation.

---

## Project structure

```text
aura-sound/
├─ index.html                   # Full page markup — hero, experience, shop, reviews, footer, drawers, modals
├─ package.json                 # Scripts + dependencies (three, fontsource fonts, vite, singlefile plugin)
├─ vite.config.js               # base './' + viteSingleFile + inlined fonts/assets
├─ README.md                    # This document
├─ docs/
│  └─ screenshots/              # Real captures of the finished build used above
├─ dist/
│  └─ index.html                # ★ Production build: one offline-ready file (~897 KB)
└─ src/
   ├─ main.js                   # Boot, global action table, scrollspy, quick demo, backdrop/Esc, anchor scroll
   ├─ data.js                   # OWNER, brand, variants, 7 products, chapters, why, reviews
   ├─ store.js                  # Reactive store, localStorage persistence, cart math, auth, orders
   ├─ icons.js                  # Hand-drawn inline SVG icon set
   ├─ ui.js                     # Loader, overlay manager, focus trap, toasts, confetti, reveal animations
   ├─ hero.js                   # Hero viewer bindings: controls, swatches, hotspots, fullscreen
   ├─ experience.js             # Scrollytelling controller, chapter switching, finish studio, Web Audio
   ├─ catalog.js                # Featured, best sellers, product modal, shop, compare
   ├─ bag.js                    # Cart drawer, wishlist drawer, checkout render/validate/success
   ├─ account.js                # Sign up/in, account panel, story/contact/shipping/warranty modals
   ├─ search.js                 # Desktop + mobile live search, newsletter form
   ├─ three/
   │  ├─ headphones.js          # Procedural headphone model, materials, env map, canvas textures
   │  ├─ ribbons.js             # Shared ribbon meshes, dust fields, particle curtains
   │  ├─ HeroStage.js           # Hero viewer renderer + interaction physics
   │  ├─ ExperienceStage.js     # Four-scene story stage + animated backdrops
   │  └─ ThumbnailStudio.js     # Offscreen product shots → cached data URLs
   ├─ style.css                 # Single entry — imports the stylesheets below in cascade order
   └─ styles/
      ├─ fonts.css              # Self-hosted Sora, Manrope, Instrument Serif (latin subsets)
      ├─ base.css               # Design tokens, reset, buttons, header, hero, viewer chrome
      ├─ sections.css           # Featured, best sellers, why, reviews, newsletter, footer
      ├─ experience.css         # Scrollytelling stage, chapter copy, callouts, studio UI
      ├─ overlays.css           # Backdrop, drawers, modals, product/shop/compare
      ├─ forms.css              # Inputs, auth, checkout, contact, newsletter, success states
      └─ responsive.css         # Tablet and mobile breakpoints (down to 360 px)
```

---

## Shop catalogue

Seven products, six finishes, five category filters.

| Product | Price | Category | Tagline | Default finish | Available finishes |
| --- | ---: | --- | --- | --- | --- |
| **AURA Zenith Max** ★ | $429 | Over-Ear · Wireless | Flagship ANC | Lunar Silver | Silver · Matte Black · Cobalt Blue · Sport Orange |
| **AURA One Pro** ★ | $349 | Over-Ear · Wireless | Everyday flagship | Matte Black | Matte Black · Lunar Silver · Ember Red |
| **AURA Halo X Gaming** ★ | $279 | Gaming · Over-Ear | Tournament ready | Ultra Violet | Ultra Violet · Matte Black · Cobalt Blue |
| **AURA Solo On-Ear** | $89 | On-Ear · Wired | Pocket studio | Cobalt Blue | Cobalt Blue · Lunar Silver · Matte Black |
| **AURA Pulse Gaming** | $149 | Gaming · Over-Ear | Marathon comfort | Ultra Violet | Ultra Violet · Ember Red · Matte Black |
| **AURA Air Lite** | $179 | On-Ear · Wireless | Weightless wireless | Lunar Silver | Lunar Silver · Cobalt Blue · Sport Orange |
| **AURA Nova Sport** | $129 | On-Ear · Wireless | Made to move | Sport Orange | Sport Orange · Ember Red · Matte Black |

★ = featured on the home page. The remaining four appear in **Best Sellers**. Filters count against product tags: `ALL` 7 · `OVER-EAR` 4 · `ON-EAR` 3 · `WIRELESS` 4 · `GAMING` 2 · `WIRED` 1.

**Free shipping** applies to orders over **$150** (`FREE_SHIPPING_THRESHOLD` in `data.js`), otherwise a flat **$12** shipping fee is added.

---

## Persistence

Everything is stored locally in the browser — there is no backend and nothing leaves the device.

| `localStorage` key | Stores |
| --- | --- |
| `aura_cart_v1` | Bag line items `{ id, variant, qty }` |
| `aura_wish_v1` | Wishlisted product IDs |
| `aura_compare_v1` | Compared product IDs (max 3) |
| `aura_users_v1` | Registered demo accounts keyed by email |
| `aura_session_v1` | Currently signed-in email |
| `aura_orders_v1` | Placed orders shown in the account panel |
| `aura_news_v1` | Newsletter subscriber emails |
| `aura_messages_v1` | Messages sent through the contact form |

> This is a front-end showcase: accounts, payments and orders are realistic local simulations. Do not enter real card details — the checkout accepts any properly formatted test number.

---

## Build and offline shipping

`vite.config.js` is tuned for a true single-file artefact:

```js
export default defineConfig({
  base: './',
  plugins: [viteSingleFile()],
  build: {
    target: 'es2020',
    cssCodeSplit: false,
    assetsInlineLimit: 100000000,
    chunkSizeWarningLimit: 6000,
    rollupOptions: { output: { inlineDynamicImports: true } },
  },
});
```

| Check | Result |
| --- | --- |
| Output | `dist/index.html` — **~897 KB** (JS + CSS + fonts + runtime-rendered thumbnails inlined) |
| Gzipped | **~300 KB** |
| External `<script src>` / stylesheet `<link>` | **0** |
| CSS `url(http…)` / `@import url(http…)` | **0** |
| Fonts | Sora Variable, Manrope Variable, Instrument Serif (regular + italic) — self-hosted via Fontsource, inlined as WOFF2 |
| Works from `file://` | ✅ double-click `dist/index.html` |
| Works offline / on a USB stick / static host | ✅ no network calls at runtime |

---

## Verified quality checklist

All flows below were exercised end-to-end in a real Chromium browser against the production build.

- [x] Loader completes and reveals every section; reveal-on-scroll animations fire.
- [x] Hero viewer: rotate, zoom, explode, inside view, 360° spin, reset, four finishes, hotspots, fullscreen enter/exit (`Esc`, ✕, backdrop click).
- [x] Fullscreen viewer stays crisp above the blurred backdrop at desktop and mobile sizes.
- [x] 3D Experience: scenes `01 → 04` reachable by scroll, chapter tabs, Next and Replay; callouts legible; studio finish picker switches the 3D model and adds the chosen finish to the bag.
- [x] Sound toggle switches Web Audio ambience on/off with correct labels.
- [x] Search: typing shows results, `ArrowDown` + `Enter` opens the product modal; submitting without selection opens the shop pre-filtered by query.
- [x] Product modal: variant switch, quantity, tabs, wishlist, add-to-bag opens the bag drawer with correct line items.
- [x] Shop: 7 cards with live rendered images, every filter chip, search chip and clear, quick add.
- [x] Compare: 2 selected → tray appears → modal table → remove; clearing resets everything.
- [x] Wishlist: toggle, drawer listing, move to bag, remove.
- [x] Bag: quantity ±, remove, totals, free-shipping meter, checkout validation, order confirmation + order stored + bag cleared.
- [x] Auth: sign up, account panel shows orders, sign out, sign in again.
- [x] About modal shows the owner credit **Chandrakumar Vishanan**; contact form validates and succeeds; newsletter rejects bad email and confirms valid ones.
- [x] Quick demo scrolls to the Experience and autoplays; wheel input stops it.
- [x] Mobile `390×844`: menu, owner credit, mobile search, section navigation, best-seller colour switch, add to bag, cart drawer, checkout — no horizontal overflow.
- [x] Zero console errors across all test runs.

---

## Browser support

| Platform | Status |
| --- | --- |
| Chrome / Edge (Chromium) | ✅ Primary target, fully tested |
| Firefox | ✅ WebGL + ES2020 supported |
| Safari 16.4+ (macOS / iOS) | ✅ WebGL 2 + `backdrop-filter` |
| Android Chrome | ✅ responsive layouts from 360 px |
| No WebGL / WebGL disabled | ✅ static studio render replaces the live hero canvas |
| `prefers-reduced-motion` | ✅ auto-motion and confetti reduced or skipped |

---

## Credits

| Role | Credit |
| --- | --- |
| **Concept, design, front-end & 3D** | **Chandrakumar Vishanan** |
| **Typography** | Sora & Manrope (Indian Type Foundry / Mikhail Sharanda), Instrument Serif (Instrument) — self-hosted via Fontsource under the SIL Open Font License |
| **3D engine** | [three.js](https://threejs.org/) — MIT License |
| **Build tooling** | [Vite](https://vite.dev/) & [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile) — MIT License |
| **Product icons** | Hand-drawn inline SVG set in `src/icons.js` |

AURA SOUND, its seven headphone models, copy, pricing, reviews and visuals are original fictional content created for this showcase.

<div align="center">

**© 2026 Chandrakumar Vishanan** — designed & built with care.

*Sound, sculpted in light.*

</div>
