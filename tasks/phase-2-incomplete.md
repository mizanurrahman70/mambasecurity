# Phase 2 — Incomplete Tasks

Items from [phase-2-homepage.md](phase-2-homepage.md) that are not finished, and what is needed to finish them.

## Fixed in this pass

- [x] **2.14 / 2.16** Removed the Instagram "Latest from Mamba" section. Its captions and dates were placeholders, not real feed posts. The page now has 12 sections (was 13). The footer and header Instagram links stay.
- [x] **Thank-you page** Created `/thank-you/index.html` (same header and footer, `noindex`). The quote form redirects here.

## Cannot fix — needs assets or content from the client

- [ ] **2.1 P1** Hero video: replace the Vancouver stock clip with a 15 s Mamba clip (truck, checkpoints, events, officers). MP4 + WebM, 1080p, under 3 MB, muted, loop, poster image.
  - Needed: the clip (or raw footage) and a poster image.
- [ ] **2.4 P1** Services grid: replace stock photos with real Mamba photos.
  - Needed: 12 photos, same filenames as `images/services/*.jpg`.
- [ ] **2.5 P1** Sectors: replace the stock office-presenter photo and other stock images with real Mamba photos.
  - Needed: 8 photos, same filenames as `images/sectors/*.jpg`.
- [ ] **2.9 P1** Partners logo wall: Alvarez & Marsal, Urban One Builders, Arctic Arrow Powerline Group, Red Valley Enterprises, CJB Restoration. Grey logos, colour on hover.
  - Done: wall layout, grey/hover style. Only CJB has a logo file; the other 4 show names as text.
  - Needed: client-approved logo files for the 4 others. No First Nations or city logos.
- [ ] **2.10 P1** Testimonials: replace with B2B quotes showing name, title and **company name**.
  - Needed: quotes from the client. The 3 neutral reviews stay until then.
- [ ] **2.14 P1** Instagram: the section is removed. To bring it back, the client checks `instagram.com/securemamba` and supplies real post images, captions, dates and post URLs. The old images are still in `images/social/`.

## Cannot fix — needs a decision

- [ ] **2.16 P1** Shorten the page to 10–11 sections.
  - Done: removed the closing CTA band and the Instagram section. The page has 12 sections.
  - Decide whether to cut or merge one more. Candidates: How it works (currently "keep as is"), Resources.
- [ ] **2.2 / 2.8** "Keep as is" items: no work needed. Close them or leave them.

## Cannot fix — needs access, accounts or the live site

- [ ] Confirm the guessed URLs against the real site: `/resources/<article-slug>/` (3 articles), `/resources/`, `/sectors/events-entertainment/`.
- [ ] Confirm the city chip slugs (2.12) match the old site exactly.
- [ ] Activate FormSubmit for `admin@mambasecurity.pro` (the first submission triggers an activation email), or point the form at your own backend.
- [ ] Add the GA4 tag so `quote_submit` and `emergency_quote_submit` are recorded. Needed: the GA4 measurement ID.
- [ ] Turn on the 3 priority card links (2.3) once their pages exist: rename `data-href` to `href` and remove `is-pending`.
- [ ] Check the alt text added to the service and sector images against the real photos (needs the real photos first).
