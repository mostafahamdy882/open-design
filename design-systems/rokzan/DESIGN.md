# Rokzan Design System

> Category: Mobility & Transport SaaS
> Egyptian bus booking & live tracking. Deep petrol teal on warm sand, calm utility, Arabic-first RTL.

## 1. Visual Theme & Atmosphere

Rokzan is the quiet counterpoint to the shouting consumer mobility apps around it. Where Careem beams neon mint and Swvl fires signal red, Rokzan reads like a well-run transit control room at 7 a.m.: warm paper-sand surfaces, one deep petrol teal (`#0F766E`) doing all the talking, and a live map that stays legible in direct Cairo sunlight. The brand promise is "الباص هييجي في معاده" — the bus will come on time — and every visual decision serves that single sentence: nothing decorative competes with the ETA.

The system is Arabic-first and RTL-native, tuned for cheap Android screens and weak data. Screens follow a strict one-primary-action rule: a single saturated teal button per screen, everything else neutral. Status information (on time / delayed / cancelled) is never carried by color alone — always color + icon + word — because a transit app's worst accessibility failure is a red/green pair in front of a colorblind commuter.

The atmosphere is calm competence: low-chroma surfaces (per Gorn et al., relaxation lowers perceived wait), generous tap targets, skeleton loaders instead of spinners, and map craft borrowed from the best operators — a custom desaturated basemap with high-halo markers, so the teal route line and live bus disc are the only saturated objects in view.

**Key Characteristics:**
- Deep petrol teal primary — deliberately between trust-blue and safety-green, unclaimed in Egyptian mobility
- Warm sand/stone neutrals, never cold gray; dark mode is teal-tinted near-black, never pure black
- One saturated accent per screen; the primary action is unmistakable
- Map-forward rider home: custom muted basemap, haloed markers, AAA-target ETA pill
- Status colors are semantic-only and tripled (color + icon + label)
- Arabic-first RTL with Egyptian microcopy; tabular numerals for times
- Dignified deep violet feature accent for women-only trips — never pink

## 2. Color Palette & Roles

### Primary — Rokzan Teal
- **Teal 700** (`#0F766E`): light-mode primary — filled CTA buttons, live bus marker, selected states. 5.7:1 on white.
- **Teal 800** (`#115E59`): pressed/hover of primary.
- **Teal 300** (`#5EEAD4`): dark-mode primary (M3 tone-80 pattern) — never use raw `#0F766E` on dark surfaces.
- **Teal 950** (`#042F2E`): text/icon on top of Teal 300 in dark mode.
- Full ramp: 50 `#F0FDFA` · 100 `#CCFBF1` · 200 `#99F6E4` · 300 `#5EEAD4` · 400 `#2DD4BF` · 500 `#14B8A6` · 600 `#0D9488` · 700 `#0F766E` · 800 `#115E59` · 900 `#134E4A` · 950 `#042F2E`.

### Neutrals — warm stone
- Light: background `#FAFAF9`, surface `#FFFFFF`, border `#E7E5E4`, text `#1C1917`, secondary text `#57534E`, muted `#78716C`.
- Dark (teal-tinted, Carbon-style layering — each elevation one step lighter): background `#101615`, surface-1 `#16201E`, surface-2 `#1C2A27`, border `#2E3D39`, text `#E7F0EE` (never pure white), secondary `#9FB3AE`.

### Semantic & trip status (always color + icon + label)
- **status.onTime / success**: `#15803D` on `#F0FDF4` (light), `#4ADE80` (dark) — pure green, pushed away from the teal family.
- **status.delayed / warning**: `#B45309` on `#FFFBEB` (light), `#FBBF24` (dark) — amber is reserved for status, never CTAs.
- **status.cancelled / error**: `#DC2626` on `#FEF2F2` (light), `#F87171` (dark) — red appears only for cancellations/errors (Swvl owns red in this market; never decorative).
- **status.scheduled**: `#78716C` / `#9FB3AE` — gray, per Google Maps transit convention.
- **info**: `#2563EB` / `#93C5FD` — rare, informational only.
- **feature.womenOnly**: `#6D28D9` on `#F5F3FF` (light), `#C4B5FD` (dark) — deep violet with badge icon + label.

### Map overlay tokens (on a custom desaturated basemap, light + dark)
- **map.route**: `#0D9488` with 2dp white casing (light) / `#5EEAD4` with dark casing (dark).
- **map.busLive**: `#0F766E` disc, white glyph, 2dp white halo (light) / `#5EEAD4` disc, `#042F2E` glyph (dark).
- **map.stop**: `#44403C` dot with white halo (light) / `#D6D3D1` with dark halo (dark).
- **map.etaPill**: white surface + `#1C1917` text targeting 7:1 (light) / `#1C2A27` + `#E7F0EE` (dark).

### Gradient System
- Rokzan is **gradient-free** in UI chrome. Flat surfaces, one saturated accent, soft shadows. (The current rokzan.com placeholder gradient is scheduled for removal.)

## 3. Typography Rules

### Font Family
- **Arabic + Latin UI**: `IBM Plex Sans Arabic`, fallbacks: `Roboto, system-ui, sans-serif`. Free (SIL OFL), seven weights, excellent small-size legibility on low-DPI screens.
- **Numerals / ETA**: tabular figures (`font-variant-numeric: tabular-nums`) for times, ETAs, seat counts — the most important glyphs in the product.

### Hierarchy

| Role | Size | Weight | Line Height | Notes |
|------|------|--------|-------------|-------|
| Display (ETA digits) | 40px | 700 | 1.15 | Tabular; AAA contrast target |
| Screen title | 24px | 700 | 1.35 | One per screen |
| Section heading | 18px | 600 | 1.45 | Card titles, list groups |
| Body | 16px | 400 | 1.6 (Arabic) | Never below 14px for Arabic |
| Caption / meta | 13px | 500 | 1.5 | Timestamps, stop names |
| Button label | 16px | 600 | 1.2 | Sentence case; Arabic-first |

### Principles
- Arabic body line-height ≥ 1.6; Arabic-Indic numerals must be legibility-reviewed at small sizes.
- Weight contrast (700 vs 400) builds hierarchy, not color; brand teal is not a text-decoration color.
- Egyptian-dialect microcopy, short verbs on buttons: «احجز», «تتبع الباص», «إلغاء».

## 4. Component Stylings

- **Primary button**: filled Teal 700, white label, 12px radius, 48dp min height, full-width on mobile. Exactly one per screen. Pressed = Teal 800. Dark mode: Teal 300 fill with Teal 950 label.
- **Secondary button**: outlined stone border, teal label; tertiary = text-only teal.
- **Status chips**: tinted background (e.g. `#F0FDF4`), 700-level text, leading icon, 8px radius. Never icon-less.
- **Booking card**: white surface, 16px radius, soft shadow (`rgba(28,25,23,0.08)`), route name + day chips + shift (going/return) + status chip.
- **Day-of-week selector**: 7 toggle chips, selected = Teal 100 fill with Teal 900 text and Teal 200 border.
- **Bottom sheet**: 24px top radius, drag handle, map peeking above; primary action docked at bottom.
- **OTP input**: 4 boxes, 56dp, teal focus ring, tabular digits.
- **QR/boarding code screen**: maximum contrast — white surface, near-black code, brand teal only in the header.
- **Driver-app controls**: 56dp+ tap targets, 18px labels, high-contrast manifest rows with huge check affordances.
- **Women-only trip row**: violet badge (icon + «سيدات فقط») on the trip card; layout identical to standard rows — the feature is marked, not ghettoized.

## 5. Layout Principles

- 4/8px spacing grid; screen gutters 16px; cards spaced 12px.
- Map-forward rider home: map fills the viewport; content lives in a bottom sheet; system bars translucent.
- One primary action per screen, docked thumb-reach bottom; destructive actions require confirmation.
- RTL is the source direction; icons with direction semantics (arrows, chevrons) flip; numbers and QR do not.
- List-first information design: today's trip on top, everything else one scroll away.

## 6. Depth & Elevation

- Light mode: shadows only — `0 1px 3px rgba(28,25,23,0.08)` cards, `0 8px 24px rgba(28,25,23,0.16)` sheets/dialogs.
- Dark mode: elevation = lighter surface steps (`#101615` → `#16201E` → `#1C2A27`), shadows nearly invisible by design.
- Map markers float with halos, not shadows: 2dp contrasting casing around every route line and marker.

## 7. Do's and Don'ts

**Do:**
- Keep one saturated accent (Teal 700 / Teal 300) per screen.
- Triple-encode every trip status: color + icon + word.
- Ship the custom desaturated basemap (light + dark) before any map screen is reviewed.
- Test palettes under deuteranopia/protanopia simulation and on a cheap LCD Android in sunlight.
- Use the violet women-only accent with a badge and label.

**Don't:**
- Don't use red or orange decoratively (Swvl / DiDi territory; red = cancelled only).
- Don't use any green as brand color (Careem/Bolt/inDrive/Halan/NBE own the family) — green is status-only.
- Don't put raw Teal 700 on dark surfaces; dark mode uses Teal 300.
- Don't use pink for women-only features, and don't use yellow+black (Schoolz/school-bus cliché).
- Don't let amber appear on CTAs — it is the delayed-status color.
- Don't use pure white text on pure black backgrounds (halation).

## 8. Responsive Behavior

- Mobile-first (360×640 baseline for budget Androids); driver app tested at 5" 720p.
- Bottom sheets become side panels ≥ 840dp (tablet/HR dashboard embeds).
- Touch targets ≥ 48dp rider, ≥ 56dp driver; text never scales below 13px.
- Performance is a design property: skeletons over spinners, no gradient/blur effects on low-end GPUs, map style capped in layer count.

## 9. Agent Prompt Guide

When generating Rokzan UI, use language like: "calm Egyptian transit app, Arabic-first RTL, deep petrol teal `#0F766E` primary on warm sand `#FAFAF9` surfaces, one filled teal action button, map-forward home with muted basemap and haloed teal bus marker, status chips with icon + Arabic label (green on-time `#15803D`, amber delayed `#B45309`, red cancelled `#DC2626`), IBM Plex Sans Arabic, tabular ETA digits, 12-16px radii, soft stone shadows; dark mode uses teal-tinted near-black `#101615` surfaces with `#5EEAD4` primary."

Avoid: neon greens, signal red as brand, school-bus yellow, pink gender-marking, gradients, pure black, more than one saturated accent per screen.
