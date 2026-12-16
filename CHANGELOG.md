# 📜 Changelog — MCU Nexus

All notable changes, additions, removals, and repository patches for **MCU Nexus** will be documented in this file. This project adheres to [Semantic Versioning](https://semver.org/).

## [1.5.4] — 2026-12-17
### ✨ Added
- **Doomsday Prep Catalog & Tier Stats (`doomsday.html`)**: Added *The Falcon and the Winter Soldier* (`the_falcon_and_the_winter_soldier_s1_e6`) and *Black Panther: Wakanda Forever* (`black_panther_wakanda_forever`) to `DOOMSDAY_CATALOG` (19 total titles), and added live title-count + total-runtime summaries on all three preparation tier buttons.
- **Scroll-Map "Back to Top" Button (`index.html`, `style.css`)**: Added a `↑` quick-jump button at the top of the floating phase rail (`#scrollMap`).

### 🎨 UI/UX & Polish
- **Vertical Layout Breathing Room**: Added `#main-content` flex column spacing (`20px` gap) and tightened padding on `.intro-metric`, `.mcu-next-up`, and `.mcu-dashboard` so the above-the-fold sections no longer stack flush against each other.
- **Redesigned Stat Cards & Quantum Radar Spotlight**: Replaced heavy left-border stripes on `.intro-metric` cards with top accent hairlines, right-aligned icon badges, and an inline progress bar in the **Complete** card; collapsed `#nextUpBanner` into a compact single-row spotlight bar (`Quantum Radar · Up Next`).
- **Redesigned Floating Phase Rail (`P1`–`P6`)**: Replaced blind 6px dots with crisp `P1`–`P6` pill buttons alongside a vertical scroll-progress rail (`#scrollMapFill`).

### 🛠️ Fixed
- **Phase Rail Clickability (`script.js`)**: Fixed `renderList()` so `window.updateJourneyUI()` re-runs once all `requestAnimationFrame` card batches finish rendering, preventing `P2`–`P6` from staying dimmed (`pointer-events: none`) after initial page load; raised `#scrollMap` `z-index` to `950`.
- **Service Worker & Asset Cache Sync (`sw.js`, all HTML pages)**: Synced `?v=1.5.4` cache-busting query strings across `index.html`, `doomsday.html`, `upcoming.html`, `shows.html`, `mcu-viewing-order.html`, `faq.html`, `changelog.html`, and `sw.js`.

---

## [1.5.3] — 2026-11-30
### ✨ Added
- **Road to Avengers: Doomsday (`doomsday.html`)**: Added a dedicated preparation hub featuring a live countdown to December 18, 2026, custom Latverian Emerald & Obsidian theme + hero artwork (`assets/doomsday-hero.jpg`), 3 preparation paths (*Speedrun Core*, *Theatrical Essentials*, *Complete Multiverse*), weekly pacing calculator, chaptered bulk toggles, and `.ics` calendar export synced with `localStorage`.
- **Personal Watchlist (`★`) & Quick-Start Presets**: Added per-card bookmarking (`mcu_watchlist`), a **⭐ My Watchlist** filter, and 1-click Quick-Start preset pills (*Marvel Studios*, *Infinity Saga*, *Mainline MCU 616*), with backward-compatible V2 backup support.
- **Bulk Actions & Undo Toasts**: Added **Mark All / Unmark** on TV group cards, **Mark Phase** in the Dashboard, a 4-second **Undo** toast on watch toggles, and a two-step **Reset All Watch Progress** control.
- **Achievement Notifications & Format Breakdown**: Added celebratory toasts when unlocking trophies, a **Movies / Episodes / Shorts & Extras** breakdown in the Dashboard, and **Download Progress Card (PNG)** in Export Progress.
- **Calendar Export & Recently Released (`upcoming.html`)**: Added **📅 Add to Calendar (`.ics`)** buttons on dated upcoming releases and separated past-dated 2026 releases into a **Recently Released** section.
- **Technical SEO (`robots.txt`, `sitemap.xml`, JSON-LD)**: Added `robots.txt`, `sitemap.xml`, self-referencing canonical URLs, absolute Open Graph tags, `WebApplication` schema on `index.html`, and `FAQPage` schema on `faq.html`.

### ⚡ Performance & UI/UX
- **In-Memory Caching & Progressive Rendering**: Added `watchedCache` and `prepareDataCache()` in `script.js`, chunked `renderList()` into `requestAnimationFrame` batches, and switched Google Fonts + `data.js`/`script.js` to non-blocking loading.
- **Scroll & Card Polish**: Aligned `contain-intrinsic-size` (`222px`/`188px`), removed per-card `backdrop-filter` and infinite `fallbackPulse` animations, replaced canvas `shadowBlur` with pre-rendered radial-gradient sprites, eliminated duplicate fallback card titles, and refined first-screen hierarchy with `#nextUpBanner` promoted and a **Locate** jump action.
- **Accessibility & Responsive Fixes**: Wrapped primary content in `<main>`, converted `.theme-dot`, `.scroll-map-node`, and `#floating-next-content` to `<button type="button">`, fixed mobile topbar/theme-pill overlap, and docked floating progress/Next-Up pills at the bottom on `<= 900px`.

### 🛠️ Fixed
- **Next-Up Queue Sorting**: Fixed `updateNextUpBanner()` to sort by `chronology` and `release_date` so descending (`New → Old`) mode always recommends the earliest unwatched title.
- **Broken TMDB Poster Requests**: Removed 35 dead `404` TMDB URLs from `POSTER_MAP` and fixed `body.view-list` CSS selectors to match current card classes.
- **Empty State & Modal Escaping**: Added `.empty-state-card` with a reset action when search/filters return zero results, replaced native validation popups with inline `#importFeedback`, and hardened HTML escaping + `TextEncoder`/`TextDecoder` V2 codecs.
- **Data & Journey Accuracy**: Fixed duplicate `chronology: 741` on *The Fantastic Four: First Steps* (`742` + `Phase 6` override) and tightened `matchesJourney()` to avoid loose `avengers` substring false positives.

---

## [1.5.2] — 2026-10-19
### ✨ PWA & Offline
- **Progressive Web App Manifest (`manifest.json`)**: Added a full Web App Manifest with Arc Reactor SVG and PNG icons, maskable icon definitions, and application shortcuts for installation on mobile and desktop.
- **Offline Caching Service Worker (`sw.js`)**: Implemented a multi-tiered Service Worker with network-first navigation fallback, stale-while-revalidate for local core assets, and offline font/image caching.
- **Favicon & OpenGraph Assets**: Provided vector `favicon/icon.svg`, high-resolution apple touch icons, and `mcu-embed.png` banner asset.

### ⚡ Performance
- **DOM Render Optimization**: Implemented `content-visibility: auto` with responsive `contain-intrinsic-size` across `.mcu-card` (450px grid / 380px compact / 50px list) and subpage grids, skipping layout and paint cycles for offscreen cards and eliminating stutter across 740+ titles.
- **Canvas Lifecycle Management**: Added `visibilitychange` listeners to pause background particle and nebula canvas animations when tabs are in the background.

### 🛠️ Fixed
- **Badge Modal Focus Trap Escape Key**: Resolved focus trap parameter mismatch ensuring `Escape` cleanly closes the achievement trophy modal.
- **TV Show Episode Watch Crash**: Fixed `renderBadge is not defined` crash when toggling episode watch state inside TV show group cards.
- **State Persistence Resilience**: Introduced `safeStorage` wrapper preventing storage crashes in privacy-restricted browser modes and hardened V2 backup codecs.
- **Phase 6 Classification & Scroll Map**: Updated `getItemPhase()` to assign releases starting July 2025 (*The Fantastic Four: First Steps*, *Avengers: Doomsday*) to Phase 6, added Phase 6 node to the Scroll Map, and tracked Phase 6 completion in the dashboard.
- **Subpage Theme & Menu Accessibility**: Synchronized `theme-*` classes to `document.documentElement` across `shows.html`, `upcoming.html`, `faq.html`, and `changelog.html`, unified `safeStorage` to eliminate unhandled `SecurityError` crashes, and added `Escape` key handling to close mobile menus.
- **Show Name Tooltips**: Added title attributes on show names in `shows.html` so truncated titles can be viewed on hover/tap.

---

## [1.5.1] — 2026-08-10
### 🛠️ Fixed
- **Search Initialization & Debounce Patch**: Implemented missing `debounce()` utility function in `script.js` to fix `Uncaught ReferenceError` when binding search input event listeners in Release and Chronological views.
- **Normalized Multi-Field Search Engine**: Upgraded `matchesSearchQuery()` with `normalizeSearchText()` and alias dictionary `SEARCH_ALIASES` for punctuation-insensitive search (e.g. matching `shield` to `S.H.I.E.L.D.`, `spiderman` to `Spider-Man`, `what if` to `What If...?`), and removed synthetic category label noise from title search.
- **Light Theme TDZ Initialization Fix**: Moved `THEME_DETAILS` declaration prior to theme application functions to prevent `ReferenceError: Cannot access 'THEME_DETAILS' before initialization` in Light Mode.
- **Defensive Filter DOM Guarding**: Added optional chaining guards around `hideWatched` DOM references in `restoreFilterState()` to prevent `TypeError` during filter state restoration.

---

## [1.5.0] — 2026-08-03
### ✨ Features & Upgrades
- **Dedicated SEO Viewing Order Guide**: Built a dedicated, search-engine-optimized page (`mcu-viewing-order.html`) featuring JSON-LD structured data schemas (`HowTo`, `FAQPage`, `ItemList`), Open Graph & Twitter Cards, and Phase 1–6 chronological vs. release order breakdowns.

---

## [1.4.1] — 2026-08-03
### 🛠️ Fixed
- **Dark Mode Page Transition Flash**: Scoped dark theme CSS tokens to `html.dark` in `style.css` and updated early `<head>` initialization scripts to prevent white background flashes when switching between pages.

---

## [1.4.0] — 2026-05-24
### ✨ Features & Upgrades
- **Interactive Changelog Hub**: Added a premium, fully interactive, offline-capable `changelog.html` dashboard detailing additions and removals.
- **Dynamic Timeline Filters**: Enabled button controls (`All`, `Added`, `Removed`, `Improved`, `Fixed`) to filter development timeline entries instantly with smooth transitions.
- **Full-Text Changelog Search**: Integrated localized search bar matching version tags, date fields, metadata, or bullet details in real-time.
- **Custom SVG Asset**: Created a custom `changelog.svg` menu item icon inside `assets/menubar/` to fit the sleek visual profile of the navigation panels.

### 🌐 Navigation Enhancements
- **Global Sidebar Sync**: Enhanced primary desktop topbars and mobile collapsible menus across `index.html`, `upcoming.html`, `shows.html`, and `faq.html` to integrate the active link leading seamlessly to the new hub.
- **MCU Mood Theme Synced**: Bound changelog styling elements, timeline lines, and category tags to local storage variables to allow instant theme styling (Wakanda Gold, Stark Red, TVA Orange, Sorcerer Supreme emerald, or Spider-Man blue).

---

## [1.3.5] — 2026-04-12
### ➕ Added
- **Disney+ Show Countdowns**: Implemented automated live show status countdown tracking columns inside `shows.html` using localized date metrics.

### ⚙️ Improved
- **Print View PDF Layout**: Upgraded `@media print` directives in `style.css` to format watch list print-outs in highly legible two-column columns, removing redundant visual assets during export.

### ➖ Removed
- **Redundant Inline Assets**: Deprecated outdated inline countdown vectors in favor of streamlined, responsive CSS tag rendering blocks.

---

## [1.3.0] — 2026-02-20
### ➕ Added
- **Quantum Radar Banner**: Launched the glassmorphic spotlight component on the home tracker page, calculating the user's recommended next chronological watch in real-time.
- **Character & Infinity Journeys**: Built horizontal scrolling journeys tags to allow watches to filter chronological paths solely targeting specified characters (Iron Man, Wanda, Thor, etc.) or Infinity Stones (Space Stone).
- **Progress Sharing Engine**: Engineered import/export dialog boxes to compress watch data patterns into copyable text strings.

### 🛠️ Fixed
- **Mobile Avatar Layouts**: Resolved a rendering bug where character avatar circles would stretch or distort horizontally on smaller responsive widths in Stark Red theme.

---

## [1.2.0] — 2026-01-05
### ➕ Added
- **Premium Theme Engine**: Added Wakanda Gold, Stark Red, TVA Orange, Sorcerer Violet, and Spider-Man theme set configurations.

### ⚙️ Improved
- **Select-All Filtering Panel Actions**: Introduced single-click controls to check or clear all studio lists inside search panels instantly.

### 🛠️ Fixed
- **Theme Contrast Transitions**: Fixed a bug where switching theme styles under dark/light settings caused search text parameters to briefly highlight in low-contrast white.

---

## [1.0.0] — 2025-11-10
### ✨ Core Foundations
- **Chronological & Release Timelines**: Initialized comprehensive offline Marvel tracker spanning Phase 1 to Phase 5.
- **Trophy & Milestone Achievements**: Designed six unique badges that unlock upon watch milestones (e.g. TVA Agent, Avenger Assembled, Iron Man Initiate).
- **Offline localStorage Sync**: Programmed full offline capabilities storing preferences and checked progress securely inside browser variables.

---
*Built with ❤️ for the Marvel fandom*
