# MST Design System (THEME.md)

Single source of truth for the look, feel and front-end rules of every MST website. Read this fully before building or restyling any page, then copy the tokens and patterns exactly. If this file and a project's CSS ever disagree, fix the project (or update this file in the same commit).

Products this was extracted from (read them for working examples):

| Product | Repo / path | Live | Notes |
|---|---|---|---|
| Web control panel (dashboard, login, register, admin) | `automation/Room_Automation_SERVERLESS_WEB` | https://mstroom.vercel.app | Glass UI over a wallpaper, phone-landscape "kiosk" layout, user-selectable colours |
| Scheduler (schedules + quick timers) | `automation/Room_Automation_SCHEDULER` | https://scheduler.msttech.in/scheduler | Dark and light themes, data tables that turn into cards, bottom nav on phones |
| Landing page | `CI-CD-template/sites/mstautomation` | https://msttech.in | Static site served by Caddy, marketing layout |
| MST Bin (pastebin) | `D:\0Coding\MST-Bin_pastebin` (github.com/dhimanparas20/MST-Bin_pastebin) | https://mstbin.vercel.app | **Legacy theme family** (neutral black + blue, Courier New, aurora, Bootstrap + Font Awesome): see section 19 |
| MST URL (short links) | repo not found locally | https://msturl.vercel.app | Linked from the landing page; theme not inspected: see section 19 |
| Emails | `Room_Automation_SERVERLESS_WEB/modules/email_content.py` | n/a | Table-based dark emails |
| Standalone pages | `Room_Automation_SERVERLESS_WEB/templates/_standalone.html` | admin sign-in, email confirm | Inline CSS only |

Brand name: **MST Automations**. Domain: **msttech.in** (the old `mstservices.me` is retired: never write it). Tone of voice: short, plain, helpful. No hype, no emojis in UI text, no invented numbers or features.

---

## 1. Design principles

1. **Dark first.** Deep blue-black backgrounds, translucent "glass" surfaces, one indigo accent. A light theme exists for data-heavy tools (scheduler). Wall displays and phones are the main devices.
2. **One accent colour.** Indigo (`#8b8bff` / `#6366f1`). Everything interactive that is not a status uses it. Status colours (green, red, amber, sky) only mean status.
3. **Calm, not busy.** Few borders, soft shadows, generous radius, small motion (120 to 400 ms, ease-out).
4. **Works on every screen.** Phone portrait, phone landscape (including a wall-mounted one running 24x7), tablet, desktop, 4K. Test all of them.
5. **Fast and cheap on battery and data.** Vanilla JS, no framework, no build step, inline SVG icons, system-first loading, pause work when hidden.
6. **Never trust the browser cache.** Changed static files get new names or a `?v=` hash.
7. **Accessible by default.** Visible focus rings, labels, `aria-*` on custom controls, reduced-motion support, 44px touch targets, contrast on every colour a user can pick.

---

## 2. Tech stack rules (front end)

- Plain HTML + CSS + JavaScript. **No** React, jQuery, Bootstrap, Tailwind, Font Awesome, AOS or icon fonts on new work (the older scheduler still loads the Phosphor webfont; do not copy that, use the inline sprite).
- Server-rendered with Jinja2 (Flask) or static HTML. Hand-written CSS with custom properties. No CSS preprocessor, no bundler.
- Classic `<script>` tags in a fixed order, one IIFE per file, cross-file sharing through `window.*`. Never declare the same top-level `const`/`let` name in two files (they share one global scope and the second throws).
- Fonts: **Inter** (400, 500, 600, 700) from Google Fonts with `preconnect`; **JetBrains Mono** for codes and tokens (fallback to system mono).
- Icons: **Phosphor Icons 2.1.x (MIT)**, see section 6.
- Wallpaper and logo are local image files; user-supplied wallpaper URLs must be `http(s)`.

---

## 3. Design tokens

Every project defines these on `:root`. Names are fixed so components can be copied between projects.

### 3.1 Glass UI (web panel, login, register, standalone pages): the default for new sites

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
  --on: #34d399;                         /* "switch is ON" colour (user can change) */
  --on-2: #22d3ee;                       /* gradient end for ON */
  --on-soft: rgba(52, 211, 153, 0.16);
  --danger: #f87171;  --danger-strong: #ef4444;  --danger-soft: rgba(248, 113, 113, 0.15);
  --warning: #fbbf24; --warning-soft: rgba(251, 191, 36, 0.15);
  /* channel triplets so glows can be translucent AND themeable */
  --accent-rgb: 139, 139, 255;  --accent-strong-rgb: 99, 102, 241;
  --on-rgb: 52, 211, 153;       --on2-rgb: 34, 211, 238;
  --on-accent: #ffffff;                  /* text on an accent button (dark text if the accent is light) */
  --radius: 18px;  --radius-sm: 12px;
  --font: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
  --shadow: 0 10px 34px rgba(0, 0, 0, 0.35);
  color-scheme: dark;
}
```

Wallpaper: a fixed full-screen `.bg` div (`background-size: cover; position: center`), then a `.scrim` over it:

```css
.scrim { background:
  radial-gradient(1000px 600px at 15% -10%, rgba(99, 102, 241, 0.20), transparent 60%),
  linear-gradient(180deg, rgba(5, 7, 11, calc(var(--scrim-a, .66) - .0)), rgba(5, 7, 11, calc(var(--scrim-a, .66) + .18))); }
```

`--scrim-a` (0.30 to 0.95) is the user's "wallpaper darkness". Auth/standalone pages use the same two-layer scrim: `radial-gradient(1000px 600px at 15% -10%, rgba(99,102,241,.2), transparent 60%)` over `linear-gradient(180deg, rgba(5,7,11,.66), rgba(5,7,11,.84))`.

### 3.2 Data UI (scheduler): dark and light

Theme switch = `data-theme="dark|light"` on `<html>`; tokens are redefined per theme. Dark is the default.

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

Shared: `--radius-sm: 8px; --radius: 12px; --radius-lg: 16px; --mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; --appbar-h: 64px (58px on phones); --bottomnav-h: 0px (64px + safe area on phones)`.

Body background for data UI: `background-color: var(--bg)` plus two fixed radial glows: `radial-gradient(900px 500px at 10% -10%, var(--bg-glow-1), transparent 60%), radial-gradient(800px 500px at 100% 0%, var(--bg-glow-2), transparent 60%)`.

Light-mode rule: status text colours get darker (`#059669`, `#dc2626`, `#b45309`) so they pass contrast on white. Never reuse the dark-mode pastel values on light backgrounds.

### 3.3 Landing / marketing page

`--bg #0b0d17`, `--bg-2 #0f1221`, `--surface rgba(255,255,255,.04)`, `--surface-2 .07`, `--border rgba(255,255,255,.09)`, `--text #eceefb`, `--muted #9aa0bd`, `--accent #6366f1`, `--accent-2 #8b8bff`, `--green #34d399`, `--red #f87171`, `--radius 18px`, `--shadow 0 20px 60px rgba(0,0,0,.45)`. Gradient text: `linear-gradient(120deg, #8b8bff, #c4b5fd 60%, #6366f1)` clipped to text. Same family as the glass UI; keep the accent pair identical.

### 3.4 Colour roles (what each colour means)

| Colour | Use | Never use for |
|---|---|---|
| Indigo `#8b8bff` / `#6366f1` | Primary buttons, focus ring, selected tab/chip, links, progress, icon tint in chips and card titles | Success/error meaning |
| Emerald `#34d399` (+ cyan `#22d3ee` gradient end) | "On", online, success, saved, match | Decoration |
| Red `#f87171` / `#ef4444` | Off/failed/destructive, offline, danger zone | Primary actions |
| Amber `#fbbf24` | Warning, stale, "check this" | Success |
| Sky `#38bdf8` | Info and numeric "value" badges | Primary actions |
| Greys (`--text-2`, `--muted`) | Secondary text, idle icons | Anything that must be read quickly |

Gradients: primary button `linear-gradient(180deg, var(--accent), var(--accent-strong))` (landing: 135deg); ON toggle `linear-gradient(90deg, var(--on), var(--on-2))`; ON tile `linear-gradient(150deg, rgba(var(--on-rgb), .26), rgba(var(--on2-rgb), .10) 70%), var(--surface)`. Gradient end colours are derived, never hand-picked, when the user can change the base colour (section 9).

### 3.5 Runtime-themeable colours (user colour settings)

The web panel lets a user pick the accent and the ON colour per device. Rules for any site that does the same:

- Only CSS variables carry colour. Components use `var(--accent)` and `rgba(var(--accent-rgb), .3)`; **never** hard-code `rgba(99,102,241,...)` or `rgba(52,211,153,...)` in components.
- A JS function derives all variables from two hex values (`accent`, `on`) and a `gradient` flag:
  - `--accent` = picked colour; `--accent-strong` = same hue, lightness minus 0.17 (min 0.28), or the same colour if gradient is off.
  - `--on` = picked colour; `--on-2` = hue plus 28 degrees, same saturation and lightness, or the same colour if gradient is off.
  - `--accent-soft`, `--on-soft` = the colour at 0.16 alpha; `--*-rgb` = comma-separated channels.
  - `--on-accent` = `#0b0d17`-style dark text when luminance (0.2126 R + 0.7152 G + 0.0722 B, 0..1) is above 0.62, otherwise `#fff`.
- Persist the picked values in `localStorage["mstUi"]` and the **derived variables** in `localStorage["mstTheme"]`; an inline `<script>` in `<head>` replays `mstTheme` onto `document.documentElement.style` before first paint (no flash of the default theme).
- Presets (10 each): accent = Indigo `#8b8bff`, Blue `#60a5fa`, Sky `#38bdf8`, Teal `#2dd4bf`, Green `#4ade80`, Lime `#a3e635`, Amber `#fbbf24`, Orange `#fb923c`, Rose `#fb7185`, Violet `#c084fc`. ON colour = Emerald `#34d399`, Cyan `#22d3ee`, Blue `#60a5fa`, Indigo `#818cf8`, Violet `#c084fc`, Pink `#f472b6`, Red `#f87171`, Orange `#fb923c`, Amber `#fbbf24`, Lime `#a3e635`. Plus a circular HSV wheel (hue = angle, saturation = radius, brightness slider 45% to 100%) and a hex field for keyboard users.

---

## 4. Typography

- Family: Inter everywhere; JetBrains Mono for tokens, OTP codes, ids, hex values.
- Base: 14px (data UI) or 16px (marketing), line-height 1.5 to 1.65, `-webkit-font-smoothing: antialiased`, `-webkit-text-size-adjust: 100%`.
- Weights: 400 body, 500 labels and muted text, 600 buttons and names, 700 headings and big numbers.
- Headings use negative tracking: `letter-spacing: -0.01em` (small) to `-0.03em` (clock/hero). Uppercase micro-labels: 11 to 12px, weight 600, `letter-spacing: .06em` to `.14em`, colour `--muted`.
- Numbers that change (clock, countdowns, counts) use `font-variant-numeric: tabular-nums`.
- Scale (px): 11 micro, 12 to 12.5 hint/label, 13 to 14 body, 15 buttons, 16 to 17 names, 20 to 24 section titles, clock `clamp(3rem, 15vw, 5.2rem)` mobile and `clamp(3.6rem, 6vw, 5.6rem)` desktop, landing hero `clamp(2.2rem, 6vw, 4rem)`.
- Use `clamp()` for fluid sizes; no fixed pixel heroes.

## 5. Shape, spacing, depth, motion

- Radius: cards 16 to 20px, tiles 18px, inputs and buttons 12px, chips and pills 999px, icon buttons 10 to 12px, icon tiles 12 to 14px, avatars/logo 18px.
- Spacing scale: 4, 6, 8, 10, 12, 14, 16, 18, 24, 32. Page padding 16px (10px in kiosk, 28px on big desktop). Card padding 18px (12px in kiosk). Grid gaps 8 to 16px.
- Borders: 1px `var(--border)`; hover `var(--border-strong)`; selected `var(--accent)` plus `0 0 0 3px var(--accent-soft)`.
- Glass: `background: var(--surface); backdrop-filter: blur(12px to 14px) saturate(1.2)` (always add the `-webkit-` prefix). Remove blur when the screen is dimmed or on very low-power paths.
- Shadows: soft and large (`--shadow`); coloured glow only for "on" and primary buttons: `0 8px 22px rgba(var(--accent-strong-rgb), .3)`.
- Motion: `--ease: cubic-bezier(0.2, 0.8, 0.2, 1)`. Press = `transform: scale(.975 to .98)` 120 ms. Dialogs and cards pop in: `from { opacity:0; transform: translateY(14px) scale(.96) }` 350 ms. Rows rise in staggered: `translateY(8px)` 400 ms, +40 ms per item. Toggle thumb 250 ms. Always add:
  ```css
  @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } }
  ```

---

## 6. Icons

**Library: Phosphor Icons 2.1.x (MIT), regular weight for idle, fill weight for active/on states.** One icon family only. Icons inherit colour (`currentColor`) and are sized in `em`.

### 6.1 Delivery (new work: inline SVG sprite)

- One file `templates/_icons.html` (or a hidden `<svg>` at the top of the page) containing `<symbol id="i-NAME" viewBox="0 0 256 256" fill="currentColor">...</symbol>` per icon; filled variants end in `-f` (`i-power-f`). No CDN, no icon font, works offline and on a flaky network.
- Use: `<svg class="ic"><use href="#i-gear-six"/></svg>`. CSS: `.ic { width: 1em; height: 1em; fill: currentColor; flex: none; }` and set `font-size` on the parent (15px in chips, 17 to 21px in buttons, 24px in tiles).
- Build the sprite by downloading `https://cdn.jsdelivr.net/npm/@phosphor-icons/core@2.1.1/assets/regular/NAME.svg` (and `fill/NAME-fill.svg`), stripping the outer `<svg>` and wrapping the inner paths in a `<symbol>` (a ten-line script: fetch each file, `re.search(r"<svg[^>]*>(.*)</svg>", svg, re.S).group(1)`, emit `<symbol id="i-NAME" viewBox="0 0 256 256" fill="currentColor">inner</symbol>`, join, wrap in the hidden `<svg>`). Keep the sprite hidden: `style="position:absolute" width="0" height="0" aria-hidden="true"`.
- In JS build icons the same way (`'<svg class="ic"><use href="#i-' + name + '"/></svg>'`). Never reference an icon id that is not in the sprite (test this).
- Icon-only buttons need `aria-label` and `title`.
- The older scheduler uses the Phosphor web font (`<i class="ph ph-calendar-dots">`, `ph-fill` for filled). Keep it there until migrated; do not use it in new sites.

### 6.2 Icons already in the sprite (web panel)

gear-six, calendar-dots, sign-out, lightbulb(+f), fan(+f), cpu(+f), plug(+f), power(+f), thermometer, drop, map-pin, map-pin-area, clock-countdown, clock, arrows-clockwise, warning(+f), arrow-left, user, users, phone, lock-simple, eye, eye-slash, tag, trash, television(+f), snowflake(+f), speaker-high(+f), info, check, check-circle-f, x-circle-f, envelope-simple, key, paper-plane-tilt, user-plus, sign-in, copy, shield-check, pencil-simple, magnifying-glass, plus, image, chart-bar, calendar-check, google-logo, cloud-sun, caret-left, caret-right, telegram-logo, clipboard-text, monitor, battery-charging, palette, arrow-counter-clockwise, device-mobile-speaker, arrows-out-simple, arrows-in-simple, eyedropper, sparkle, corners-out.

### 6.3 Concept to icon map (reuse these meanings)

Settings `gear-six` - Scheduler `calendar-dots` - Timer `timer` - Logout `sign-out` - Login `sign-in` - Device/board `cpu` - Light `lightbulb` - Fan `fan` - TV `television` - AC `snowflake` - Speaker `speaker-high` - Charger/socket `plug` - Generic switch `power` - Temperature `thermometer` - Humidity `drop` - Weather `cloud-sun` - Location `map-pin` - Uptime `clock-countdown` - Refresh/updated `arrows-clockwise` - Security `shield-check` - Success `check-circle-f` - Error `x-circle-f` - Warning `warning-f` - Info `info` - Wallpaper `image` - Fullscreen `arrows-out-simple` / `arrows-in-simple` - Colours `sparkle` / `palette` - Show/hide password `eye` / `eye-slash` - Search `magnifying-glass`.

Switch icon is chosen from the switch name by regex (`fan|cooler|exhaust|blower` fan; `light|lamp|bulb|led|tube|strip|chandelier` lightbulb; `mcu|board|esp|cpu|node|controller` cpu; `tv|television|monitor|screen|display` television; `ac|air con|cool|freez|fridge` snowflake; `speaker|music|audio|sound|stereo` speaker-high; `charger|plug|socket|extension|outlet|s\d|switch` plug; default power).

Status colours on icons: on/online `--on`, off `--muted`, danger `--danger`. Icon tint inside chips, card titles and tabs: `--accent`.

---

## 7. Components (copy these specs)

### 7.1 App bar / top bar
- Data UI: sticky `.appbar` height 64px (58 on phones), `background: var(--appbar-bg); backdrop-filter: saturate(160%) blur(14px)`, bottom border. Brand (logo 38px rounded 10 to 12px + title 16px/700 + subtitle 12px muted), then spacer, then actions.
- Glass UI: transparent top bar: brand left, status pill, icon buttons right.
- **Phones (<= 760px) in data UI: remove `backdrop-filter` from the app bar** (an ancestor with a filter becomes the containing block for `position: fixed` children and pins the bottom nav inside the header).

### 7.2 Status pill
`height 32 to 36px`, pill radius, 1px border, glass background, 8px dot + text. States via `data-state`: `connecting`/`checking` (accent dot, pulse 1.2s), `online` (`--on` text, border `rgba(var(--on-rgb), .35)`, dot glow), `board-off` (amber), `down` (red). A lost connection marks tiles "stale" on purpose.

### 7.3 Buttons
- Primary: gradient accent, `--on-accent` text, 600 weight, min-height 46 to 48px, radius 12, shadow glow; hover `filter: brightness(1.08)`; active `scale(.98)`.
- Secondary/ghost: `--surface-2` background, 1px `--border`, hover `--surface-3` and `--border-strong`.
- Danger-ghost: red text on `--danger-soft`; destructive confirm uses solid `--danger-strong`.
- Icon button: 34 to 40px square, radius 10 to 12, glass/`--surface-2`; `danger` variant tints red on hover.
- Busy state: disable, show a 16px spinner, restore text afterwards (`setButtonBusy`).
- Focus: `outline: 2px solid var(--accent); outline-offset: 2px` on `:focus-visible` for everything.

### 7.4 Switch tile (device control)
Structure (a `<button role="switch" aria-checked>`): `.tile-top` (icon box + toggle), `.tile-name`, `.tile-state` (dot + "On/Off/-"). Sizes: min row 120 to 176px (160 to 200px desktop), padding 16px (20 desktop), icon 44px/24px glyph, toggle 44x26 with 20px thumb. ON: green gradient background and border, icon box `--on-soft` with glow, toggle gradient, state text `--on`, filled icon variant shown. Attributes: `data-known` (false = unknown, opacity .8) and `data-fresh="false"` (hollow dot = last known, not confirmed live). Haptic `navigator.vibrate(12)` on tap if enabled.

### 7.5 Chips, badges
- Info chip: 30px high pill, `--surface-2` background, accent icon 15px, bold value. Visibility is decided in one function (`renderChips()`), never by toggling `.hidden` ad hoc.
- Badge (data UI): small pill, soft background + same-hue text: on (`--success`), off (`--danger`), value (`--info`), warn (`--warning`), accent, muted; optional 6px dot.
- Device chips: radio group of pills; selected = `--accent-soft` background, accent border and 3px ring.

### 7.6 Cards, stats
- Card: `--surface-solid` (glass UI) or `--surface` (data UI), 1px border, radius 16 to 18, padding 18, grid gap 14; `.card-title` 14px/700 with an accent 18px icon.
- Stat card: icon box + big value (22px/700) + label (12px muted); "next run" style cards allow wrapping text and `min-width: 0`.

### 7.7 Forms
- Label 12.5px/600 `--text-2` above the control; hint 12px `--muted` below.
- Input: `--surface-2` background, 1px `--border`, radius 12, padding 14px 16px (font 15 to 16px so iOS does not zoom); focus `border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft)`.
- Control with leading icon: wrapper `position:relative`, icon at `left: 13px`, input `padding-left: 42px`; trailing action (show password) 36px button at `right: 5px`.
- Switch-row: label + sub-text left, native `<input type=checkbox class="toggle">` right (44x26 pill, ON = accent/on gradient). Used for every boolean setting.
- Range: 6px track `--surface-3`, 22px white thumb with 3px accent border.
- Password strength meter: 4 segments (weak red, fair amber, good `#38bdf8`, strong `#34d399`) plus text; confirm field shows match/mismatch icon and message.
- OTP: six boxes, 1.5px border, radius 12, auto-advance, backspace goes back, paste splits digits.
- Select: native `<select class="input">`; never custom dropdown libraries.

### 7.8 Tabs and navigation
- Desktop tabs: pill group; active = `--accent-soft` + inset 1px `rgba(var(--accent-rgb), .4)`, accent icon.
- Phones (<= 760px) data UI: tabs become a **fixed bottom nav** (`--bottomnav-h: calc(64px + env(safe-area-inset-bottom))`, 2 to 4 equal columns, icon 22px over 11.5px label, active = accent text without background). Settings sheet tabs hide their labels at <= 520px (icons only).
- Links to sibling products (Scheduler, Dashboard) are icon buttons in the app bar.

### 7.9 Modals, sheets, toasts, loading
- Confirm dialog: `showConfirm(title, message, confirmText, confirmClass)` returns a Promise<boolean>; Escape and overlay click cancel; focus is trapped; destructive dialogs focus Cancel first. **Never use `alert()`, `confirm()` or `prompt()`.**
- Settings sheet: full-screen `position: fixed; inset: 0; overflow-y: auto; overscroll-behavior: contain`, sticky header (Back, title, Save) and sticky tabs; two columns from 640 to 760px up.
- Toast: `showToast(message, type, duration)`; types success/error/warning/info with icon and progress bar; message set with `textContent`; at most 3 to 4 on screen. Glass UI: top-centre (`left: 50%`, width `min(420px, 100vw - gutter)`, below the safe-area top). Data UI: top-right on desktop, full-width above the bottom nav on phones (`bottom: calc(var(--bottomnav-h) + 12px)`).
- Loading: skeleton rows on first load (never a blank table), button spinners for actions, a full-page overlay only for long jobs (import).

### 7.10 Tables that become cards (data UI)
`.list-card` is a CSS **container** (`container-type: inline-size; container-name: schedlist`). When the card (not the viewport) is narrower than 980px, rows become a grid of cards (`@container schedlist (max-width: 980px)`); the log table does the same at 620px. Each `<td>` has a `cell-*` class and a `data-label` shown in card mode. Sorting moves to the filter panel in card mode. Bulk actions: header checkbox with indeterminate state, selection bar, "select all".

### 7.11 Colour picker (settings)
Row of 34px round swatches (10 presets + a conic-gradient "custom" swatch); selected = white 2px ring + accent halo + centre dot. Custom opens a panel with a 156px (128px in kiosk) conic/radial wheel (`conic-gradient(from 90deg, #f00, #ff0, #0f0, #0ff, #00f, #f0f, #f00)` under a white radial gradient, black overlay = 1 - brightness), a brightness range, a hex input (monospace, uppercase) and a live gradient preview bar. Pointer events with `setPointerCapture`, `touch-action: none`.

### 7.12 Standalone / auth card
Centered glass card (max-width 420px, padding 36x32, radius 20, `backdrop-filter: blur(14px) saturate(1.2)`), 64px gradient logo square (radius 18, 1px white border, glow `0 8px 28px rgba(99,102,241,.25)`), title 1.45rem/700, subtitle muted, staggered `rise` animation, primary button full width, footer links divided by a 1px border. Status icon variants: green (success) and red (error) gradients. Use `templates/_standalone.html` as the base; all CSS inline so it works before static files are deployed.

---

## 8. Layout and responsive rules

### 8.1 Breakpoints in use
| Context | Rule |
|---|---|
| Desktop glass UI | `(min-width: 900px) and (min-height: 561px)`: 2 columns (hero sticky left 300 to 380px, controls right), page padding 28px |
| Phone landscape "kiosk" | `(orientation: landscape) and (max-height: 560px)`: no scrolling, clock left (36% / min 190px), tiles right, padding 10px |
| Short landscape phone | `(orientation: landscape) and (max-height: 430px)`: tiles become one row (icon, name+state, toggle); `<= 330px` smaller again |
| Small portrait phones | `(max-width: 440px) and (orientation: portrait)` brand text hidden, pill full width; `<= 380px` tighter tiles |
| Data UI | `1180px`, `980px` (single column), `760px` (bottom nav, app bar without blur), `420px` (very small) |
| Settings sheet | 2 columns from `640px` (or landscape >= 560px); tab labels hidden at `<= 520px` |

Always test: 375x812 portrait, 320 wide, 740x360 and 740x290 landscape, 768x1024 tablet, 1280x800, 1440x900 and a large display.

### 8.2 Rules
- Use `100dvh` (with a `100vh` fallback line before it) for full-height shells so mobile browser bars do not clip content. Respect safe areas: `padding: max(var(--pad), env(safe-area-inset-top)) ...`. Set `viewport-fit=cover`.
- `min-width: 0` on every grid/flex child that holds text; truncate with `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`.
- Prefer container queries for components inside variable-width panels; media queries for page layout.
- **Wall-mounted phone (kiosk) rules**: no page scroll in the shell, big tiles, big clock, optional idle dim (`body.dim .shell { filter: brightness(.38) saturate(.8) }`, blur removed, seconds hidden), Wake Lock while in kiosk landscape, MQTT paused after the screen is hidden for N seconds, reconnect with exponential back-off.
- **Let the browser hide its address bar**: Chrome only collapses it if the page can scroll. In kiosk landscape keep `html, body { overflow-y: auto }` and add `body::after { content:""; display:block; height: 72px }`; the shell is `dvh`-sized so it grows into the freed space. Also offer a Fullscreen button (`document.documentElement.requestFullscreen({ navigationUI: 'hide' })`, hidden if unsupported), an optional "fullscreen on first tap" setting (fullscreen needs a user gesture, so listen for `click`), and an installable app (`/manifest.webmanifest` with `display: "standalone"` and `display_override: ["fullscreen","standalone"]`, plus a no-op service worker `/sw.js` served from the root with `Service-Worker-Allowed: /`).
- **Clock position setting** (`data-clock` on the shell: `auto | top | side`): on wide screens `top` = one column, clock and chips centred (`#timeMain` up to 9rem), tiles four in a row; on the kiosk phone `top` = clock row, then four tiles in one row.
- Layout options stored per device: `grid` (2x2) or `row` (4 across from 480px).

---

## 9. Per-device display settings (web panel pattern)

- Stored in `localStorage["mstUi"]` (never sent to the server). Defaults live in one `DEFAULT_UI` object; `mergeUi()` fills missing keys so old saved data never breaks.
- Applied instantly through `window.MstUI.set(path, value)` / `.reset()`; every input is bound with `data-ui="path.to.key"` (checkbox, range with `data-scale`, select with `data-num`).
- Adding an option = add to `DEFAULT_UI`, handle in `applyUi(changedKey)`, add a `data-ui` input in the Display panel.
- Current options: info-bar chips (temp, humidity, weather, city, pincode, uptime, weather updated), 24-hour clock, seconds, date, wallpaper on/off, wallpaper darkness, switch layout, clock position, haptics, colours (accent, ON colour, gradient), idle dim minutes, pause connection seconds, keep screen on, fullscreen on first tap, confirm logout.
- A tiny inline script in `<head>` applies `no-wall`, `--scrim-a` and the saved theme variables before first paint.
- Every `localStorage` access is wrapped in try/catch (private mode, blocked storage) and the page must render correctly without it.

---

## 10. JavaScript conventions

- Vanilla JS, IIFE per file, `'use strict'`, `const`/`let`, arrow functions, no transpiling. Shared state/functions on `window.*`; load order documented in the template.
- Typical file split: `ui.js` (toasts, confirm, loading, theme toggle, escapeHtml, time formatting) then `auth.js`, feature files, then `app.js`/`dashboard.js` that orchestrates.
- Template-injected data (Jinja `tojson`) lives in globals declared in one inline script; **never put user or server strings into `innerHTML`**: use `textContent` or `escapeHtml()`.
- Look elements up by id; do not rename ids in templates without updating JS.
- Polling: data tabs refresh every 5 to 30 s only while the tab is active **and** `document.visibilityState === 'visible'`; stop timers on `visibilitychange`.
- Network: de-duplicate concurrent refreshes, show "Network error" toasts, never leave a button stuck in busy state.
- Time: display everything in the product timezone (scheduler: Asia/Kolkata) with `Intl.DateTimeFormat(..., { timeZone })`, not the browser zone.
- MQTT (Paho, self-hosted file): callbacks must be functions (assigning `null` throws, use a `noop`); QoS and retained flags come from config; topics `<token>/<pin>` and `<token>/online`.
- Fetch: send JSON with `Content-Type: application/json`; the server rejects cross-site posts, so always call same-origin URLs.
- Service worker only for installability (no caching, empty fetch handler).

---

## 11. Performance, battery, accessibility rules

- No render-blocking third-party CDNs except the Google Fonts stylesheet (with `preconnect`). Icons are inline. Paho is self-hosted.
- Wallpaper can be turned off (saves data and OLED battery); cache geolocation (6 h) and weather (server: 10 min per ~11 km cell).
- Remove `backdrop-filter` when dimmed, on the phone app bar, and anywhere it costs frames.
- Clock ticks once a second only while visible; seconds are hidden while dimmed.
- Pause MQTT after the page is hidden for N seconds; resume instantly on return; exponential reconnect back-off.
- Accessible: `aria-label` on icon buttons, `role="switch"` + `aria-checked` on tiles, `role="radiogroup"` for device chips, `aria-live` for toast container and status pill, `role="dialog" aria-modal` for sheets, focus trapping in dialogs, labels tied to inputs, visible `:focus-visible`, `prefers-reduced-motion`, `color-scheme` meta, touch targets >= 40px (44px for tiles and primary buttons).
- Contrast: body text on glass >= 4.5:1; check every user-selectable accent (dark text on light accents via `--on-accent`).

---

## 12. Static assets and deployment rules

- Production often serves `public/` from **S3 + CloudFront**, not from the app host. So:
  - A **changed asset gets a new filename** (`app.css` became `app2.css`, `dashboard.js` became `dashboard2.js`). Upload the new files first, then deploy the app; old pages keep working during the gap. No CloudFront invalidation is needed for new names.
  - Editing a file in place requires an invalidation of the path.
  - Every CSS/JS link carries `?v={{ static_version }}` (env `STATIC_VERSION`, else the git commit id, else a content hash). Never drop it.
- Templates are bundled with the app, so a deploy that references a new asset before it is uploaded shows an unstyled page: say so in the release note.
- CSP: scripts are `'self'` + the static host + a **per-request nonce**; inline `<script>` tags need `nonce="{{ csp_nonce }}"`; no inline event handlers (`onclick=`) on user pages; styles allow `'unsafe-inline'` + Google Fonts; images `https:` and `data:`; `connect-src` lists the MQTT broker (`wss://host:port`) and any API used by the page.
- Security headers on every page: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: geolocation=(self), camera=(), microphone=()`, HSTS in production, `Cache-Control: no-store` for personal pages.
- Static landing pages (Caddy): serve from a mounted folder, long cache for hashed/versioned files, no inline secrets, all links absolute to `msttech.in` subdomains or the product URLs.

---

## 13. Email theme (table layout, works in Gmail/Outlook/Apple Mail)

- Palette: page `#07090e`, card `#141821` (nested box `#1a1f2b`), border `#262b36`, text `#eef1f7`, muted `#b6bdcd`, dim `#7f879b`, accent `#8b8bff` / `#6366f1`, good `#34d399`, danger `#f87171`.
- Layout: centred 520px column, brand mark (40px gradient square with "M" + "MST Automations"), card with radius 20 and padding 32x28, h1 22px/700, body 15px/1.65, footer 12px dim with the site link (`https://msttech.in/`).
- Components: gradient button (bulletproof `<td bgcolor>` + inline gradient), code box (monospace 38px, letter-spacing .28em, "Valid for N minutes"), token table (index, alias in accent, token in monospace), notice line (muted or red).
- Rules: tables and inline styles only; **every dark surface has a `bgcolor` attribute** so it survives style stripping; `<meta name="color-scheme" content="dark">`; hidden preheader text; plain-text alternative part; no external images required (brand mark is CSS); escape all dynamic values (`html.escape`) and URL-encode query parameters; never put codes in the subject line; link text is a verb ("Verify email", "Go to login").

---

## 14. Page templates (what to build)

1. **Dashboard / control panel**: top bar (brand, status pill, fullscreen, settings, sibling-app link, logout), hero (clock, date, chips), tiles, device chips, wallpaper + scrim.
2. **Settings sheet**: tabs Display (device-local, instant), Devices and Account (server, Save button, only changed fields sent), danger zone last.
3. **Auth pages**: standalone glass card; views for login, recover, reset, register (form, OTP, success with tokens); Google button is a secondary glass button above or below the form with the multicolour G.
4. **Data tool (scheduler)**: app bar, stats strip, form card (sticky left on desktop), list card with filters and bulk bar, bottom nav on phones.
5. **Admin**: sidebar (drawer on phones via `.hamburger` and `.sidebar.active`), stat tiles, search + sort row, table with bulk actions, modal forms. Keep class names used by its inline JS (`.nav-btn`, `.modal.show`, `.alert.show`, `.bulk-actions.show`, `.page-btn`).
6. **Landing page**: sticky nav that gains blur and a border on scroll, hero with gradient headline and two buttons (primary + ghost), feature cards with Phosphor icons, links to the real products only, footer. Responsive down to 320px, no horizontal scroll.
7. **Error / confirm pages**: standalone card with a green or red status icon.

---

## 15. Starter kit for a new site (copy, then extend)

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <meta name="color-scheme" content="dark">
  <meta name="theme-color" content="#07090e">
  <title>Page - MST Automations</title>
  <link rel="icon" href="/img/user.png">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="/css/site.css?v=VERSION">
</head>
<body>
  <!-- inline SVG sprite (_icons.html) goes here -->
  <div class="bg" style="background-image:url('/img/wall.jpg')"></div><div class="scrim"></div>
  <main class="shell"> ... </main>
</body>
</html>
```

```css
/* site.css: minimum base. Paste the section 3.1 tokens above this. */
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

## 16. Checklist before shipping any MST page

- [ ] Uses the section 3 tokens only (no stray hex colours or hard-coded accent rgba).
- [ ] Inter loaded with preconnect; mono only for codes.
- [ ] Icons are the inline Phosphor sprite; every referenced id exists; icon-only buttons have `aria-label`.
- [ ] Looks right at 320, 375x812, 740x360, 740x290, 768x1024, 1280x800, 1440x900; no horizontal scroll; safe areas respected.
- [ ] Kiosk landscape (if it is a control page): no overlap, tiles readable, page can scroll a little so the address bar can hide.
- [ ] Focus rings visible, reduced-motion handled, contrast checked (also for user-picked colours).
- [ ] No `alert()`/`confirm()`; toasts and confirm dialog used; user strings escaped.
- [ ] Changed static files renamed or versioned; `?v=` present; uploaded before deploy.
- [ ] CSP nonce on inline scripts; no inline handlers; no third-party scripts.
- [ ] Copy is plain, accurate, no invented numbers, no old domain (`mstservices.me`).
- [ ] Console has no errors; checked in the real browser, not only by reading code.

## 17. Anti-patterns (do not do these)

- Introducing a second accent colour, a different icon family, or a different font.
- Hard-coding `rgba(52, 211, 153, ...)` / `rgba(99, 102, 241, ...)` in components (breaks user colours).
- `backdrop-filter` on an ancestor of a `position: fixed` element (breaks the bottom nav).
- Setting `.hidden` on info chips directly instead of going through `renderChips()`.
- Giving the kiosk shell a fixed pixel height instead of `100dvh`, or making it exactly viewport-sized with no scroll (the address bar can never hide).
- Storing display preferences on the server (they are per device).
- Editing a deployed static file in place without renaming it or invalidating the CDN.
- Putting user input into `innerHTML`, or logging passwords, codes or whole user documents.
- Copy-pasting from the legacy `script.js` in the scheduler (kept for reference only, not loaded).

## 18. File map (where each pattern lives)

| Pattern | File |
|---|---|
| Glass tokens, tiles, chips, kiosk, colour picker, clock position | `Room_Automation_SERVERLESS_WEB/public/css/app2.css` |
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

## 19. MST site registry and theme families

Every site below belongs to MST. When you are asked to build, restyle or link to "an MST site", this is the list. **New work always follows sections 1 to 18** (the MST Design System). Older sites that differ are listed with their real values so you can match them when making a small fix inside them, or migrate them when asked.

| Site | URL | Repo | Theme family |
|---|---|---|---|
| Landing | https://msttech.in | `CI-CD-template/sites/mstautomation` | MST Design System (marketing variant, 3.3) |
| Room dashboard + admin | https://mstroom.vercel.app | `Room_Automation_SERVERLESS_WEB` | MST Design System (glass UI, 3.1) |
| Scheduler | https://scheduler.msttech.in/scheduler | `Room_Automation_SCHEDULER` | MST Design System (data UI, 3.2) |
| MST Bin (pastebin) | https://mstbin.vercel.app | `MST-Bin_pastebin` | Legacy family, see 19.1 |
| MST URL (short links) | https://msturl.vercel.app | not found locally | Unknown: inspect the live site and its repo before touching it, then add its tokens here |
| Telegram bot | n/a (no UI) | `Room_Automation_TELEGRAM_BOT` | none |

Cross-links that must exist: the landing page links to the dashboard, scheduler, MST Bin and MST URL. The dashboard app bar links to the scheduler. If you add a new MST site, add it to this table, add a card for it on the landing page, and give it the shared MST footer/brand (logo + "MST Automations").

### 19.1 MST Bin (legacy family), real values from `MST-Bin_pastebin/public/css/styles.css`

Read the project's `AGENTS.md` first; it documents the editor, admin and deploy details.

- Tokens: `--bg-base #0a0b0e`, `--accent-950 #12151b`, `--accent-900 #1a1e27`, `--accent-800 #1e3a8a`, `--accent-600 #3b82f6`, `--accent-400 #93c5fd`, `--accent2-600 #2563eb`, `--accent2-400 #60a5fa`, `--accent3-600 #1d4ed8`, `--text-soft #d4d8e0`, `--board-tint rgba(8,10,14,.58)`, `--gutter-tint rgba(16,19,26,.55)`, `--gradient-speed 18s`.
- Bars (navbar, sidebar, footer) share one gradient, `--bar-gradient: linear-gradient(115deg, rgba(15,17,22,.94), rgba(22,26,34,.92) 30%, rgba(30,41,59,.90) 50%, rgba(20,24,32,.92) 70%, rgba(15,17,22,.94))`, shifted slowly (`barGradientShift`), with an animated accent line `linear-gradient(90deg, transparent, #3b82f6, #60a5fa, #1d4ed8, transparent)`.
- Background: neutral black gradient (`160deg, #0a0b0e, #11141a 55%, #0a0b0e`) plus fixed "aurora" glows (three blurred radial blobs of rgba(59,130,246,.16), rgba(96,165,250,.10) that drift with transform-only animations). The code board is translucent over it.
- Typography: **Courier New, monospace** (the code-tool look). Editor = CodeMirror 5 (monokai); viewer = highlight.js 11 (monokai, transparent background over `--board-tint`).
- Stack: Flask + Jinja, Bootstrap 5.3 and Font Awesome 6.5 on the admin pages, Chart.js on the admin dashboard, CDN scripts in templates. Breakpoints 400, 640, 768, 899/900. `prefers-reduced-motion` is handled.
- Admin: dark neutral-black + blue accent; stat cards with gradient icon badges.
- Note: the project README still says "violet"; the CSS and AGENTS.md are the truth (blue accent). The accent is blue, not the indigo of the MST Design System.
- Differences from the MST Design System: blue (`#3b82f6`) instead of indigo (`#8b8bff`/`#6366f1`), Courier New instead of Inter, Font Awesome and Bootstrap instead of the inline Phosphor sprite, aurora background instead of wallpaper + scrim. Keep these inside MST Bin until the owner asks for a migration.
- If asked to migrate MST Bin to the MST Design System: swap the tokens for section 3.1, change the UI font to Inter (keep monospace only inside the editor and code blocks), replace Font Awesome with the Phosphor sprite, replace Bootstrap components with the section 7 components, keep CodeMirror/highlight.js with the monokai code theme, then update this section.

### 19.2 Linking rules between sites
- Use absolute URLs; production domains only (`https://mstroom.vercel.app`, `https://scheduler.msttech.in/scheduler`, `https://mstbin.vercel.app`, `https://msturl.vercel.app`, `https://msttech.in`). Never `mstservices.me`.
- Open sibling MST sites in the same tab from an app bar; use `target="_blank" rel="noopener"` for external links and for "new paste" style actions.

When you add or change a pattern, update this file in the same commit so it stays the single source of truth.
