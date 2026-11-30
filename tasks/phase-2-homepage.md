# Phase 2 — Homepage `/`

Tasks are listed in the order the sections appear on the page.

## 2.1 Hero

- [x] **P1** Replace the static "Welcome to / MAMBA SECURITY" H1 with a rotating headline (4 s each, fade):
  1. 24/7 Emergency & Wildfire Response
  2. Event Security — 150+ Officers on Standby
  3. First Nations Community Security
  4. Fire Watch & Construction Security

  The H1 is the first message; the rest rotate in a `span` with `aria-live="polite"`
- [x] **P1** Move "Mamba Security" to a small eyebrow label above the headline
- [ ] **P1** Replace the Vancouver skyline stock video with a 15 s Mamba clip (truck, checkpoints, events, officers). MP4 + WebM, 1080p, under 3 MB, muted, loop, poster image  
  _Pending: needs the 15 s Mamba clip_
- [x] **P1** Hero buttons: "Request a Quote" → `#quote`; "24/7 Emergency Line" → `tel:+16723379111`. Outline button: white border with 10% white fill so it stays readable over the video
- [x] **P0** Hide the "Scroll" mouse icon under 768 px (it overlaps the buttons)

## 2.2 Stats strip

- [ ] Keep as is. The numbers are correct

## 2.3 3 priority cards (Emergency · First Nations · Events)

- [x] **P0** Link the cards to `/emergency-response/`, `/sectors/first-nations-indigenous-community-security/` and `/event-security/`. Hide the links until the pages exist

## 2.4 Services grid ("Every angle covered")

- [x] **P1** Link each of the 12 cards to `/services/<service>/`. Link "View all services" to `/services/`
- [ ] **P1** Replace stock photos with real Mamba photos  
  _Pending: needs real Mamba photos_

## 2.5 Sectors ("Your industry. Our expertise.")

- [ ] **P1** Replace the stock office-presenter photo and other stock images with real Mamba photos for each sector  
  _Pending: needs real Mamba photos_
- [x] **P1** Change each "Talk to us" link to the sector's page (`/sectors/<sector>/`)

## 2.6 Clinton case study

- [x] **P1** Link "Read the case study" to `/case-studies/village-of-clinton-wildfire-response/`
- [x] **P1** Change this section to a dark background so the brand feel continues down the page

## 2.7 Why Mamba

- [x] **P0** Delete the card "One contact, every trade — …network infrastructure (fiber and cabling)". Replace with "150+ officers on standby — We can staff a small private event or a multi-day festival."
- [x] **P0** Change heading "Why the Lower Mainland trusts Mamba" to "Why BC trusts Mamba" (company works province-wide)
- [x] **P0** Remove "Elite Standard" from the copy

## 2.8 How it works

- [ ] Keep as is

## 2.9 Partners ("Partnerships built on peace of mind")

- [ ] **P1** Make this a logo wall: Alvarez & Marsal, Urban One Builders, Arctic Arrow Powerline Group, Red Valley Enterprises, CJB Restoration. Grey logos, color on hover. Use only logos the client approves. **No First Nations or city logos**  
  _Pending: only CJB logo file exists; other 4 are text placeholders until client supplies approved logos_

## 2.10 Testimonials

- [x] **P0** Remove the protest-related reviews (Rhonda Dueck, Gurvir Johal, Jaspal Sandhu). Keep the 3 neutral ones
- [x] **P0** Fix the slider so it doesn't repeat the same reviews
- [ ] **P1** Replace with B2B quotes showing name, title and **company name** once the client supplies them  
  _Pending: waiting on client quotes_

## 2.11 Quote form ("Your protection starts here")

- [x] **P1** Move this section up, directly after the Clinton case study
- [x] **P0** Add **"Emergency: need guards today"** as the first option in the service dropdown. When selected, show a red box: "Call now for fastest response: 672-337-9111"
- [x] **P1** Add all 12 services to the dropdown (it has 8 now)
- [x] **P1** Send submissions to email and redirect to `/thank-you/`. Fire GA4 `quote_submit` event (`emergency_quote_submit` when the emergency option was picked)

## 2.12 Areas we serve

- [x] **P1** Link each city chip to `/areas-we-serve/<city>-security-services/`. Use the old site's URL slugs exactly

## 2.13 Resources

- [x] **P1** Link the 3 article cards and "All resources" to the real article pages

## 2.14 Instagram

- [x] **P1** Show one row only (4–6 posts). Link each post and the handle to `instagram.com/securemamba`
- [x] **P1** Posts were placeholder captions, so the Instagram section was removed (the footer link stays)  
  _To restore: needs real posts from the client_

## 2.15 FAQ

- [x] **P1** Add FAQPage JSON-LD for the homepage questions

## 2.16 Overall

- [ ] **P1** Shorten the page (it's about 12,600 px now). Remove repeated points and keep 10–11 sections  
  _Pending: CTA band and Instagram removed (14 -> 12 sections); one more cut needs a client decision_
- [x] **P1** Add alt text to every image (44 images have none)
