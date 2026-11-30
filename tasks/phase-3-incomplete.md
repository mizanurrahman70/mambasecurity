# Phase 3 — Incomplete Tasks

Items from [phase-3-about.md](phase-3-about.md) that are not finished, and what is needed to finish them.

## Fixed in this pass

- [x] **P1** Moved to `/about-us/index.html`. `/about`, `/about/` and `/about.html` 301 to `/about-us/` (`_redirects`). All 6 other pages now link to `/about-us/`. Paths in the page are root-relative (no `<base href="/">`, which would break `#leadership` and the SVG icon sprite).
- [x] **3.1** Hero and stats kept. "Meet the team" scrolls to `#leadership` and stops below the sticky header (`scroll-margin-top`).
- [x] **3.2 P0** Card 01 is now "Narvir Gill — Founder & President", first bullet "Founder of Mamba Security Ltd. (est. 2022)."
- [x] **3.2** H. Kaur's title is now "Scheduling & Workforce Coordinator". P. Bariana and B. Sandhu kept. J. Brar and J. Irving were already there.
- [x] **3.3 P0** Named Nations, their quotes, "Semiahmoo Canna Store" and "War Canoe Races" removed from the visible page. Replaced with the single unnamed block.
- [x] **3.3 P1** The 3 named cards are kept in `<template id="fn-named">`. To show them, set `SHOW_NAMED_NATIONS = true` at the bottom of the page. Note: the names are still in the HTML source.
- [x] **3.4 P0** City list removed and replaced with the "Municipal festivals and events" line. Clinton is kept only as the case study, linking to `/emergency-response/clinton-case-study/`.
- [x] **3.6 P1** "See all areas we serve" links to `/areas-we-serve/`.
- [x] **3.7 P1** Credentials row added under the hero stats. Careers band "Join our team" → `/careers/` added before the footer. Person JSON-LD added for Narvir Gill.

## Cannot fix — needs a decision from the client

- [ ] **3.2 P0** K. Gill: keep him on the team? The card is still shown, with a comment marking it. He is not called founder anywhere. If he goes, delete his `<article class="cmd-chief">` (and the front-line panel will have one leader, which needs a layout check).
- [ ] **3.3 P1** Written permission from each Nation before switching `SHOW_NAMED_NATIONS` on.

## Cannot fix — needs assets from the client

- [ ] **3.2 P1** Real headshots. `images/team/*.svg` are CC0 "Notionists" cartoon avatars, not photos. Needed: 7 headshots (square, at least 400 px), named `n-gill`, `k-gill`, `p-bariana`, `b-sandhu`, `h-kaur`, `j-brar`, `j-irving`. Replace the `.svg` src with the new files.
- [ ] **3.5 P1** Partner logos, once approved (same as 2.9).

## Needs the live site or other pages

- [ ] `/areas-we-serve/`, `/careers/` and `/emergency-response/clinton-case-study/` are not built yet and fall back to Contact (302). The links are correct; they work once the pages exist.
- [ ] Add a `<link rel="canonical">` and an Organization `url` in the JSON-LD once the production domain is confirmed.
- [ ] After deploy: check that `/about` returns 301 to `/about-us/`.
