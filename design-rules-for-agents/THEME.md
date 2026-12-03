# Design and Front-End Rules (THEME.md)

General design system and front-end rulebook for **every website or software UI I build**, for any brand, product or client. Read it fully before starting a new site or restyling an existing one, then follow it. It is the single source of truth: decisions made here are not re-discussed per project.

- Sections 1 to 17 are **universal**. They apply to any project.
- The colour tokens in section 4 are the **default theme**. Use them for every new project unless a different brand is specified.
- **Appendix A** lists the sites already built with these rules (MST Automations and related sites): real file paths, live URLs and project-specific facts. Use them as working reference implementations, never as requirements for unrelated projects.
- If a project's CSS and this file disagree, fix the project (or update this file in the same commit).

---

## 0. Read the project first (mandatory, before any UI change)

Do not apply this file blindly. Before touching any UI, the agent must understand the project completely, then apply these rules **to that project's reality**.

1. **Read `AGENTS.md` and `README.md` in full** (and any `CLAUDE.md`, `docs/`, `CONTRIBUTING`, `.env.sample`, API docs). If a file is missing, say so and learn the same things from the code.
2. **Learn what the project is**: purpose, users, main features, who uses which screen, on which devices.
3. **Learn the codebase**: folder structure, entry point, how routes/pages are registered, template and static folders, how JS files are loaded and in what order, shared state and globals, database and models, auth and sessions, background jobs.
4. **Learn the APIs and data flow**: every endpoint the pages call (method, payload, response, auth, rate limits), what is server-rendered and what is fetched, what the JS expects back. A UI change must not break a payload, an element id, a class name or a response shape that code depends on.
5. **Learn the project's own rules**: its "do not" lists, anti-patterns, deploy and caching rules (CDN, static versioning), CSP, testing checklist, naming conventions, legacy files marked "not loaded". Project rules about behaviour, security and deployment win over this file; this file governs look, UI patterns and front-end technique.
6. **Read the actual UI code** you will change: the templates, CSS, JS and any element ids or selectors the JS uses. Open the running site (or run it locally) and look at it at the sizes in section 9 before designing anything.
7. **Write down the plan** (what changes, what must not change, how it will be tested), then implement. Apply only the rules that fit: keep the project's stack where it already works (section 2), keep its URLs and ids unless they are part of the task, and migrate toward these rules step by step instead of rewriting everything.
8. **Test like the project does**: run it, click through every changed screen, check the console, check every API call still works, and update the project's `AGENTS.md` / `README.md` with the new UI patterns in the same commit.

If something in the project is unclear or contradicts this file, stop and ask instead of guessing.

---

## 1. Principles

1. **Dark first, light supported.** Deep blue-black backgrounds, translucent "glass" surfaces, one accent colour. Add a light theme when the product is data-heavy.
2. **One accent colour.** Everything interactive that is not a status uses it. Status colours (green, red, amber, sky) only ever mean status.
3. **Calm, not busy.** Few borders, soft shadows, generous radius, small motion (120 to 400 ms, ease-out).
4. **Works on every screen.** Phone portrait and landscape, tablet, laptop, large display, and always-on wall displays. Test all of them.
5. **Light on bytes and battery.** Prefer the lightest tool that does the job, pause work when the page is hidden, lazy-load what is not visible.
6. **Every screen has an address.** Navigation is URL based (section 3.2), so links, refresh, back and forward all work.
7. **Never trust the browser cache.** Changed static files get new names or a version hash.
8. **Accessible by default.** Visible focus, labels, `aria-*` on custom controls, reduced-motion support, 44px touch targets, contrast on every colour a user can pick.
9. **Plain, honest copy.** Short, specific text. No hype, no invented numbers or features.

---

## 2. Technology rules

### 2.1 What is allowed
- Base: semantic HTML + CSS (custom properties) + JavaScript. No build step is required.
- **Allowed:** jQuery, Bootstrap, Tailwind CSS, Font Awesome, Phosphor, Material/Lucide/Bootstrap Icons, Chart.js, CodeMirror, htmx, Alpine.js, date and utility libraries, and any other JS/CSS library or icon set that fits the job.
- **Not allowed unless I explicitly ask: React** (and React-based frameworks such as Next.js, Remix). Vue, Angular or Svelte are also not the default; ask first.
- Default preference when nothing is specified: vanilla JS and the inline Phosphor SVG sprite (section 7), because they add no dependency. Choosing a library is fine when it saves real work; do not avoid one out of principle.

### 2.2 How to use libraries without breaking the theme
- One library per job: one icon family per UI, one CSS framework per site, one chart library per site.
- **The tokens in section 4 stay the source of colour.** Libraries are configured from them, not the other way round:
  - **Bootstrap:** set `data-bs-theme="dark"` and map the variables, e.g. `--bs-body-bg: var(--bg); --bs-body-color: var(--text); --bs-border-color: var(--border); --bs-primary: var(--accent); --bs-primary-rgb: var(--accent-rgb); --bs-border-radius: var(--radius-sm); --bs-body-font-family: var(--font)`. Restyle `.btn-primary`, `.form-control` focus ring and `.card` to match section 8.
  - **Tailwind:** extend `theme.colors` with the tokens (`bg`, `surface`, `border`, `text`, `muted`, `accent`, `accent-strong`, `success`, `danger`, `warning`) via `rgb(var(--x-rgb) / <alpha-value>)` or direct `var()`; set `fontFamily.sans` to Inter and `borderRadius` to the radius scale. Do not scatter raw hex values in class names.
  - **Font Awesome / any icon font or SVG set:** colour with `currentColor`, size in `em`, one weight style per UI (regular for idle, solid/fill for active). Do not mix two families in one screen.
  - **jQuery / htmx / Alpine:** fine for DOM, AJAX and small interactions. Keep the URL rules of section 3.2 (htmx: use `hx-push-url`; jQuery: update `history` when you swap content).
  - **Charts / editors:** take series and UI colours from the tokens (`--accent`, `--success`, `--danger`, `--warning`, `--info`), dark backgrounds, muted gridlines (`--border`).
- Pin exact versions (never `latest`), load from a reputable CDN (cdnjs, jsDelivr, unpkg) or self-host, add SRI hashes when the CDN supports it, and list the origins in the CSP.
- Fonts: **Inter** (400, 500, 600, 700) for UI, **JetBrains Mono** for code, ids and codes. Use `preconnect` for Google Fonts, or self-host.

### 2.3 Code structure
- **Backends are Flask, FastAPI or Django. Use Jinja2 templates by default** (Flask: built in; FastAPI: `Jinja2Templates`; Django: either its own template language, which has the same `extends`/`block`/`include` model, or the Jinja2 backend). Pages are server-rendered HTML.
- **Template inheritance is mandatory as soon as there is more than one HTML file.** Never copy the `<head>`, nav, footer or scripts into each page:
  - `base.html` holds the document shell: `<head>` (meta, fonts, CSS with `?v=`), the icon sprite include, app bar/nav, flash/toast container, footer, shared scripts, and the blocks `{% block title %}`, `{% block head %}`, `{% block content %}`, `{% block scripts %}`.
  - Every page is `{% extends "base.html" %}` and fills only the blocks. Use a second-level base (`base_auth.html`, `base_admin.html`, `_standalone.html`) when a family of pages shares a different shell; it extends `base.html` or stands alone when it must work without static assets.
  - Repeated pieces are partials: `{% include "_icons.html" %}`, `_navbar.html`, `_footer.html`; repeated widgets with parameters are macros in `_macros.html` (`{% macro field(name, label, type="text") %}`, `button`, `card`, `badge`, `stat`). Name partials with a leading underscore.
  - Per-page data comes from the view as context variables; shared values (static base URL, version, CSP nonce, current user) come from a context processor (Flask), `TemplateResponse` context/globals (FastAPI) or a context processor (Django), not from each view.
  - Let Jinja autoescape stay on; use `|tojson` to pass data to JS and `|safe` only for trusted markup.
  - Keep logic out of templates (loops, conditionals, formatting filters are fine; business rules are not).
  - A single-file static site (one `index.html`) does not need inheritance; the moment a second page appears, extract `base.html`.
- Hand-written CSS lives in files, not inline styles, except for tiny standalone pages that must work without static assets.
- Classic `<script>` tags in a documented order, one IIFE per file, cross-file sharing through `window.*`. Never declare the same top-level `const`/`let` in two files (shared global scope: the second one throws).
- Look elements up by id; do not rename ids in templates without updating the JS.

---

## 3. Routing and URLs (always)

### 3.1 Rule
**Build multi-page, URL-addressable websites. Do not build single-page apps where everything happens on one URL and views are swapped by JavaScript, unless I say so for that project.**

### 3.2 What that means
- Every distinct screen has its own URL. Identity goes in the **path**; view state goes in the **query string**.
  - Path parameters (a thing): `/devices/42`, `/users/7/edit`, `/p/AbC123`, `/projects/acme/settings`.
  - Query parameters (how to look at a list): `/orders?status=open&sort=date&page=2&q=chair`, `/settings?tab=display`, `/devices/42?range=7d`.
- Filters, search text, sorting, pagination, selected tab, selected item, date range and view mode live in the query string, so **refresh, back/forward, bookmarks and shared links restore exactly what the user saw.**
- Use real navigation first: `<a href="...">` for links, `<form method="get">` for filters and search, `<form method="post">` for changes (POST/redirect/GET). JavaScript enhances these (progressive enhancement); it must not replace them.
- If JavaScript updates part of a page without a reload (htmx, fetch, jQuery), reflect the new state in the URL with `history.pushState` (new screen) or `history.replaceState` (filter tweaks), and handle `popstate`. The same URL opened fresh must render the same state on the server.
- Tabs are links to `?tab=name` (or sub-paths), not hidden JS-only panels. Wizards and multi-step flows use `/step/1`, `/step/2` or `?step=2`.
- Use consistent URL style: lowercase, hyphens, no trailing-slash ambiguity (pick one and redirect the other), human-readable slugs where it helps, canonical URLs for duplicates.
- Provide proper error URLs/pages: 404 for unknown paths, 403/401 with a login redirect (`/login?next=/devices/42`), 405/500 pages in the same theme.
- Do not put secrets in URLs (passwords, OTPs, session tokens). Identifiers that are not secrets are fine. Short-lived links (email verification) should land on a confirm page that needs a click to act.
- Allowed overlays: small secondary UI that does not need a link (confirm dialogs, toasts, popovers, colour pickers). A full settings screen, a detail view or anything the user may want to share or return to gets a URL.
- Exceptions: when I explicitly ask for an SPA, dashboard-in-one-page, kiosk or game-like app, follow that instruction for that project and still keep deep links where cheap.

### 3.3 Checklist for routing
- [ ] Can I copy the address bar at any point and open it in another tab to get the same screen?
- [ ] Does refresh keep filters, tab, page and selection?
- [ ] Do back and forward behave?
- [ ] Are links real `<a href>`, openable in a new tab with middle-click?

---

## 4. Design tokens (default theme)

Names are fixed so components can be copied between projects. Define them on `:root`.

### 4.1 Glass UI: the default for new sites (dark, wallpaper or gradient background)

```css
:root {
  --bg: #07090e;                         /* page background under the wallpaper */
  --surface: rgba(20, 24, 33, 0.72);     /* glass card / tile / pill */
  --surface-solid: #131720;              /* opaque card (settings, modals, forms) */
  --surface-2: rgba(255, 255, 255, 0.055);   /* inputs, chips, secondary buttons */
  --surface-3: rgba(255, 255, 255, 0.10);    /* hover, toggle off, range track */
  --border: rgba(255, 255, 255, 0.10);
  --border-strong: rgba(255, 255, 255, 0.20);
  --text: #eef1f7;
  --text-2: #b6bdcd;                     /* secondary text */
  --muted: #7f879b;                      /* hints, labels, icons at rest */
  --accent: #8b8bff;                     /* highlights, focus, links, selected */
  --accent-strong: #6366f1;              /* gradient end, button shadow */
  --accent-soft: rgba(139, 139, 255, 0.16);
  --on: #34d399;                         /* "active / on / online / success" colour */
  --on-2: #22d3ee;                       /* gradient end for the active colour */
  --on-soft: rgba(52, 211, 153, 0.16);
  --danger: #f87171;  --danger-strong: #ef4444;  --danger-soft: rgba(248, 113, 113, 0.15);
  --warning: #fbbf24; --warning-soft: rgba(251, 191, 36, 0.15);
  --info: #38bdf8;
  /* channel triplets so glows can be translucent AND themeable */
  --accent-rgb: 139, 139, 255;  --accent-strong-rgb: 99, 102, 241;
  --on-rgb: 52, 211, 153;       --on2-rgb: 34, 211, 238;
  --on-accent: #ffffff;                  /* text on an accent button (dark text if the accent is light) */
  --radius: 18px;  --radius-sm: 12px;
  --font: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
  --shadow: 0 10px 34px rgba(0, 0, 0, 0.35);
  color-scheme: dark;
}
```

Background: a fixed full-screen `.bg` layer (wallpaper image with `background-size: cover`, or a gradient) and a `.scrim` over it:

```css
.scrim { background:
  radial-gradient(1000px 600px at 15% -10%, rgba(99, 102, 241, 0.20), transparent 60%),
  linear-gradient(180deg, rgba(5, 7, 11, calc(var(--scrim-a, .66))), rgba(5, 7, 11, calc(var(--scrim-a, .66) + .18))); }
```
`--scrim-a` (0.30 to 0.95) is the user-adjustable wallpaper darkness. With no wallpaper, use the same scrim over `--bg`.

### 4.2 Data UI: dark and light (tables, forms, dashboards full of numbers)

Theme switch = `data-theme="dark|light"` on `<html>`; tokens are redefined per theme. Dark is default; remember the choice in `localStorage` and apply it with a tiny inline script before first paint (fall back to `prefers-color-scheme`).

| Token | Dark | Light |
|---|---|---|
| `--bg` | `#0a0c11` | `#f4f5f9` |
| `--surface` / `-2` / `-3` | `#11141b` / `#171b24` / `#1e2330` | `#ffffff` / `#f6f7fb` / `#eceef5` |
| `--border` / `--border-strong` | `rgba(255,255,255,.07)` / `.14` | `#e4e7ef` / `#cfd4e0` |
| `--text` / `--text-2` / `--muted` | `#e8eaf0` / `#b4bacb` / `#7f879c` | `#121826` / `#3f4659` / `#6b7385` |
| `--accent` / `--accent-strong` | `#7c7cff` / `#6366f1` | `#5b5bf0` / `#4f46e5` |
| `--accent-soft` / `--accent-ring` | `rgba(124,124,255,.14)` / `.45` | `rgba(91,91,240,.10)` / `.35` |
| `--success` | `#34d399` (soft `.14`) | `#059669` (soft `.10`) |
| `--danger` | `#f87171` (strong `#ef4444`, soft `.14`) | `#dc2626` (soft `.09`) |
| `--warning` | `#fbbf24` (soft `.14`) | `#b45309` (soft `.11`) |
| `--info` | `#38bdf8` (soft `.14`) | `#0284c7` (soft `.10`) |
| `--shadow` | `0 1px 2px rgba(0,0,0,.4), 0 8px 28px rgba(0,0,0,.28)` | `0 1px 2px rgba(16,24,40,.05), 0 6px 20px rgba(16,24,40,.06)` |
| `--shadow-lg` | `0 20px 60px rgba(0,0,0,.55)` | `0 24px 60px rgba(16,24,40,.18)` |
| `--appbar-bg` | `rgba(10,12,17,.72)` | `rgba(244,245,249,.78)` |
| `--bg-glow-1` / `-2` | `rgba(99,102,241,.16)` / `rgba(14,165,233,.10)` | `.10` / `.08` |

Shared: `--radius-sm: 8px; --radius: 12px; --radius-lg: 16px; --appbar-h: 64px (58px on phones); --bottomnav-h: 0px (64px + safe area on phones)`.

Body background: `background-color: var(--bg)` plus two fixed radial glows: `radial-gradient(900px 500px at 10% -10%, var(--bg-glow-1), transparent 60%), radial-gradient(800px 500px at 100% 0%, var(--bg-glow-2), transparent 60%)`.

Light-mode rule: status text colours get darker (`#059669`, `#dc2626`, `#b45309`) so they pass contrast on white. Never reuse dark-mode pastels on light backgrounds.

### 4.3 Marketing / landing pages

`--bg #0b0d17`, `--bg-2 #0f1221`, `--surface rgba(255,255,255,.04)`, `--surface-2 .07`, `--border rgba(255,255,255,.09)`, `--text #eceefb`, `--muted #9aa0bd`, `--accent #6366f1`, `--accent-2 #8b8bff`, `--green #34d399`, `--red #f87171`, `--radius 18px`, `--shadow 0 20px 60px rgba(0,0,0,.45)`. Gradient text: `linear-gradient(120deg, #8b8bff, #c4b5fd 60%, #6366f1)` clipped to the text. Same family as the glass UI; keep the accent pair identical.

### 4.4 Colour roles

| Colour | Use | Never use for |
|---|---|---|
| Indigo `#8b8bff` / `#6366f1` | Primary buttons, focus ring, selected tab/chip, links, progress, icon tint in chips and card titles | Success/error meaning |
| Emerald `#34d399` (+ cyan `#22d3ee` gradient end) | Active, on, online, success, saved, match | Decoration |
| Red `#f87171` / `#ef4444` | Off, failed, destructive, offline, danger zone | Primary actions |
| Amber `#fbbf24` | Warning, stale, "check this" | Success |
| Sky `#38bdf8` | Info and numeric "value" badges | Primary actions |
| Greys (`--text-2`, `--muted`) | Secondary text, idle icons | Anything that must be read quickly |

Gradients: primary button `linear-gradient(180deg, var(--accent), var(--accent-strong))` (landing: 135deg); active toggle `linear-gradient(90deg, var(--on), var(--on-2))`; active card `linear-gradient(150deg, rgba(var(--on-rgb), .26), rgba(var(--on2-rgb), .10) 70%), var(--surface)`.

### 4.5 A different brand?
If a project has its own brand colour, keep **all other tokens and every component rule** and change only `--accent`, `--accent-strong`, `--accent-soft`, `--accent-rgb`, `--accent-strong-rgb` (and the scrim glow). Check contrast of `--on-accent` text on the new accent.

### 4.6 User-selectable colours (pattern)
Let the user pick colours when the product is used for long periods (settings screen). Rules:

- Only CSS variables carry colour. Components use `var(--accent)` and `rgba(var(--accent-rgb), .3)`; **never** hard-code `rgba(99,102,241,...)` or `rgba(52,211,153,...)` in components.
- One JS function derives all variables from two hex values (`accent`, `on`) and a `gradient` flag:
  - `--accent` = picked colour; `--accent-strong` = same hue, lightness minus 0.17 (min 0.28), or the same colour when gradient is off.
  - `--on` = picked colour; `--on-2` = hue plus 28 degrees, same saturation and lightness, or the same colour when gradient is off.
  - `--accent-soft`, `--on-soft` = the colour at 0.16 alpha; `--*-rgb` = comma-separated channels.
  - `--on-accent` = dark text when luminance (0.2126 R + 0.7152 G + 0.0722 B, 0..1) is above 0.62, otherwise white.
- Persist the picked values (e.g. `localStorage["ui"]`) and the **derived variables** (`localStorage["theme"]`); an inline `<script>` in `<head>` replays them onto `document.documentElement.style` before first paint (no flash of the default theme).
- Presets (10 each): accent = Indigo `#8b8bff`, Blue `#60a5fa`, Sky `#38bdf8`, Teal `#2dd4bf`, Green `#4ade80`, Lime `#a3e635`, Amber `#fbbf24`, Orange `#fb923c`, Rose `#fb7185`, Violet `#c084fc`. Active colour = Emerald `#34d399`, Cyan `#22d3ee`, Blue `#60a5fa`, Indigo `#818cf8`, Violet `#c084fc`, Pink `#f472b6`, Red `#f87171`, Orange `#fb923c`, Amber `#fbbf24`, Lime `#a3e635`. Plus a circular HSV colour wheel (hue = angle, saturation = radius, brightness slider 45% to 100%) and a hex field for keyboard users.

---

## 5. Typography

- Family: Inter everywhere; JetBrains Mono for tokens, codes, ids, hex values and code blocks.
- Base: 14px (data UI) or 16px (marketing), line-height 1.5 to 1.65, `-webkit-font-smoothing: antialiased`, `-webkit-text-size-adjust: 100%`.
- Weights: 400 body, 500 labels and muted text, 600 buttons and names, 700 headings and big numbers.
- Headings use negative tracking: `letter-spacing: -0.01em` (small) to `-0.03em` (hero/clock). Uppercase micro-labels: 11 to 12px, weight 600, `letter-spacing: .06em` to `.14em`, colour `--muted`.
- Changing numbers (clocks, countdowns, counts) use `font-variant-numeric: tabular-nums`.
- Scale (px): 11 micro, 12 to 12.5 hint/label, 13 to 14 body, 15 buttons, 16 to 17 names, 20 to 24 section titles, hero `clamp(2.2rem, 6vw, 4rem)`, big clock `clamp(3rem, 15vw, 5.2rem)`.
- Use `clamp()` for fluid sizes; no fixed pixel heroes.

## 6. Shape, spacing, depth, motion

- Radius: cards 16 to 20px, large tiles 18px, inputs and buttons 12px, chips and pills 999px, icon buttons 10 to 12px, icon boxes 12 to 14px, logo/avatar tile 18px.
- Spacing scale: 4, 6, 8, 10, 12, 14, 16, 18, 24, 32. Page padding 16px (10px on short landscape phones, 28px on big desktop). Card padding 18px (12px on short landscape). Grid gaps 8 to 16px.
- Borders: 1px `var(--border)`; hover `var(--border-strong)`; selected `var(--accent)` plus `0 0 0 3px var(--accent-soft)`.
- Glass: `background: var(--surface); backdrop-filter: blur(12px to 14px) saturate(1.2)` (always add the `-webkit-` prefix). Remove the blur when the screen is dimmed or where it costs frames.
- Shadows: soft and large (`--shadow`); coloured glow only for active states and primary buttons: `0 8px 22px rgba(var(--accent-strong-rgb), .3)`.
- Motion: `--ease: cubic-bezier(0.2, 0.8, 0.2, 1)`. Press = `transform: scale(.975 to .98)` 120 ms. Dialogs and cards pop in: `from { opacity:0; transform: translateY(14px) scale(.96) }` 350 ms. Rows rise in staggered: `translateY(8px)` 400 ms, +40 ms per item. Toggle thumb 250 ms. Always add:
  ```css
  @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } }
  ```

---

## 7. Icons

**Default family: Phosphor Icons 2.1.x (MIT), regular weight for idle, fill weight for active states.** Other families are allowed (Font Awesome, Lucide, Material, Bootstrap Icons) when a project needs them; follow the usage rules below either way. Use **one family per UI**.

### 7.1 Usage rules (any family)
- Icons inherit colour (`currentColor`) and are sized in `em` (set `font-size` on the parent): 15px in chips, 17 to 21px in buttons, 24px in tiles.
- Idle icons `--muted`; active `--on`; danger `--danger`; tint in chips, card titles and tabs `--accent`.
- Icon-only buttons need `aria-label` and `title`. Decorative icons get `aria-hidden="true"`.
- Test that every icon id/class referenced in templates and JS exists.

### 7.2 Dependency-free option: inline SVG sprite (default)
- One partial `_icons.html` (or hidden `<svg>` at the top of `<body>`) containing `<symbol id="i-NAME" viewBox="0 0 256 256" fill="currentColor">...</symbol>` per icon; filled variants end in `-f` (`i-power-f`). No CDN, no icon font, works offline.
- Use: `<svg class="ic"><use href="#i-gear-six"/></svg>`. CSS: `.ic { width: 1em; height: 1em; fill: currentColor; flex: none; }`.
- Build the sprite by downloading `https://cdn.jsdelivr.net/npm/@phosphor-icons/core@2.1.1/assets/regular/NAME.svg` (and `fill/NAME-fill.svg`), stripping the outer `<svg>` and wrapping the inner paths in a `<symbol>` (ten-line script: fetch each file, `re.search(r"<svg[^>]*>(.*)</svg>", svg, re.S).group(1)`, emit the `<symbol>`, join, wrap in a hidden `<svg style="position:absolute" width="0" height="0" aria-hidden="true">`).
- In JS build icons the same way (`'<svg class="ic"><use href="#i-' + name + '"/></svg>'`).

### 7.3 Icon-font option
Phosphor web (`<i class="ph ph-name">`, `ph-fill` for filled) or Font Awesome (`<i class="fa-solid fa-name">`) are fine when a library already loads them. Pin the version, load the CSS once, and colour with `currentColor`.

### 7.4 Concept to icon map (Phosphor names; reuse the same meaning across projects)
Settings `gear-six` - Home `house` - Calendar/schedule `calendar-dots` - Timer `timer` - Logout `sign-out` - Login `sign-in` - User `user` - Users `users` - Device/board `cpu` - Light `lightbulb` - Fan `fan` - TV `television` - AC `snowflake` - Speaker `speaker-high` - Plug/socket `plug` - Generic power/switch `power` - Temperature `thermometer` - Humidity `drop` - Weather `cloud-sun` - Location `map-pin` - Clock `clock` - Uptime `clock-countdown` - Refresh `arrows-clockwise` - Security `shield-check` - Success `check-circle-f` - Error `x-circle-f` - Warning `warning-f` - Info `info` - Image `image` - Search `magnifying-glass` - Add `plus` - Edit `pencil-simple` - Delete `trash` - Copy `copy` - Show/hide password `eye` / `eye-slash` - Email `envelope-simple` - Phone `phone` - Key `key` - Chart `chart-bar` - Fullscreen `arrows-out-simple` / `arrows-in-simple` - Colours `sparkle` / `palette` - Back `arrow-left` - Google `google-logo`.

### 7.5 Choosing a device/feature icon from its name
When items have user-typed names, pick the icon by regex on the lower-cased name: `fan|cooler|exhaust|blower` fan; `light|lamp|bulb|led|tube|strip|chandelier` lightbulb; `mcu|board|esp|cpu|node|controller` cpu; `tv|television|monitor|screen|display` television; `ac|air con|cool|freez|fridge` snowflake; `speaker|music|audio|sound|stereo` speaker-high; `charger|plug|socket|extension|outlet|switch` plug; default power.

---

## 8. Components (copy these specs)

### 8.1 App bar / top bar
- Data UI: sticky bar, height 64px (58 on phones), `background: var(--appbar-bg); backdrop-filter: saturate(160%) blur(14px)`, bottom border. Brand (logo 38px rounded 10 to 12px + title 16px/700 + subtitle 12px muted), spacer, actions.
- Glass UI: transparent top bar: brand left, status pill, icon buttons right.
- **On phones, if the page has a fixed bottom nav, remove `backdrop-filter` from the app bar.** An ancestor with a filter becomes the containing block for `position: fixed` children and pins the nav inside the header.

### 8.2 Status pill
Height 32 to 36px, pill radius, 1px border, glass background, 8px dot + text. States via `data-state`: `connecting`/`checking` (accent dot, pulse 1.2s), `online` (`--on`, border `rgba(var(--on-rgb), .35)`, dot glow), `warning` (amber), `down` (red). When a live connection is lost, mark live values "stale" instead of silently showing old data.

### 8.3 Buttons
- Primary: gradient accent, `--on-accent` text, 600 weight, min-height 46 to 48px, radius 12, glow shadow; hover `filter: brightness(1.08)`; active `scale(.98)`.
- Secondary/ghost: `--surface-2` background, 1px `--border`, hover `--surface-3` and `--border-strong`.
- Danger-ghost: red text on `--danger-soft`; a destructive confirm uses solid `--danger-strong`.
- Icon button: 34 to 40px square, radius 10 to 12, glass/`--surface-2`.
- Busy state: disable, show a 16px spinner, restore text afterwards.
- Focus: `outline: 2px solid var(--accent); outline-offset: 2px` on `:focus-visible` for everything interactive.

### 8.4 Toggle tile (on/off control)
A `<button role="switch" aria-checked>` with icon box, toggle and name + state text. Sizes: min row 120 to 176px (160 to 200px desktop), padding 16px (20 desktop), icon box 44px/24px glyph, toggle 44x26 with a 20px thumb. Active: gradient background and border, icon box `--on-soft` with glow, toggle gradient, state text `--on`, filled icon variant shown. Unknown state: opacity .8; "last known, not confirmed live": hollow dot.

### 8.5 Chips, badges
- Info chip: 30px pill, `--surface-2` background, accent icon 15px, bold value. Decide visibility in one function (`renderChips()`), never by toggling `.hidden` ad hoc.
- Badge: small pill, soft background + same-hue text: on (`--success`), off (`--danger`), value (`--info`), warning, accent, muted; optional 6px dot.
- Choice chips: radio group of pills; selected = `--accent-soft` background, accent border and 3px ring.

### 8.6 Cards and stats
- Card: `--surface-solid` (glass UI) or `--surface` (data UI), 1px border, radius 16 to 18, padding 18, gap 14; `.card-title` 14px/700 with an accent 18px icon.
- Stat card: icon box + big value (22px/700) + label (12px muted); allow wrapping text, `min-width: 0`.

### 8.7 Forms
- Label 12.5px/600 `--text-2` above the control; hint 12px `--muted` below. Inline validation messages under the field, in `--danger`.
- Input: `--surface-2` background, 1px `--border`, radius 12, padding 14px 16px, font 15 to 16px (iOS does not zoom at 16px); focus `border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft)`.
- Leading icon: wrapper `position:relative`, icon at `left: 13px`, input `padding-left: 42px`; trailing action (show password) 36px button at `right: 5px`.
- Switch row: label + sub-text left, toggle right (44x26 pill) for every boolean setting.
- Range: 6px track `--surface-3`, 22px white thumb with 3px accent border.
- Password strength meter: 4 segments (weak red, fair amber, good sky, strong green) plus text; confirm field shows match/mismatch.
- OTP/code entry: one box per digit (1.5px border, radius 12), auto-advance, backspace goes back, paste splits digits.
- Select: native `<select>` styled as an input. No custom dropdown widgets unless a library provides them.
- Forms submit with real `<form>` posts or GETs (section 3); keyboard Enter submits; disable the button while busy.

### 8.8 Tabs and navigation
- Desktop tabs: pill group; active = `--accent-soft` + inset 1px `rgba(var(--accent-rgb), .4)`, accent icon. Tabs are links (`?tab=` or sub-paths).
- Phones (<= 760px) data UI: tabs become a **fixed bottom nav** (`--bottomnav-h: calc(64px + env(safe-area-inset-bottom))`, 2 to 5 equal columns, icon 22px over 11.5px label, active = accent text without background).
- Tab labels collapse to icons at <= 520px.

### 8.9 Dialogs, sheets, toasts, loading
- Confirm dialog returns a Promise<boolean>; Escape and overlay click cancel; focus is trapped; destructive dialogs focus Cancel first. **Never use `alert()`, `confirm()` or `prompt()`.**
- Full-screen sheet (settings and similar): `position: fixed; inset: 0; overflow-y: auto; overscroll-behavior: contain`, sticky header (Back, title, Save) and sticky tabs; two columns from 640 to 760px up. A sheet that is a whole screen gets a URL (section 3).
- Toast: types success/error/warning/info with icon and progress bar; set text with `textContent`; at most 3 to 4 on screen. Glass UI: top-centre (`left: 50%`, width `min(420px, 100vw - gutter)`, below the safe-area top). Data UI: top-right on desktop, full-width above the bottom nav on phones (`bottom: calc(var(--bottomnav-h) + 12px)`).
- Loading: skeleton rows on first load (never a blank table), button spinners for actions, a full-page overlay only for long jobs.

### 8.10 Tables that become cards
Make the table's wrapper a CSS **container** (`container-type: inline-size; container-name: list`). When the wrapper (not the viewport) is narrower than ~980px, rows become a grid of cards (`@container list (max-width: 980px)`); long logs do the same at ~620px. Each `<td>` has a `cell-*` class and a `data-label` shown in card mode. Sorting and filters stay in the query string (section 3). Bulk actions: header checkbox with indeterminate state, selection bar, "select all".

### 8.11 Colour picker
Row of 34px round swatches (10 presets + a conic-gradient "custom" swatch); selected = white 2px ring + accent halo + centre dot. Custom opens a panel with a 156px (128px on short landscape) wheel (`conic-gradient(from 90deg, #f00, #ff0, #0f0, #0ff, #00f, #f0f, #f00)` under a white radial gradient, black overlay = 1 - brightness), a brightness range, a hex input (monospace, uppercase) and a live gradient preview. Pointer events with `setPointerCapture`, `touch-action: none`.

### 8.12 Standalone / auth card
Centered glass card (max-width 420px, padding 36x32, radius 20, `backdrop-filter: blur(14px) saturate(1.2)`), 64px gradient logo square (radius 18, 1px white border, glow `0 8px 28px rgba(99,102,241,.25)`), title 1.45rem/700, muted subtitle, staggered `rise` animation, full-width primary button, footer links divided by a 1px border. Success/error variants use green/red gradient icon squares. Build these pages with inline CSS so they work before static assets are deployed.

---

## 9. Layout and responsive rules

### 9.1 Breakpoints
| Context | Rule |
|---|---|
| Large screens, two columns | `(min-width: 900px) and (min-height: 561px)`: side column (300 to 380px, sticky) + main area, page padding 28px |
| Short landscape phone | `(orientation: landscape) and (max-height: 560px)`: no page chrome waste, two columns, padding 10px; `(max-height: 430px)`: list tiles become one-row (icon, text, toggle); `(max-height: 330px)`: smaller again |
| Small portrait phones | `(max-width: 440px) and (orientation: portrait)`: brand text hidden, pill full width; `<= 380px`: tighter tiles |
| Data UI | `1180px`, `980px` (single column), `760px` (bottom nav, no blur on app bar), `420px` (very small) |
| Sheets/settings | 2 columns from `640px`; tab labels hidden at `<= 520px` |

Always test: 320 wide, 375x812 portrait, 740x360 and 740x290 landscape, 768x1024 tablet, 1280x800, 1440x900 and a large display.

### 9.2 Rules
- Use `100dvh` (with a `100vh` fallback line before it) for full-height shells so mobile browser bars do not clip content. Respect safe areas: `padding: max(var(--pad), env(safe-area-inset-top)) ...`. Set `viewport-fit=cover`.
- `min-width: 0` on every grid/flex child that holds text; truncate with `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`.
- Prefer container queries for components inside variable-width panels; media queries for page layout.
- No horizontal page scroll at any width.
- Offer a **layout setting** where a screen has real alternatives (for example clock/summary above or beside the controls on large screens, 2x2 grid or 4-in-a-row): store it per device (section 10), apply it with a `data-*` attribute on the shell.

### 9.3 Always-on / wall displays (pattern)
For pages left open 24x7 on a phone or tablet:
- No page scroll inside the shell, big tiles, big clock, optional idle dim (`body.dim .shell { filter: brightness(.38) saturate(.8) }`, blur removed, seconds hidden), Wake Lock, pause live connections when the screen is hidden for N seconds, reconnect with exponential back-off.
- **Let the browser hide its address bar.** Chrome only collapses it when the page can scroll. In landscape keep `html, body { overflow-y: auto }` and add `body::after { content:""; display:block; height: 72px }`; the shell is `dvh`-sized so it grows into the freed space.
- Offer a Fullscreen button (`document.documentElement.requestFullscreen({ navigationUI: 'hide' })`, hidden if unsupported), an optional "fullscreen on first tap" setting (needs a user gesture, so listen for `click`), and make the site installable (`/manifest.webmanifest` with `display: "standalone"` and `display_override: ["fullscreen","standalone"]`, a no-op service worker `/sw.js` served from the root with `Service-Worker-Allowed: /`).

---

## 10. Per-device display settings (pattern)

- Stored in `localStorage` (never sent to the server). Defaults live in one `DEFAULT_UI` object; `mergeUi()` fills missing keys so old saved data never breaks.
- Applied instantly through one API (`UI.set(path, value)` / `UI.reset()`); every input is bound with `data-ui="path.to.key"` (checkbox, range with `data-scale`, select with `data-num`).
- Adding an option = add it to `DEFAULT_UI`, handle it in `applyUi(changedKey)`, add a `data-ui` input.
- Typical options: which info chips show, 12/24-hour clock, seconds, date, wallpaper on/off and darkness, layout, haptics, colours, idle dim, pause-when-hidden delay, keep-screen-on, fullscreen on first tap, confirm logout.
- A tiny inline script in `<head>` applies the options that affect first paint (no-wallpaper class, scrim alpha, theme variables).
- Every `localStorage` access is wrapped in try/catch (private mode, blocked storage); the page must render correctly without it.

---

## 11. JavaScript conventions

- `'use strict'`, `const`/`let`, arrow functions, no transpiling required. Shared state on `window.*`; load order documented in the template.
- Typical split: a `ui` file (toasts, confirm, loading, theme toggle, `escapeHtml`, time formatting), then feature files, then one entry file that orchestrates.
- Template data (JSON from the server) lives in globals declared in one inline script. **Never put user or server strings into `innerHTML`**: use `textContent` or `escapeHtml()`.
- Polling: refresh only while the page is visible (`document.visibilityState === 'visible'`) and stop timers on `visibilitychange`. De-duplicate concurrent refreshes; never leave a button stuck in the busy state; show "Network error" toasts.
- Time: show everything in the product's timezone with `Intl.DateTimeFormat(..., { timeZone })`, not the browser's.
- Fetch: same-origin URLs, JSON with `Content-Type: application/json`.
- Websocket/MQTT/SSE clients: callbacks must be functions (assigning `null` can throw: use a `noop`), reconnect with back-off, close on `pagehide`.
- Service workers only for installability or real offline support (no accidental caching of authenticated pages).

---

## 12. Performance, battery and accessibility

- No render-blocking third-party scripts beyond what the page needs; defer the rest. Fonts with `preconnect` and `display=swap`. Icons inline when possible.
- Lazy-load images below the fold; give images `width`/`height`; allow wallpapers to be switched off (data and OLED battery); cache geolocation and slow API results.
- Remove `backdrop-filter` when dimmed or where it costs frames. Animate `transform` and `opacity` only.
- Pause timers, sockets and polling while hidden; resume instantly on return.
- Accessible: `aria-label` on icon buttons, `role="switch"` + `aria-checked` on toggles, `role="radiogroup"` for choice chips, `aria-live` for toast container and status pill, `role="dialog" aria-modal` for sheets, focus trapping in dialogs, labels tied to inputs, visible `:focus-visible`, `prefers-reduced-motion`, `color-scheme` meta, touch targets >= 40px (44px for primary controls).
- Contrast: body text on glass >= 4.5:1; check every user-selectable accent (dark text on light accents via `--on-accent`).

---

## 13. Static assets, caching and security headers

- **A changed static file gets a new filename** (`app.css` becomes `app2.css`) or a version query (`?v=<hash>`); never edit a deployed asset in place and hope. If assets are served from a CDN/bucket separate from the app, upload the new files first, then deploy the app; old pages keep working during the gap. Editing in place requires a CDN invalidation.
- Every CSS/JS link carries `?v={{ version }}` (env var, else the git commit id, else a content hash). Never drop it.
- A deploy that references a new asset before it is uploaded shows an unstyled page: say so in the release note.
- Content-Security-Policy: scripts `'self'` + the static host + a **per-request nonce** for inline scripts (`nonce="{{ csp_nonce }}"`); no inline event handlers (`onclick=`) on user pages; styles allow `'unsafe-inline'` + the font host; images `https:` and `data:`; `connect-src` lists API/websocket origins; `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`.
- Headers on every page: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` limited to what is used, HSTS in production, `Cache-Control: no-store` for personal pages.
- Cookies: `HttpOnly`, `Secure` in production, `SameSite=Lax`. State-changing requests check Origin / Sec-Fetch-Site.
- Static marketing sites: serve from a mounted folder, long cache for versioned files, absolute links to production URLs only.

---

## 14. Transactional email theme

Works in Gmail, Outlook and Apple Mail.

- Palette: page `#07090e`, card `#141821` (nested box `#1a1f2b`), border `#262b36`, text `#eef1f7`, muted `#b6bdcd`, dim `#7f879b`, accent `#8b8bff` / `#6366f1`, good `#34d399`, danger `#f87171`.
- Layout: centred 520px column, brand mark (40px gradient square with the initial + brand name), card with radius 20 and padding 32x28, h1 22px/700, body 15px/1.65, footer 12px dim with the site link.
- Components: gradient button (bulletproof `<td bgcolor>` + inline gradient), code box (monospace 38px, letter-spacing .28em, "Valid for N minutes"), data table (index, label in accent, value in monospace), notice line (muted or red).
- Rules: tables and inline styles only; **every dark surface has a `bgcolor` attribute** so it survives style stripping; `<meta name="color-scheme" content="dark">`; hidden preheader text; plain-text alternative part; no required external images (brand mark is CSS); escape every dynamic value and URL-encode query parameters; never put codes in the subject line; link text is a verb ("Verify email", "Go to login").

---

## 15. Page templates (what to build)

1. **Control panel / dashboard**: top bar (brand, status pill, fullscreen, settings, logout), hero (clock/summary + chips), toggle tiles, choice chips, wallpaper + scrim.
2. **Settings**: a screen with its own URL, tabs as `?tab=`; a "Display" tab for device-local options (instant), other tabs for server data (explicit Save, send only changed fields), danger zone last.
3. **Auth pages**: standalone glass card; views for login, recover, reset, register (form, code entry, success); the Google button is a secondary glass button with the multicolour G.
4. **Data tool**: app bar, stats strip, form card (sticky left on desktop), list card with filters and bulk bar, bottom nav on phones.
5. **Admin**: sidebar (drawer on phones), stat tiles, search + sort row, table with bulk actions, modal forms.
6. **Landing page**: sticky nav that gains blur and a border on scroll, hero with gradient headline and two buttons (primary + ghost), feature cards with icons, links to real products only, footer. Responsive to 320px, no horizontal scroll.
7. **Error / confirm pages**: standalone card with a green or red status icon, in the same theme.

---

## 16. Starter kit for a new site

`templates/base.html` (Jinja2; every page extends it):

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <meta name="color-scheme" content="dark">
  <meta name="theme-color" content="#07090e">
  <title>{% block title %}Site name{% endblock %}</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="{{ static_base_url }}/css/site.css?v={{ static_version }}">
  {% block head %}{% endblock %}
</head>
<body>
  {% include "_icons.html" %}   {# inline SVG sprite, or load your icon library #}
  <div class="bg" style="background-image:url('{{ static_base_url }}/img/wall.jpg')"></div><div class="scrim"></div>
  {% include "_navbar.html" %}
  <main class="shell">{% block content %}{% endblock %}</main>
  {% include "_footer.html" %}
  <script nonce="{{ csp_nonce }}">/* tiny pre-paint script: saved theme variables */</script>
  {% block scripts %}{% endblock %}
</body>
</html>
```

`templates/devices.html` (a page):

```html
{% extends "base.html" %}
{% block title %}Devices - Site name{% endblock %}
{% block content %}
  {% from "_macros.html" import card %}
  {% call card("Devices") %} ... {% endcall %}
{% endblock %}
{% block scripts %}<script src="{{ static_base_url }}/js/devices.js?v={{ static_version }}"></script>{% endblock %}
```

Plain-HTML skeleton of the same page (for a one-file static site):

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <meta name="color-scheme" content="dark">
  <meta name="theme-color" content="#07090e">
  <title>Page - Site name</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/site.css?v=VERSION">
</head>
<body>
  <div class="bg" style="background-image:url('/img/wall.jpg')"></div><div class="scrim"></div>
  <main class="shell"> ... </main>
</body>
</html>
```

```css
/* site.css: minimum base. Paste the section 4.1 tokens above this. */
*, *::before, *::after { box-sizing: border-box; }
html { -webkit-text-size-adjust: 100%; -webkit-tap-highlight-color: transparent; }
body { margin: 0; min-height: 100vh; min-height: 100dvh; font-family: var(--font); color: var(--text);
  background: var(--bg); -webkit-font-smoothing: antialiased; overflow-x: hidden; }
.bg { position: fixed; inset: 0; z-index: -2; background-size: cover; background-position: center; }
.scrim { position: fixed; inset: 0; z-index: -1; pointer-events: none;
  background: radial-gradient(1000px 600px at 15% -10%, rgba(var(--accent-strong-rgb), .2), transparent 60%),
              linear-gradient(180deg, rgba(5,7,11,.66), rgba(5,7,11,.84)); }
.ic { width: 1em; height: 1em; fill: currentColor; flex: none; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.card { background: var(--surface-solid); border: 1px solid var(--border); border-radius: var(--radius); padding: 18px; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 46px; padding: 0 20px;
  border-radius: var(--radius-sm); border: 1px solid var(--border); background: var(--surface-2); color: var(--text); font: 600 15px/1 var(--font); cursor: pointer;
  transition: transform .12s var(--ease), background .2s, filter .2s; }
.btn:active { transform: scale(.98); }
.btn-primary { border-color: transparent; color: var(--on-accent); background: linear-gradient(180deg, var(--accent), var(--accent-strong));
  box-shadow: 0 8px 22px rgba(var(--accent-strong-rgb), .3); }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } }
```

---

## 17. Checklist before shipping any page

- [ ] I read the project's `AGENTS.md` and `README.md` and the code I changed (section 0) before designing, and nothing the code depends on (ids, classes, endpoints, payloads) broke.
- [ ] More than one HTML file means Jinja2 template inheritance: one `base.html`, pages only fill blocks, repeated pieces are includes or macros, shared values come from a context processor.
- [ ] Colours come from the section 4 tokens (no stray hex values or hard-coded accent rgba), also when Bootstrap/Tailwind is used.
- [ ] Inter loaded (with preconnect); monospace only for codes and code blocks.
- [ ] One icon family; every referenced icon exists; icon-only buttons have `aria-label`.
- [ ] **Every screen has its own URL; filters, tabs, search and pagination are in the query string; links are real `<a href>`; refresh and back/forward work** (unless an SPA was explicitly requested).
- [ ] Looks right at 320, 375x812, 740x360, 740x290, 768x1024, 1280x800, 1440x900; no horizontal scroll; safe areas respected.
- [ ] Always-on pages: no overlap on short landscape screens; page can scroll a little so the address bar can hide.
- [ ] Focus rings visible, reduced motion handled, contrast checked (also for user-picked colours).
- [ ] No `alert()`/`confirm()`; toasts and the confirm dialog are used; user strings escaped.
- [ ] Changed static files renamed or versioned; `?v=` present; uploaded before the deploy.
- [ ] CSP nonce on inline scripts; no inline handlers; libraries pinned (SRI where possible).
- [ ] Copy is plain and accurate; no invented numbers, names or features.
- [ ] Console has no errors; checked in a real browser, not only by reading code.

## 18. Anti-patterns

- Restyling or restructuring a project without first reading its `AGENTS.md`, `README.md`, routes, APIs and the UI code that will change (section 0).
- Using React (or a React framework) when it was not requested.
- Copy-pasting the `<head>`, nav or footer into several HTML files instead of using `{% extends %}` / `{% include %}` / macros.
- Putting business logic or database access inside templates.
- Building a single-URL app where tabs, filters and detail views exist only in JavaScript state.
- A second accent colour, a second icon family, or a second UI font in the same site.
- Hard-coding `rgba(52, 211, 153, ...)` / `rgba(99, 102, 241, ...)` in components (breaks themeable colours).
- Letting a library's default light theme leak into a dark page (Bootstrap without `data-bs-theme`, Tailwind default palette).
- `backdrop-filter` on an ancestor of a `position: fixed` element (breaks fixed bottom navs).
- Setting `.hidden` on summary chips directly instead of going through one render function.
- Giving an always-on shell a fixed pixel height, or sizing it exactly to the viewport with no scroll (the address bar can never hide).
- Storing per-device display preferences on the server.
- Editing a deployed static file in place without renaming it or invalidating the CDN.
- Putting user input into `innerHTML`; putting passwords, codes or tokens in URLs; logging passwords, codes or whole user records.
- Copy-pasting from a project's legacy files that are marked "not loaded / reference only".

When you add or change a pattern, update this file in the same commit so it stays the single source of truth.

---

# Appendix A. MST Automations: reference implementations and project-specific facts

Everything below is specific to the MST projects. It is **not** a requirement for other projects. Use it when working on these sites, or to copy working code.

## A.1 Site registry

| Site | URL | Repo / path | Theme family |
|---|---|---|---|
| Landing | https://msttech.in | `CI-CD-template/sites/mstautomation` (served by Caddy from `/srv/mstautomation`) | This design system, marketing variant (4.3) |
| Room dashboard, login, register, admin | https://mstroom.vercel.app | `automation/Room_Automation_SERVERLESS_WEB` | This design system, glass UI (4.1) |
| Scheduler | https://scheduler.msttech.in/scheduler | `automation/Room_Automation_SCHEDULER` | This design system, data UI (4.2) |
| MST Bin (pastebin) | https://mstbin.vercel.app | `D:\0Coding\MST-Bin_pastebin` (github.com/dhimanparas20/MST-Bin_pastebin) | Legacy family, see A.4 |
| MST URL (short links) | https://msturl.vercel.app | repo not found locally | Unknown: inspect the live site and its repo before touching it, then record its tokens here |
| Telegram bot | n/a | `automation/Room_Automation_TELEGRAM_BOT` | No UI |
| Emails | n/a | `Room_Automation_SERVERLESS_WEB/modules/email_content.py` | Section 14 |

Brand name: **MST Automations**. Domain: **msttech.in**. The old `mstservices.me` is retired: never write it. Cross-links that must exist: the landing page links to the dashboard, scheduler, MST Bin and MST URL; the dashboard top bar links to the scheduler. A new MST site gets a row here, a card on the landing page, and the shared brand (logo + "MST Automations"). Use absolute production URLs; open sibling sites in the same tab, external links and "new item" actions with `target="_blank" rel="noopener"`.

## A.2 Where each pattern lives

| Pattern | File |
|---|---|
| Glass tokens, tiles, chips, short-landscape layout, colour picker, clock position | `Room_Automation_SERVERLESS_WEB/public/css/app2.css` |
| Auth/register theme | `.../public/css/auth.css`, `auth-register.css`, `auth-theme.css` |
| Admin | `.../public/css/admin.css`, `templates/admin.html` |
| Standalone pages | `.../templates/_standalone.html`, `admin_login.html`, `confirm_email.html` |
| Icon sprite | `.../templates/_icons.html` |
| Dashboard logic, display settings, theme engine, fullscreen | `.../public/js/dashboard2.js` |
| Settings sheet, colour wheel | `.../public/js/settings2.js` |
| Data UI tokens, light/dark, tables to cards, bottom nav | `Room_Automation_SCHEDULER/static/css/styles.css` |
| Toasts, confirm modal, formatters | `Room_Automation_SCHEDULER/static/js/ui.js` |
| Landing page | `CI-CD-template/sites/mstautomation/` |
| Email templates | `.../modules/email_content.py` |
| Rules and deploy notes per project | each project's `AGENTS.md` and `README.md` |

## A.3 MST-specific implementation facts

- **Templates in these repos:** the dashboard uses `_standalone.html` (base for admin sign-in and the email confirm page) and `_icons.html` includes; `index.html`, `login.html`, `register.html` still repeat their `<head>`. When touching them, extract a `base.html` (section 2.3) instead of adding more copies.
- **Stack in these repos:** Flask + Jinja, vanilla JS (these sites predate the "libraries allowed" rule and need no migration), inline Phosphor sprite on the dashboard, Phosphor web font still loaded by the scheduler (do not copy it; use the sprite when touching it).
- **URL rule status:** the dashboard picks the active device with `?token=` and its settings screen is an overlay on `/`; the scheduler is a tabbed single page. They predate section 3. When changing them, move toward real URLs (`/settings?tab=display`, `?tab=timers`) rather than adding more JS-only state.
- **Display settings keys:** `localStorage["mstUi"]` (options) and `localStorage["mstTheme"]` (derived CSS variables). Defaults in `DEFAULT_UI` in `dashboard2.js`.
- **Static files:** production serves `public/` from S3 + CloudFront (`STATIC_BASE_URL`), not from Vercel. Changed assets get new names (`app2.css`, `dashboard2.js`, `settings2.js`); upload them before deploying; no invalidation needed for new names. CSS/JS links carry `?v={{ static_version }}` (`STATIC_VERSION` env, else `VERCEL_GIT_COMMIT_SHA`, else a hash of templates + css/js).
- **Timezone:** the scheduler runs and displays in Asia/Kolkata (IST) regardless of the browser zone.
- **MQTT dashboard:** Paho JS (self-hosted file), topics `<token>/<pin>` and `<token>/online`; the broker host must be in the CSP `connect-src` (`wss://host:port`).
- **Wall phone:** the owner keeps the dashboard open 24x7 on a wall-mounted phone in landscape (about 740x290 with the address bar, 740x360 without). Always test those two sizes. Tiles switch to a one-row layout at height <= 430px; the page scrolls ~72px so Chrome can hide the address bar; a fullscreen button and an installable manifest exist.
- **Clock position setting:** `data-clock="auto|top|side"` on `#dashboardContainer`.

## A.4 MST Bin (legacy family), real values from `MST-Bin_pastebin/public/css/styles.css`

Read the project's `AGENTS.md` first; it documents the editor, admin and deploy details.

- Tokens: `--bg-base #0a0b0e`, `--accent-950 #12151b`, `--accent-900 #1a1e27`, `--accent-800 #1e3a8a`, `--accent-600 #3b82f6`, `--accent-400 #93c5fd`, `--accent2-600 #2563eb`, `--accent2-400 #60a5fa`, `--accent3-600 #1d4ed8`, `--text-soft #d4d8e0`, `--board-tint rgba(8,10,14,.58)`, `--gutter-tint rgba(16,19,26,.55)`, `--gradient-speed 18s`.
- Bars (navbar, sidebar, footer) share one gradient, `--bar-gradient: linear-gradient(115deg, rgba(15,17,22,.94), rgba(22,26,34,.92) 30%, rgba(30,41,59,.90) 50%, rgba(20,24,32,.92) 70%, rgba(15,17,22,.94))`, shifted slowly (`barGradientShift`), with an animated accent line `linear-gradient(90deg, transparent, #3b82f6, #60a5fa, #1d4ed8, transparent)`.
- Background: neutral black gradient (`160deg, #0a0b0e, #11141a 55%, #0a0b0e`) plus fixed "aurora" glows (blurred radial blobs of rgba(59,130,246,.16) and rgba(96,165,250,.10) drifting with transform-only animations). The code board is translucent over it.
- Typography: **Courier New, monospace** (the code-tool look). Editor = CodeMirror 5 (monokai); viewer = highlight.js 11 (monokai, transparent background over `--board-tint`).
- Stack: Flask + Jinja, Bootstrap 5.3 and Font Awesome 6.5 on the admin pages, Chart.js on the admin dashboard, CDN scripts in templates. Breakpoints 400, 640, 768, 899/900. `prefers-reduced-motion` handled. Admin: dark neutral-black + blue accent, stat cards with gradient icon badges.
- The project README still says "violet"; the CSS and `AGENTS.md` are the truth (blue accent).
- Differences from the default theme: blue (`#3b82f6`) instead of indigo (`#8b8bff`/`#6366f1`), Courier New instead of Inter, Font Awesome and Bootstrap instead of the sprite, aurora instead of wallpaper + scrim. Keep these inside MST Bin until the owner asks for a migration.
- Migration to the default theme (only when asked): swap the tokens for 4.1, set the UI font to Inter (monospace only inside the editor and code blocks), map Bootstrap to the tokens (2.2) or replace it, replace Font Awesome with the Phosphor sprite or keep it consistently, keep CodeMirror/highlight.js with the monokai code theme, then update this appendix.
