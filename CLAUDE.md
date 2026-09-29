# CLAUDE.md — Mikanah Gatherings Website

> This file provides context and instructions for Claude Code working on the mikanah.ca website.

---

## Project Overview

**mikanah.ca** is the public website for Mikanah Gatherings — a CIHR-funded, community-engaged research project run by the Urban Trails Research Program at the University of Manitoba / CHRIM. The project hosts seasonal land-based events for Indigenous communities in Winnipeg, Brandon, and Selkirk, Manitoba.

The site serves two purposes: public event information and research dissemination.

---

## Repository Structure

```
mikanah-site/          ← repo root
  mikanah-site/        ← base directory (Netlify deploys from here)
    index.html         ← Homepage
    events.html        ← 12 annual events with filters
    team.html          ← Research team (4 sections)
    updates.html       ← Blog-style updates and event recaps
    contact.html       ← Contact form
    style.css          ← Shared styles and CSS variables
    images/
      logo.png                  ← Main logo (transparent background)
      logo-grey.png             ← Greyscale logo
      map-bg.jpg                ← Red River Settlement map (hero background)
      metis-sash.jpg            ← Métis sash textile photo (banner)
      brandon-event-1.png       ← Brandon Feb 2026 gathering collage 1
      brandon-event-2.png       ← Brandon Feb 2026 gathering collage 2
      brandon-june-opening.jpg  ← Brandon June 2026 — opening/amphitheatre
      brandon-june-tipi.jpg     ← Brandon June 2026 — tipi teaching
      brandon-june-drum.jpg     ← Brandon June 2026 — drum teaching
      winnipeg-sept-drumcircle-group.png     ← Winnipeg Sept 2026 — group drum circle (has Boldness logo baked into image; carousel uses the blur-backdrop treatment)
      winnipeg-sept-drums-closeup.png        ← Winnipeg Sept 2026 — hand drums close-up (updates.html only, not in carousel)
      winnipeg-sept-circle-wide.png          ← Winnipeg Sept 2026 — wide shot, unused (portrait crop was too tall for the carousel)
      winnipeg-sept-medicinewheel-circle.jpg ← Winnipeg Sept 2026 — cropped from Boldness's 2-photo slide, medicine wheel drum circle
      winnipeg-sept-firepit-circle.jpg       ← Winnipeg Sept 2026 — cropped from Boldness's 2-photo slide, fire pit drum circle
      carousel-winnipeg.jpg     ← UNUSED — old placeholder, not referenced in index.html
      carousel-assiniboine.jpg  ← UNUSED — old placeholder, not referenced in index.html
      carousel-selkirk.jpg      ← UNUSED — old placeholder, not referenced in index.html
```

**IMPORTANT:** Files live at `mikanah-site/mikanah-site/` — the repo has a nested folder. Netlify base directory is set to `mikanah-site`.

---

## Deployment

- **Hosting:** Netlify (auto-deploys on push to `main`)
- **Domain:** mikanah.ca via Namecheap
- **Build step:** None — plain HTML/CSS/JS
- **Repo must stay public** — free Netlify plan only allows one contributor on private repos

To deploy: commit and push to `main`. Netlify deploys automatically within ~10 seconds.

---

## Design System

### CSS Variables (defined in style.css)

```css
--brown-dark:   #3d1f0a   /* Nav, headings, buttons */
--brown-mid:    #5a3a20   /* Body text */
--brown-light:  #c9a882   /* Muted text on dark backgrounds */
--cream:        #f5efe4   /* Page background */
--cream-mid:    #ede4d4   /* Section/card backgrounds */
--gold:         #e8a830   /* Sacred colour — accent, buttons */
--red:          #b83c2a   /* Sacred colour — labels, tags */
--off-white:    #f0e8d8   /* Sacred colour — Winter Solstice */
--near-black:   #1a120a   /* Sacred colour — Fall Equinox, footer */
--border:       #ddd0bb   /* Card borders, dividers */
--text-muted:   #8a6040
--text-body:    #5a3a20
```

### Fonts
- **Headings:** Playfair Display (Google Fonts, serif)
- **Body/UI:** Lato (Google Fonts, sans-serif)

### Four Sacred Seasons — Colour Mapping
| Season | Background | Text |
|--------|-----------|------|
| Winter Solstice | `#f0e8d8` (off-white) | Dark brown |
| Spring Equinox | `#e8a830` (gold) | Dark brown |
| Summer Solstice | `#b83c2a` (red) | Cream |
| Fall Equinox | `#1a120a` (near-black) | Gold |

### Sacred Colour Strip
A 5px strip (white / gold / red / black) sits below every nav bar on every page. **Never remove this** — it is culturally significant.

---

## Writing Guidelines

- **Reading level:** Grade 4–6 for all public-facing content
- **No em dashes (—)** — they read as AI-generated. Use colons or rewrite
- **Cultural teachings:** Use "teachings were shared about..." not "they learned..."
- **Knowledge Keepers:** Do not use "elders" as a general term unless quoting
- **Tone:** Warm, community-centred — not institutional or academic
- **Event recaps:** Use the actual date, not "this past weekend"
- **"Gatherings"** preferred over "events" where possible

---

## Netlify Forms

One form is active — **do not remove the hidden detection div**:

```html
<!-- Required for Netlify form detection -->
<form name="contact" data-netlify="true" hidden>...</form>
```

Submissions email to `jslaght@chrim.ca`. Configured in Netlify dashboard → Forms → Notifications.

(The "Get Notified" event-notify form/modal on events.html was removed Sept 2026 — the site owner didn't want it. Don't re-add it.)

---

## Content Structure

### Homepage (index.html) — Section Order
1. Nav + sacred colour strip
2. Hero — map background (Red River Settlement map), logo, tagline, CTAs
3. Map markers strip — Winnipeg / Brandon / Selkirk (city names only, no subtitle text)
4. Métis sash — real textile photo at 65px height, 0.55 opacity
5. Carousel — 7 slides auto-advancing every 4.5s
6. Mission section — split grid (text left, dark panel with stats right)
7. Four seasons strip
8. About the project
9. CTA band
10. Partners bar (all 7 partners, clickable links)
11. Footer

### Carousel Slides (index.html)
- Slide 1: brandon-event-1.png — Brandon Feb 2026 (collage of ~16 photos; uses the blur-backdrop treatment, not cover-cropped)
- Slide 2: brandon-june-opening.jpg — Brandon June 2026 (with caption)
- Slide 3: brandon-june-tipi.jpg — Brandon June 2026 (with caption)
- Slide 4: brandon-june-drum.jpg — Brandon June 2026 (with caption)
- Slide 5: winnipeg-sept-drumcircle-group.png — Winnipeg Sept 2026 (portrait photo; uses the blur-backdrop treatment)
- Slide 6: winnipeg-sept-medicinewheel-circle.jpg — Winnipeg Sept 2026 (with caption)
- Slide 7: winnipeg-sept-firepit-circle.jpg — Winnipeg Sept 2026 (with caption)

Two carousel image treatments exist in the CSS (see `.carousel-slide-img` vs `.carousel-slide-img-blur` + `.carousel-slide-img-contain`). The blur treatment is for photos where straight `cover` cropping would cut off people's heads (portrait-oriented photos, or the Brandon collage) — it shows the full photo uncropped over a blurred, darkened copy of itself as backdrop. Prefer the plain cover-cropped treatment when a suitable landscape-oriented photo is available; only fall back to blur when it isn't.

### Events (events.html)
Rolling 4-season window (see the `update-events` skill), 2 cities per section — Winnipeg and Brandon. Each with city/season filter tags. No "Get Notified" / email-capture feature — removed Sept 2026, the site owner didn't want it. Don't re-add it.

The info boxes ("Dates to be confirmed" and "Selkirk gatherings coming soon") sit **below** the event grids, not above — moved there Sept 2026.

A confirmed upcoming event's card can get the "coming soon" highlight treatment (`.event-card-soon` + `.tag-soon`, gold outline/badge) and a "View Poster →" link in place of the (now-removed) notify button, if a poster exists. See the Brandon Oct 3, 2026 card for the pattern. Move that city's card to the front of its season section when this applies.

**Selkirk is on hold** (as of Sept 2026) — partnership still being confirmed. Represented as a single "Selkirk gatherings coming soon" info-box instead of per-season event cards, and the Selkirk filter button is removed from the filter bar. When the Selkirk partnership is confirmed, remove that info-box and add Selkirk event cards back into each season section (see git history before Sept 2026 for the card markup pattern).

### Team Page (team.html) — Section Order
1. Principal Investigators (Jon McGavock, Jaimy Fischer)
2. Knowledge Keepers & Cultural Advisors (Helen Settee, Brian Rice)
3. Community Partners — Winnipeg subsection (Diane Roussin, Katherine Rempel, Aidan Roberts, Anders Swanson), Brandon subsection (Dean Hammond, Ingrid Gatin, Devyn McKay)
4. Research Coordinator & Co-Investigators (Jana Apperley, Erin Millions, Mélanie Morris)

### Updates (updates.html)
Blog-style. Most recent post is `class="post-card featured"`. When adding a new post, change the previous featured post to `class="post-card"`. Posts are ordered newest first within `<main>`.

---

## Known Issues — Do Not Attempt to Fix

- **Map graininess:** The hero map (map-bg.jpg) is somewhat soft. This is a source image limitation. Further processing makes it worse. Accept as-is.

---

## Outstanding To-Do

- [ ] Replace remaining placeholder-era gaps with real Selkirk event photos (Winnipeg photos added Sept 2026)
- [x] Add Winnipeg Summer Solstice event recap to updates.html — done (July 6 and Sept 2, 2026 Winnipeg gatherings added)
- [ ] Add team member photos to team.html when available
- [ ] Confirm and update event dates on events.html as they are scheduled
- [ ] Add Selkirk community partner team members when confirmed
- [ ] Add talking circle / findings posts to updates.html as research progresses
- [ ] The Brandon Spring Event post in updates.html has a stray "Featured" tag pill even though its card isn't the featured one — likely leftover from before it was demoted. Cosmetic only.
- [ ] **Time-sensitive:** index.html's CTA band ("Our Next Gathering") currently features the Brandon Oct 3, 2026 poster (images/brandon-oct3-poster.jpg). Remove or swap it for whatever's next once that event has passed. Same for the "Coming Soon" highlight on that event's card in events.html.

---

## Key Contacts

| Role | Name | Contact |
|------|------|---------|
| Research Coordinator / Site Owner | Jana Apperley (Slaght) | jslaght@chrim.ca |
| Project phone | | (204) 789-3591 |
| Website | | mikanah.ca |
| Parent program | Urban Trails Research | urbantrailsresearch.ca |
