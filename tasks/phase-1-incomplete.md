# Phase 1 — Incomplete Tasks

Items from [phase-1-global.md](phase-1-global.md) that are ticked but still depend on something else, and what is needed to finish them.

## Needs pages to be built

- [ ] **1.2 P1** Services dropdown and footer links point to `/services/<slug>/` (12 pages). Until built, `_redirects` sends them to `contact.html`.
- [ ] **1.2 P1** Sectors dropdown points to `/sectors/<slug>/` (6 pages + First Nations & Indigenous Community Security).
- [ ] **1.2 P1** Emergency Response dropdown points to `/emergency-response/<slug>/` (5 pages) and `/emergency-response/`.
- [ ] **1.2 P1** Event Security points to `/event-security/`.
- [ ] **1.4 P1** City chips (footer + homepage coverage) point to `/areas-we-serve/<city>-security-services/` (26 pages).
- [ ] **1.1 P0** "We're hiring" links to `contact.html` until `/careers/` exists. Then change the link in all 6 pages and the footer "Careers" link.
- Once a real page exists at a path, Netlify serves it instead of the redirect. Remove the matching line from `_redirects` when a whole section is built.

## Needs client input

- [ ] **1.4 P0** Privacy Policy, Terms and Accessibility (`privacy.html`, `terms.html`, `accessibility.html`) hold generic placeholder text. Client or their lawyer must review before launch.
- [ ] **1.3 P1** Mobile quote form (Netlify form `quote-short`): after the first deploy, confirm submissions appear in the Netlify dashboard and set the notification email to `admin@mambasecurity.pro`.
- [ ] **1.4 P1** Footer "Review us on Google" links to a Google search. Replace with the real Google reviews URL.
- [ ] **1.4 P1** Footer "Clients & partners" and "Licences & insurance" link to `about.html`. Point them at the right sections or pages.

## To verify

- [ ] Open all 6 pages in a browser at desktop, 768 px and 375 px. Not yet visually checked: dropdowns (3 now), mobile menu, bottom bar, phone icon, hamburger size, WhatsApp float, footer chips.
- [ ] Check the mobile bottom bar does not cover the WhatsApp float, form fields or the footer on real phones (safe-area padding included).
- [ ] Check that Services, Sectors and Emergency dropdowns open one at a time on mobile tap.
- [ ] `about.html` and `contact.html` links to `index.html#sectors`, `#areas`, `#resources` still land on the right sections.
