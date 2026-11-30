# Phase 4 — Contact page `/contact` → move to `/contact-us/`

- [ ] **P1** Move the page to `/contact-us/` (the old site's URL) and 301-redirect `/contact` to it

## 4.1 Content & contact methods

- [ ] **P1** Rewrite the intro to cover BC, not only the Lower Mainland: "Whether you need emergency fire watch, wildfire checkpoint security, event staff or long-term site security anywhere in BC…"
- [ ] **P0** Make the 24/7 phone number large and clickable (`tel:+16723379111`) at the top of the page
- [ ] **P0** Add a WhatsApp button (`https://wa.me/16723379111`). The page has none now
- [ ] **P1** Show the email as a plain `mailto:admin@mambasecurity.pro` link
- [ ] Keep the map and the address (2722 Allwood St, Abbotsford, BC V2T 1X9)
- [ ] **P1** Add hours: "24/7 dispatch"

## 4.2 Contact form

- [ ] **P0** Service dropdown: add "Emergency: need guards today" as the first option, with the red "Call now" box. Use the **same form component as the homepage**
- [ ] **P1** After a submission, redirect to `/thank-you/` and fire a GA4 `contact_submit` event
