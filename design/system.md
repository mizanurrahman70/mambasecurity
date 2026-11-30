# Design System: Mamba Security
_Last checked against code: 2026-11-30_

## Files
- index.html (~1423 lines), about-us/index.html (~1333 lines, served at /about-us/, root-relative paths, no `<base>`). CSS inline in each page's `<style>`, repeated per page. JS inline at the end of `<body>`.

## Fonts
| Role | Family | Weights | Used on |
|---|---|---|---|
| Text / UI / headings | Inter | 400–800 | body, h1–h4, buttons |
| Display labels | Barlow Condensed | 600, 700 | hero h1, monograms, numbers, uppercase group labels |
- Loaded from Google Fonts: `Inter:wght@400;500;600;700;800&family=Barlow+Condensed:wght@600;700`

## Color tokens (`:root`)
| Token | Value | Used for |
|---|---|---|
| --red | #d7141a | the only accent: eyebrows, rules, monogram hover, CTAs |
| --red-dark | #b00f14 | button hover |
| --ink / --ink-2 / --ink-3 | #111214 / #1b1c1f / #26272b | dark sections, headings |
| --text | #2b2d31 | body copy |
| --muted | #6b6e75 | secondary copy |
| --line | #e4e5e8 | borders and rules on light |
| --bg-soft | #f4f4f5 | `.soft` sections, monogram tiles |
- Hard-coded colours outside the tokens: #2a2b30 / #232327 (rules on dark), #c9cbd0 / #a3a6ad / #8d9097 (text on dark), #f5a623 (review stars).

## Spacing & layout
- `.wrap`: max-width 1440px, gutter `clamp(24px,4vw,64px)`
- `.section`: 88px vertical padding (64px at ≤640px)
- Breakpoints: 1024px and 640px (main); 860px for nav; 1200/960/520 in a few places

## Shape & depth
- `--radius: 4px` everywhere (27 uses). 2px on small tags/labels. 14px only on logo and review cards. 50% on avatars.
- Flat surfaces with 1px `--line` borders; 2px `--ink` top rules on lists; a 3px red top bar on dark panels. Shadows only on dropdown and logo/review card hover.

## Typography
- h2: `clamp(28px,3.4vw,40px)` 800, tracking -.02em. h3: 17px 700.
- Section head: `.section-head(.center) > .eyebrow + h2 + .lead`. The eyebrow is red, uppercase, 11px, with a red dash before it (and after it when centered).
- Role labels: 11px 700 uppercase, .12em tracking, red (`.leader-role`).

## Components
- Buttons: `.btn` + `.btn-red` | `.btn-outline` (on dark) | `.btn-dark-outline`
- `.link-arrow`: red text link
- `.leader-mono`: initials tile in Barlow Condensed, `--bg-soft` background, red on hover
- Bordered list rows: `.ab-why-list li`, `.cmd-row`
- Dark panel with red top bar: `.ab-creds`, `.cmd-front`
- Alternating photo/text row: `.zz-row` (+ `.zz-flip`), `.zz-photo` with figcaption, `.zz-values` dl
- Leader avatars: `.leader-mono` with `<img onerror="this.remove()">` over the initials (images/team/*.svg, illustrated placeholders)
- Red text on ink uses #ff5a5f for AA contrast

## Motion
- No scroll-reveal system. Motion comes from hover colour/border changes, logo and review marquees, sector auto-tabs and the hero video. Every motion has a `prefers-reduced-motion` fallback.

## Signature ideas
- Red accent dash before every eyebrow
- Barlow Condensed uppercase for "operational" labels (monograms, numbers, group titles) that read like a security roster
- Dark panels with a 3px red top edge

## Voice
- Direct, plain, operational. "we/you". Specific BC places and real credentials. CTAs: "Request a Quote", "Call 24/7".

## Section map: about-us/index.html
| # | Class / ID | Purpose | Layout | Background |
|---|---|---|---|---|
| 1 | .ab-hero | intro + stats + credentials row | centered over photo, stats strip, ✓ credentials row | dark photo |
| 2 | .ab-story | who we are | photo + text split | white |
| 3 | .ab-why | why Mamba + credentials | sticky head left, list rows right | soft |
| 4 | #how-we-work .ab-zz | coverage, industries, core values | alternating photo + text rows (01–03), captioned photos, red edge mark | dark |
| 5 | #leadership .ab-team | leadership | "command structure": split head + 4 fields, dark front-line panel (2 leaders), 2-group numbered roster | white |
| 6 | #partners .ab-partners | partnerships | unnamed First Nations block (.ab-fn; named cards in `<template id="fn-named">`, flag SHOW_NAMED_NATIONS) + 2 lists | dark |
| 7 | .cta-band | CTA | band | dark |
| 8 | .careers-band | careers CTA → /careers/ | band | soft |

## Redesign later (existing anti-AI patterns)
- index.html stats strip in the hero (rule 12)
- Logo marquee and review marquee on index.html (rule 38); the user asked for both
- Centered section heads on most sections (rule 4)
- FAQ + CTA band at the bottom of index (rule 15)

## Image folders (images/)
One folder per section; a photo used by two sections is copied into both, so each can be swapped for a sharper one on its own. Keep file names the same when replacing.
- Home: hero/, purpose/, services/, sectors/, case-study/, why-mamba/, how-it-works/, resources/, social/, clients/, reviews/
- About: about/ (hero-team, who-we-are, how-we-work-*), team/
- The About page's hero, story, and work photos use higher-resolution local images in `images/about/`, keeping their existing filenames for page-specific crops.
- Contact: contact/
- Shared: brand/ (logo.png, logo-transparent.png)
