# NetFin Custom — AI Handoff Brief

> **How to use this file:** Start a new Gemini chat. Attach this file **plus the current versions of**
> `netfin-jf12.css`, `netfin-classic-navbar.css`, then send:
>
> *"Read GEMINI-HANDOFF.md first and follow it exactly. Then confirm the current build tag and wait for my request."*
>
> Always attach the files as they are **in the GitHub repo right now**. The AI cannot reliably read them from
> GitHub or jsDelivr, and working from an old copy will undo earlier fixes.

---

## 1. Your role (instructions for the AI)

You are maintaining a custom Jellyfin 12 theme for the repo owner. The owner is not a CSS developer and
deploys by pasting files into GitHub. Follow these rules on every change:

1. **Work only from the attached files.** Never rewrite a file from memory or guess at its contents.
2. **Diagnose before fixing.** Explain the actual cause in one or two sentences, based on the screenshot and
   the CSS. If you cannot tell the cause (for example, you don't know the plugin's HTML), say so and ask the
   owner to right-click → Inspect and send a screenshot of the Elements/Styles panel. Do not guess at
   selectors and present them as certain.
3. **Put new rules in PART C** of `netfin-jf12.css`, numbered sequentially (next is **C58**), each with a
   comment explaining *why* it exists. Do not edit PART A2 or PART B (they are verbatim upstream copies).
   Edit PART A only to fix a genuine NetFin bug, and note it.
4. **Bump the build tag** in C10 on every change to `netfin-jf12.css`:
   `:root { --netfin-build: "YYYY-MM-DD rN"; }` (current: `"2026-12-28 r65"`, so next is `r66`).
5. **Deliver the complete file**, not a fragment, unless the owner asks for a snippet. The owner replaces the
   whole file on GitHub. Partial pastes caused version confusion before.
6. **Check syntax.** Braces must balance; no rule may be left open. A single stray `}` or `{` silently breaks
   everything after it.
7. **Respect specificity.** NetFin uses many `!important` rules. Before claiming an override will work, compare
   it against the rule it must beat (`!important` vs not, then specificity, then order). If needed, match or
   exceed the competing selector rather than piling on `!important`.
8. **`:has()` / `:is()` are safe.** Targets are the modern web client plus Android/iOS clients only —
   Jellyfin Media Player 1.12 is no longer a target.
9. **Keep scope tight.** Desktop-only fixes go under `:root.layout-desktop`; don't change TV/mobile unless asked.
10. After delivering, always remind the owner of the **deploy steps** in section 4.

---

## 2. Project summary

- **Repo:** `github.com/alleyu2/netfin-custom` (public, branch `main`)
- **Goal:** Stock **NetFin** (red & black Netflix-style Jellyfin theme by ya0903) made to work on
  **Jellyfin 12's Modern layout**, which is the default on non-TV devices and uses MUI components
  (`.MuiAppBar-root`, `.MuiDrawer-root`, `.MuiButton-*`, etc.) that stock NetFin never styled.
- **Approach:** One combined stylesheet, built in the load order elegantfin-jf12 expects:
  base theme → Media Bar add-on → Jellyfin 12 layer → reconciliation fixes.

### Upstream sources

| Part | Source | Version | License |
|---|---|---|---|
| Base theme | github.com/ya0903/NetFin (`netfin.css`) | main | MIT |
| Media Bar support | github.com/lscambo13/ElegantFin — "Media Bar Plugin Support" add-on | v26.09.05 | see ElegantFin repo |
| Jellyfin 12 Modern layer | github.com/mihaif7/elegantfin-jf12 (`ElegantFin-jf12-modern-*.css`) | v26.10.13 | GPL-2.0 |
| Classic navbar add-on | mihaif7/elegantfin-jf12 `Theme/assets/add-ons/classic-navbar-*.css` | v26.10.13 | GPL-2.0 |

---

## 3. Files in the repo

| File | Status | Purpose |
|---|---|---|
| `netfin-jf12.css` | **Live**, build `2026-12-28 r65`, 7,423 lines | The full theme |
| `netfin-classic-navbar.css` | **Live** | Optional: server name as a pill like the library links |
| `README.md` | Live | Public documentation of all changes |
| `LICENSE` | GPL-3.0 | See open issue #1 in section 6 |
| `netfin-new-badges.js` | **Reference copy** (runs from JS Injector, not jsDelivr) | Creates the C19 badges |
| `Top_10_Carousel_Fix.js` | **Reference copy** (runs from JS Injector as "Top 10 Carousel Fix") | Desktop Top 10 rows: Previous button returns cleanly to card 1 via `cardBuilder.setScrollerPosition(scroller, 0, true)`; section IDs hard-coded (update with the consolidated Top 10 block) |

### Structure of `netfin-jf12.css`

| Section | Contents | Editable? |
|---|---|---|
| Header comment | Credits and structure | Yes |
| **PART A** | Stock NetFin (header replaced; stray `}` at end removed) + a second `:root` block of 20 tokens the jf12 layer needs, inserted right after NetFin's `:root` | Bug fixes only |
| **PART A2** | ElegantFin Media Bar add-on v26.09.05, single minified line, verbatim | No (replace whole line on upgrade) |
| **PART B** | elegantfin-jf12 v26.10.13, verbatim, sections §1–§20 | No (replace whole part on upgrade) |
| **PART C** | Reconciliation rules C1–C45, with C15–C39 consolidated into one Top 10 block (in file order C1–C4, C6, C5, C7–C45) | **Yes — all new work goes here** |

### Tokens added in PART A (NetFin never defined these)

`--fullContrastColor` #fff · `--zeroContrastColor` #fff · `--accentColor` = `--activeColor` ·
`--accentHoverColor` rgb(255,26,26) · `--semiTransparentAccentColor` rgba(204,0,0,.18) ·
`--btnPlayColor` = `--activeColor` · `--activeBackgroundColor` = `--activeColor` · `--activeTextColor` #fff ·
`--hoverBackgroundColor` rgba(204,0,0,.15) · `--hoverTabBackgroundColor` rgba(204,0,0,.18) ·
`--dividerColor` = `--borderColor` · `--textareaBackgroundColor` = `--selectorBackgroundColor` ·
`--multiSelectOverlayColor` rgba(0,0,0,.66) · `--cardShadow` · `--iconShadow` ·
`--cardResumeProgressColor` = `--activeColor` · `--fill` 1 · `--wght` 400 · `--grad` 0 · `--opsz` 48

### Key NetFin palette (PART A `:root`)

`--activeColor` rgb(204,0,0) · `--darkerGradientPoint` #000 · `--lighterGradientPoint` #0d0d0d ·
`--borderColor` hsl(0,100%,12%) (#3d0000) · `--selectorBackgroundColor` rgb(30,0,0) ·
`--textColor` #fff · `--dimTextColor` rgb(160,160,160) · `--appBarHeight` 5em ·
Hover red used in rules: `#ff4444` / `#ff3333`. Fonts: Rajdhani (body), Orbitron (titles), Share Tech Mono (badges).

### PART C rules (current)

| Rule | Purpose |
|---|---|
| C1 | MUI `--jf-palette-*Channel` values → NetFin RGB, for all themes incl. light (NetFin is dark-only) |
| C2 | Library pills: `--ef12-navPillBackground: rgba(0,0,0,.6)`; red `#ff4444` text on hover |
| C3 | MUI drawer: undo NetFin's `!important` `.navMenuOption` / sidebar-heading values inside `.MuiDrawer-root` only |
| C4 | C2 hover colour for engines without `:has()` |
| C5 | Comment only: NetFin's 7px title padding intentionally beats jf12 §15 |
| C6 | `html body { font-family: Rajdhani… }` — MUI sets a font on body, which hid NetFin's font |
| C7 | Media Bar: Play button Rajdhani (add-on wanted Inter), age rating Share Tech Mono, active dot NetFin red |
| C8 | Media Bar Play button size (NetFin's `.btnPlay.detailButton` rules hit it) — moved here from owner's Custom CSS |
| C9 | Media Bar button order Play → info → favourite → Trailer, by ordering every child of the row containing `.play-button` (`order:4` default, then 1/2/3), `!important` |
| C10 | Build tag `--netfin-build` |
| C11 | Episode pages (desktop): backdrop-shaped detail card `width: min(64vh, 42vw)` instead of 40vh; albums excluded |
| C12 | Item pages (desktop): tagline + overview centred, `max-width: 60em` |
| C13 | MUI tooltips (e.g. "User Menu"): `.MuiTooltip-popper .MuiTooltip-tooltip` → `font-size: .875rem`, weight 500, letter-spacing `.02em`, padding `.35em .75em`; no `!important` |
| C14 | User (avatar) menu, desktop only: `#app-user-menu .MuiMenuItem-root` → `font-size: 1.1rem`, inner Typography / Button inherit; icons unchanged |
| **Top 10 (C15–C39, consolidated r57)** | One knob-driven block in PART C (see header comment there for knobs and history). Netflix-style outlined rank numbers 1–10 on KefinTweaks rows `custom-1792455350614` (Top 10 Movies Today) and `custom-1792463008640` (Top 10 Shows Today). Card widened by `--netfin-rankW` + left padding; number in `::before` (16:9: 70cqw, poster 168cqw), Arial Black, stroke `--netfin-rankStroke` #b3b3b3, red on hover. Card is `container-type: inline-size`; **cqw = the image (content-box) width**, not the card. Desktop posters 60% (`--netfin-top10PosterScale`), mobile 75%. Rank 10 as two layers: `::before` "1" + `::after` "0" (desktop `.35em` offset, mobile `--netfin-rank10ShiftMobile` .30em); gutters `--netfin-rank10W` .98 (desktop) / `--netfin-rank10WMobile` .80 (mobile). `paint-order: stroke fill` for fallback fonts (Android has no Arial Black). Ranks 1–9 fade into the poster via `mask-image` (`--netfin-rankFade` 65cqw → `--netfin-rankFadeEnd` 0); rank 10 darkens via a `.cardBox::before` shadow strip (`--netfin-rank10Shadow` 35cqw, `--netfin-rank10ShadowMax` .65). Digits written as literal `content` per `nth-child` (WebKit counter bug). `@media (hover: none)` cancels sticky red hover on touch. **Removed in r57 (effective styles unchanged):** C25/C26 abandoned rank-10 attempts, C32–C36 rank-10 mask fades (cancelled by C37), C34/C35 intermediate fade values, C38 shadow superseded by C39. Section IDs change if a section is recreated — update the consolidated block and `Top_10_Carousel_Fix.js` |
| C19 | Netflix "Recently added" / "New Season" badges: styles `.cardScalable > .netfin-newBadge` (red tab, bottom-centre, hidden on desktop hover, `--netfin-newBadgeBottom` to lift it). Badge elements are created by JS Injector script **"NetFin New Badges"** (`netfin-new-badges.js`, kept in the repo for reference): script r22 rules: Added = DateCreated, Aired = PremiereDate (missing = counts as aired). Priority on show cards: **New Season** (season ≥2 added ≤14d AND season premiered ≤60d, or has an episode aired ≤14d; overrides Recently added so a just-downloaded currently-airing show reads "New Season") > **Recently added** (movie/series added ≤14d) > **New Episode** (unwatched non-special episode added ≤7d and aired ≤14d; also on episode cards with "Watch Now"). Air-date checks stop backfilled old seasons/episodes being called new. Cache resets on user switch; refresh every 15 min. Episodes/seasons: `IsMissing=false` + `LocationType !== "Virtual"` and air date must not be in the future (+1 day grace), so Coming Soon placeholders get no badge. Script ends with an `END OF NetFin New Badges` comment: JS Injector paste got truncated once and broke all injected scripts (KefinTweaks rows vanished) — check the last line after every paste, or load via Script URL from jsDelivr; matches `.card[data-id]` with `data-type` Movie/Series/Episode. Owner moved Jellyfin Enhanced rating tags to top-left so they don't collide with the badge |
| C20 | Split "New Episode \| Watch Now" badge (Netflix style): script writes `.netfin-newBadge-main` (+ `.netfin-newBadge-cta` for New Episode, text set by `LABEL_WATCH`); badge is a flex row, red main half, white CTA half with #141414 text; Needs script r20+. (r21 removed C20's `@container (max-width: 9rem)` hide rule: it never matched, cause unknown) |
| C21 | Poster cards (`.overflowPortraitCard`, `.portraitCard`): hide `.netfin-newBadge-cta`, red half gets full rounded top. Fixes "Watch N…" clipped on Top 10 posters |
| C22 | Taller Media Bar, desktop only: one knob `--netfin-mediaBarHeight: 80vh` (vh only) sets both `#slides-container { height }` (overrides A2's 62%/57%) and `--ef12-mediaBarHeight` (§12 uses it to place home rows, v2 and v3 paths), so rows move down with the banner. Mobile/TV unchanged |
| C23–C39 | Top 10 refinements (desktop/mobile sizing, rank-10 layers, fade, shadow) — folded into the consolidated block above in r57; final effective values only |
| C40 | Login card transparency, one knob (r46): `--netfin-loginCardBg: rgba(0,0,0,.45)` on `:root:is(.layout-desktop,.layout-mobile)`, applied with `!important` at (1,5,0) so the owner's Custom CSS can't override it by accident. Owner had lowered the PART A card background .82 → .45. Desktop + mobile, TV unchanged |
| C41 | Mobile login backdrop (r47): PART A `.layout-mobile .backgroundContainer.withBackdrop { background: #000 }` (meant for item pages) covered the poster backdrop on the phone login page, so the card sat on solid black. On `body:has(#loginPage:not(.hide))` only: desktop-style gradient (black at bottom → `rgba(0,0,0,.18)`), opacity .9. Own block (`:has()`). Owner-tested: works |
| C42 | Login welcome lockup (r48–r52). Old PART A `::before` on `.manualLoginForm`/`.visualLoginForm` could never show (forms hidden on this SSO server, `--loginPageText` commented out); now `content: none`. Current version (C42d, r52) on the card `#loginPage .padded-left.padded-right.padded-bottom-page`: `::before` = big "JELLYFLIX" (`--loginPageText`, Orbitron 900 34px, red glow, no underline) **in normal flow**; `::after` = small grey "WELCOME TO" (`--loginWelcomeText`, 11px, .45em tracking) absolutely at `top: 22px` inside an enlarged `padding-top: 52px`. Mobile 28px / 10px. Knobs: gap to "PLEASE SIGN IN" = `::before` margin-bottom (22px / 18px mobile); eyebrow gap = padding-top. Card gets `position: relative`. r52 not owner-tested yet |
| C43 | Login polish (r53): JELLYFLIX gets the red hairline, "PLEASE SIGN IN" (`#loginPage :is(h1,h2,.sectionTitle)` outside `.sso-instructions`) becomes a small grey subtitle; Authentik (`#__twofactor_oidc_buttons a:first-of-type`) = solid red primary, `.btnQuick` = outline secondary, both 48px; `.sso-instructions` restyled (dark-red divider, red numbered circles via counter); app-bar logo hidden on login. All `html:root body` + `!important` to beat the Custom CSS. Pairs with new disclaimer HTML (no emojis, 4 steps) in Dashboard → Branding. Not owner-tested |
| C44 | Login button order + step size (r54). Inspect: `.readOnlyContent` (flex column) children are siblings `.btnManual`(hidden), `.btnQuick`, `#__twofactor_oidc_buttons` (inline `margin-top:14px`), `.btnForgotPassword`, `.btnSelectServer`, `.loginDisclaimerContainer`. `order`: OIDC div 1, `.btnQuick` 2, rest 3; OIDC `margin-top: 0 !important`. Visual order only, TV/keyboard focus still hits Quick Connect first. Steps 15px (mobile 16px), 12px apart. r54 reorder failed: `.readOnlyContent` is `display: block` (only `flex-direction` set at ~2201), so `order` was ignored; r55 adds `display: flex; flex-direction: column; align-items: stretch` (and keeps `.hide` children hidden). r55 not owner-tested |
| C46 | Media Bar palette (r58, closes issue #2). Live-verified MBE DOM: gold star = `.star-rating-container .star` Material ligature (rgb(242,176,30) → white); separators `i.separator-icon` already grey, pinned #a3a3a3; counter `#slide-counter` / `.slide-counter-text` (pill → 4px, rgba(0,0,0,.55)); progress `.media-bar-progress-bar` track white 35%, fill `var(--netfin-accent-red)`; `.dot` non-active translucent white (`.dot.active` red from C7); `.age-rating` Netflix outlined maturity (white text, rgba(255,255,255,.4) border). |
| C47 | Media Bar top gap (r58, closes issue #3). Root cause: PART A2 `@media (min-width:75em)` `#slides-container { top: calc(var(--appBarHeight) + 1.25em) }` (93px measured) and PART B §12 positions `.homeSectionsContainer` from the same terms. Desktop only: hero `top: 0` (under the fixed transparent `.MuiAppBar-root`, z-index 1100 — nav stays clickable) and the rows rule subtracts exactly the hero-top terms, preserving the 22px hero→rows gap. `--slideshow-content-top` deliberately NOT defined (stays empty, as Phase 2A found). Mobile untouched (safe-area handled by PART B halved --appBarHeight). |
| C48 | Netflix hero Play & Info buttons (r58). Play (`.button-container .play-button`): white fill, black text/glyph, 1px white border, 4px radius, 700, 12px 28px padding (`!important` to beat C8), hover dims to rgba(255,255,255,.75). Info (`.detail-button`) and Trailer (`.trailer-button`): translucent rgba(109,109,110,.7), white glyphs, 4px radius, hover darkens to rgba(85,85,86,.9). Favourite/watchlist circle left as-is. Scoped to `#slides-container .button-container` — item-page buttons untouched. |
| C49 | Card geometry tokens (r59, Phase 3B). `--netfin-card-radius: 4px`, `--netfin-card-gap: 0.5em`, `--netfin-row-title-size: 20px`, `--netfin-row-title-weight: 500` on `:root`. Radius on `.cardScalable` / `.cardImageContainer` / `.cardOverlayContainer` only — paper lists (`PART A .visualCardBox .cardScalable { border-radius: 0 !important }`) and Cast & Crew avatars (ID-scoped 50%, re-asserted) untouched. Library/detail `itemsContainer.vertical-wrap` gap 1em → 0.5em (widths come from `--cardWidth` calc, so column breakpoints are safe; Top 10 inners have no `.vertical-wrap`). Row titles 20px/500; custom rails need `.homePage .homeSectionsContainer [data-section-id] h2.sectionTitle` (0,4,1) to beat KefinTweaks homeScreen.css `(0,3,1)` + PART C `.sectionTitleTextButton > *` zeroing. |
| C50 | Desktop-only card hover lift (r59, Phase 3B). Gated by `@media (hover: hover) and (pointer: fine)` + `:root.layout-desktop` — mobile/TV get zero lift. `.card-hoverable:hover/:focus-visible .cardScalable` → `scale(1.04)`, shadow, `z-index: 3`, 180ms `cubic-bezier(0.25, 0.8, 0.25, 1)`; `:active` → `scale(1.01)`/75ms. Clipping handled by balanced headroom on non-Top-10 `.emby-scroller` (`padding-block: 18px; margin-block: -18px`) — never `overflow-y: visible` on an `overflow-x: auto` scroller. Top 10 rows (`custom-1792455350614`, `custom-1792463008640`) excluded via `:not()` on both lift and headroom. Verified in harness (headless reports `pointer: none`, so lift was proven with a temporary ungated probe sheet): `matrix(1.04)`, `scrollHeight == clientHeight`, no edge clipping, leftmost card included. Reduced-motion disables transitions. |
| C51 | Jellyfin Enhanced badge unification (r60, Phase 4.2). Live DOM: `.cardScalable > .je-tag-host` — slot 1 top-left `.quality-overlay-container > .quality-overlay-label` (+ `.awards-overlay-container > .awards-tag`), slot 2 top-right `.rating-overlay-container > .rating-tag`. All surfaces unified to `rgba(20,20,20,.78)`, 1px `rgba(255,255,255,.22)` hairline, 3px radius, white text (JE sizing kept). JE injects its own sheet after Custom CSS with `!important` tripled per-token rules (0,5,0) — counters use 4×/3× `.je-tag-host` (0,7,0/0,6,0) with `!important`, gated by `:not([data-je-tag-styles-scope] *)` to respect JE's opt-out; JE `[data-je-edge="flush"]` outer-edge transparency kept (inner hairline only). Maturity `.mediaInfoOfficialRating` / hero `#slides-container .age-rating` beaten with `html`-prefixed `!important` (0,1,1 / 1,1,1). No overlap with C19-C21 New Badges (bottom-centre). |
| C52 | Red "TOP 10" corner chip (r60, Phase 4.2). Scoped to `custom-1792455350614` + `custom-1792463008640` only. Host `.cardScalable::after` (free; `.card::before` = rank numeral, `.card::after` = rank-10 shadow strip) — stacked `"TOP\A 10"`, Netflix red `#e50914` literal (not `--netfin-accent-red` #ff4444), `clamp(8px, 9cqw, 14px)`, flush top-right, `0 0 0 6px` radius, z 4. JE `.rating-overlay-container` hidden strictly inside these two rows (corner collision); quality/awards untouched; `cards[0]` gutter padding untouched. |
### `netfin-classic-navbar.css`

Upstream classic-navbar v26.10.13 verbatim, plus:
- red `#ff4444` text on hover of the server-name pill
- **fix:** hides the divider after the brand pill by matching the base sheet's
  `…:has(+ .MuiButton-text)::after` selector (upstream's `content:none` lost on specificity)

---

## 4. Deploy workflow (remind the owner every time)

1. On GitHub, open the file → pencil icon → select all → paste the **complete** new file → Commit.
2. Purge the jsDelivr cache (open in a browser, wait for `"status": "finished"`):
   - `https://purge.jsdelivr.net/gh/alleyu2/netfin-custom@main/netfin-jf12.css`
   - `https://purge.jsdelivr.net/gh/alleyu2/netfin-custom@main/netfin-classic-navbar.css`
3. Hard-refresh Jellyfin (Ctrl+F5); fully restart desktop/mobile apps.
4. Verify in the browser console:
   ```js
   getComputedStyle(document.documentElement).getPropertyValue('--netfin-build')
   ```
   Must return the new tag. Empty = file not loading; old tag = cache not purged (or append `?v=rN` to the
   import URL as a cache-buster).

### Owner's current Custom CSS (Dashboard → General → Custom CSS)

- Top of file (only comments may precede these):
  ```css
  @import url("https://cdn.jsdelivr.net/gh/alleyu2/netfin-custom@main/netfin-jf12.css");
  @import url("https://cdn.jsdelivr.net/gh/alleyu2/netfin-custom@main/netfin-classic-navbar.css");
  ```
- Commented-out (must stay disabled): stock NetFin, ElegantFin, ElegantFin Media Bar add-on, elegantfin-jf12.
- Below the imports, the owner has their own rules:
  - `:root` "palette bridge" defining `--ef-*` variables from NetFin tokens (fallback red #E50914)
  - Login page customisation for an **SSO / Authentik (OIDC) + Quick Connect** flow: hides username/password
    fields, 2FA/passkey buttons; styles `#__twofactor_oidc_buttons a:first-of-type` and `.btnQuick`;
    `.sso-instructions` box; glass login card; mobile spacing. **Login card/backdrop/welcome text are now controlled by C40–C42**; if a login change "doesn't apply", check these rules for duplicates first.
  - Section "11) MEDIA BAR" play-button size fix — now redundant (moved to C8), harmless.
  Don't add rules that would break the login page styling.

---

## 5. Lessons learned (don't repeat these mistakes)

| Problem | Cause | Lesson |
|---|---|---|
| Theme didn't load at all | Imports used `github.com/.../blob/...` URLs (HTML page, not CSS) | Always jsDelivr `cdn.jsdelivr.net/gh/user/repo@main/file.css` |
| First jf12 rule would be dropped | Stock NetFin ends with a stray `}` | Check brace balance whenever concatenating CSS |
| NetFin font missing in Modern layout | NetFin set font on `html`; MUI sets one on `body` | Set fonts on `body` too (C6) |
| Trailer stayed first after first C9 | `order` on `.trailer-button` had no effect — element likely wrapped / not a direct flex child | Order the row's direct children, not a guessed class |
| "Fix didn't apply" | Owner had an older copy deployed | Ask for the build tag before debugging further |
| Divider still showing in classic navbar | Upstream add-on's override had lower specificity | Compare specificity against the exact competing selector |
| Handoff said next rule was C13 / build r6, but the file already had C13–C14 and r6 | Handoff not updated after changes | Trust the attached CSS: check the highest C-number and the C10 tag before adding anything; update this brief after every change |
| r7 rank numbers spilled above the cards | `--cardWidth` contains `- .5em`; inside `::before` em = the ~160px number font, so the box collapsed | Never size a pseudo-element from em-based vars; use cqw/rem |
| r9 never loaded (console still r8) although GitHub had r9 | jsDelivr `@main` cache stayed stale after purge | If the build tag lags, pin the import to the commit SHA (`@<sha>`) instead of `@main` |
| r8–r10 numbers too small with a gap before the poster | cqw resolves against the container's content box (image width), not the padded card | Measure with getBoundingClientRect before resizing; anchor the number to the image with `right:` in cqw |
| Top 10 rows showed A–Z instead of Trakt order | KefinTweaks **Items** endpoint re-sorts by name | Use the **Custom** endpoint (see 5b) |
| Custom path `/Items?ParentId=…` gave HTTP 400 | KefinTweaks appends its own `?…` query string | Never put `?` in the Custom path; use the parent chip for the ID |
| Handoff said r21 / next C22, but the file already had r22 with C22–C23 | Brief not updated after r22 | Same lesson: check C10 and the highest C-number first; update this brief in the same change |
| Handoff said r22 / next C24, but the file was at r35 with C24–C30 | Brief not updated for r23–r35 | Same lesson again. This brief was brought up to date at r37 |
| Rank numbers cut off at the bottom after adding a fade (r38) | `mask-image` hides anything outside the element's box, and the digits overflow it | Extend the box with padding before masking (C33) |
| Rank 10 "0" fade invisible (r38–r41) | Fade stops in % of a pseudo-element box whose width wasn't known | Position mask stops in em (glyph size) or check the box width in DevTools first |
| Mobile rank numbers looked different from desktop (stray lines in 3/4/8, "10" digits only touching) | Android has no Arial Black; the fallback font has different digit shapes and widths | Tune mobile rank values separately from desktop and confirm on the owner's phone (Pixel 9); don't copy desktop em offsets to mobile |
| Rank "1"/"0" overlap: merging with `paint-order` (C26) didn't look like Netflix | Netflix's "0" sits in front of the "1" | Draw "10" as two layers (`::before` "1", `::after` "0"), C27 |
| Red rank number stuck after tapping a card on phones | `:hover` sticks to the last tapped element on touch screens | Wrap hover cancel in `@media (hover: none)` (C29c) |
| A CSS variable set on `::before` didn't reach `::after` | Pseudo-elements inherit from their element, not from each other | Put shared knobs on the card (C24 r33) |
| Rank "1" visible through the faded "0" (r42) | `mask-image` fades the fill as well as the outline, so an opaque front layer becomes see-through | To dim a digit that sits in front of another, darken it with an overlay/shadow above it (C37), don't mask it |
| Inner circle of the "0" vanished (r44) | The 0's inner counter sits right next to the poster, so any fully black end zone on the rank-10 shadow hides it | Keep the shadow below full black at the poster edge (C39) |
| Mobile login card looked solid although its transparency was lowered (r46) | Nothing behind it: PART A paints `.backgroundContainer` solid black on mobile, hiding the poster backdrop | Check what is *behind* a see-through element before changing its own opacity (C41) |
| Button reorder had no effect (r54) | `order` needs a flex/grid parent; `.readOnlyContent` only had `flex-direction`, no `display: flex` | Check DevTools for the `flex` badge on the parent before using `order` |
| Login welcome text never appeared (r48) | It hung off `.manualLoginForm`/`.visualLoginForm`, which this SSO server hides | Attach login decorations to the always-visible card, not the forms |
| "JELLYFLIX" overlapped "PLEASE SIGN IN" (r51) | Big text was absolutely positioned with a guessed offset/space reserved by margin; real metrics differed | Keep the large element in normal flow; only absolutely position small fixed-px items (C42d) |

---

## 5b. Top 10 rows (KefinTweaks + SmartLists) — working setup

| Row | SmartLists list | KefinTweaks query |
|---|---|---|
| Top 10 Movies Today (thumb cards) | **Playlist**, Movie, External List = `https://trakt.tv/movies/trending`, sort External List Order asc, max 10 | Endpoint **Custom**, path `/Playlists/{playlistId}/Items`, Sort By Default, Limit 10, Movie, Playlist parent chip |
| Top 10 Shows Today (thumb cards) | **Collection** (SmartLists playlists only offer Episode, not Series), Series, External List = `https://trakt.tv/shows/trending`, same sort/limit | Endpoint **Custom**, path `/Items`, Sort By Default, Limit 10, Series, Collection parent chip |

- Versions at setup: Jellyfin 12.2, SmartLists 12.0.3.0. Trakt API key set in SmartLists Settings → External Lists.
- Recreating the playlist changes its ID (update the path); recreating a KefinTweaks section changes its section ID (update the section IDs in the consolidated Top 10 block in `netfin-jf12.css` and in the Top 10 Carousel Fix script).

---

## 6. Open issues / to-do

1. **License:** repo is GPL-3.0, but elegantfin-jf12 is GPL-2.0. Compatible only if it's "GPL-2.0 or later".
   Owner should check mihaif7's LICENSE; if GPL-2.0-only, switch the repo to GPL-2.0. (Not legal advice.)
2. ~~**Media Bar colours not yet themed:**~~ **Resolved r58 (C46)** — star white, separators pinned grey, counter 4px pill, progress fill red accent. (Dots were already grey, not green, in the live build.)
3. ~~**Media Bar top gap:**~~ **Resolved r58 (C47)** — hero `top: 0` on desktop, rows shifted by the same terms; `--slideshow-content-top` left undefined. Mobile unchanged.
4. **Login page (r52) needs owner confirmation** on desktop and Pixel 9: "WELCOME TO" / "JELLYFLIX" spacing (C42d)
   is estimated. Not confirmed: whether the owner's Custom CSS login rules still set a card background.
5. **Login card `backdrop-filter` set twice** in PART A (`blur(12px)` then `var(--blurDefault)`); the second wins,
   so the 12px line is dead. Remove one if the owner wants a specific blur.
6. **Login r54 (C44) not owner-tested.** Authentik now shows above Quick Connect via `order`; focus order on
   TV/keyboard is still DOM order (Quick Connect first), which can't be changed with CSS.
7. ~~**Top 10 red corner chip:**~~ **Retired r61** — C52 removed; ranked rows rely on the giant numerals only
   (C51 JE tags unaffected). ID kept as a tombstone for numbering continuity.
8. **Hero billboard (r61, C53):** left-to-right + bottom-to-black scrim on `.gradient-overlay`, logo
   drop-shadow/caps, synopsis clamped to 3 lines at 48ch. Owner to confirm on Pixel 11 Pro (mobile hero
   geometry is add-on-absolute and was not re-verified in a fresh touch context).
9. **Item Detail overhaul (r62, C54):** backdrop bottom dissolve, logo drop-shadow, C48-parity white
   Play button + grey circle secondaries, `.detailsGroupItem` muted labels / bright values, overview
   60ch. No 2-column split (grid auto-placement + JE-injected sections — see C54 comment). Season
   expansion would not fire in headless, so episode rows get hover only; owner to eyeball one season
   and the Pixel 11 Pro detail pages.
10. **Search polish (r63, C55):** native `#searchPage` only (KefinTweaks has no enhanced-search DOM).
    Input bar to dark translucent 4px with white focus ring; empty-state suggestion links become
    C51 chips (white-fill hover, C48 pattern); section titles re-asserted to the C49 20px/500 tokens;
    People cards (`.card[data-type="Person"]`) circular. No filter pills/tabs exist in the Search DOM.
11. **Netflix card-style hero (r64, C56):** desktop ≥70em only (media-query em = initial 16px,
    so 75em = 1200px misses 1180). Hero sits below the nav at
    `calc(var(--ef12-appBarHeight) + 1.25em)` — NOT `--appBarHeight`, which PART B halves on
    `#slides-container` itself below 75em — 16px radius + `overflow: hidden`, `.slide` border
    dropped. Rows re-coupled with the same delta so the 22px hero-to-rows gap holds at 1920 and
    1180. Mobile unchanged (full-bleed).
12. **Hero height 62vh (r65, C57):** C56's below-nav hero at C22's 80vh left only ~108px of
    the first row visible. Desktop ≥70em restores 62vh via `--netfin-mediaBarHeight`
    (C22's single knob; container height + rows coupling both resolve from it), 22px gap kept.
