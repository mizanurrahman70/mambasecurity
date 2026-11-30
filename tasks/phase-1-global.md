# Phase 1 — Global (every page)

Site: mambasecurity.netlify.app · Owner: @Limon Safayet · Date: Nov 29, 2026
Priority: **P0** = must be done before the client sees the site. P1 = next.

These components appear on every page, so fix each one once.

## 1.1 Top bar

- [x] **P0** Delete the text "Now Under New Ownership & Professional Management | Since 2026". Replace with "Est. 2022 · Licensed, Bonded & Insured"
- [x] **P0** Social icons (Facebook, Instagram, WhatsApp): change from brand colors to grey `#8A8A8A` by default, white `#FFFFFF` on hover. Use monochrome icons, not colored logos
- [x] **P0** Fix social links (currently `#`), open in a new tab:
  - Facebook: `https://www.facebook.com/profile.php?id=61554163899885`
  - Instagram: `https://www.instagram.com/securemamba`
  - WhatsApp: `https://wa.me/16723379111`
- [x] **P0** Link "We're hiring" to `/careers/`. Until that page exists, link to `/contact-us/`

## 1.2 Header

- [x] **P1** Add "Emergency Response ▾" as the **first** menu item, with dropdown:
  - Emergency Response Security
  - Rapid Response & Deployment
  - Wildfire & Evacuation Response
  - Fire Season Readiness
  - Clinton Case Study
- [x] **P1** Final menu order: Emergency Response · Services · Sectors · Event Security · Areas We Serve · About · Resources · Contact
- [ ] **P1** Services dropdown: link every item to its page. Add "First Nations & Indigenous Community Security" to **both** the Services and Sectors dropdowns
- [x] **P0** Red phone button: label "24/7 Emergency" with a phone icon. Link `tel:+16723379111`
- [x] **P0** Replace every `href="#"` in the menu with a real URL, or hide the item until its page is built

## 1.3 Mobile (under 768 px)

- [ ] **P1** Fixed bottom bar on every page with 3 buttons: Call (`tel:+16723379111`) · WhatsApp (`wa.me/16723379111`) · Quote (opens the short quote form)
- [ ] **P1** Red emergency phone icon in the mobile header, next to the hamburger
- [ ] **P1** Hamburger button at least 44 × 44 px

## 1.4 Footer

- [ ] **P1** Add social icons in grey, styled the same as the top bar
- [ ] **P1** Add city chips for all 26 cities, linked to `/areas-we-serve/<city>-security-services/`
- [x] **P0** Fix Privacy Policy, Terms and Accessibility links (they return 404). Build simple text pages

## 1.5 Other

- [ ] **P1** WhatsApp float button on desktop, bottom-right, grey with green on hover
