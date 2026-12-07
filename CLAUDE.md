# CLAUDE.md — Mikanah Gatherings Website

> This file provides context and instructions for Claude Code working on the mikanah.ca website.

---

## Project Overview

**mikanah.ca** is the public website for Mikanah Gatherings — a CIHR-funded, community-engaged research project run by the Urban Trails Research Program at the University of Manitoba / CHRIM. The project hosts seasonal land-based events for Indigenous communities in Winnipeg and Brandon, Manitoba.

**Selkirk was removed from the site entirely in Dec 2026** (the Selkirk partnership didn't go ahead): events, partner pill, map marker (retouched out of map-bg.jpg), stats, copy. Don't re-add it unless the owner says the partnership is back.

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
      winnipeg-sept-drumcircle-group.jpg     ← Winnipeg Sept 2026 — group drum circle (has Boldness logo baked into image; carousel uses the blur-backdrop treatment)
      winnipeg-sept-drums-closeup.jpg        ← Winnipeg Sept 2026 — hand drums close-up (updates.html only, not in carousel)
      winnipeg-sept-medicinewheel-circle.jpg ← Winnipeg Sept 2026 — cropped from Boldness's 2-photo slide, medicine wheel drum circle
      winnipeg-sept-firepit-circle.jpg       ← Winnipeg Sept 2026 — cropped from Boldness's 2-photo slide, fire pit drum circle
      brandon-oct3-poster.jpg   ← Poster for the Oct 3, 2026 Brandon gathering (unused now that the event is over)
      brandon-oct3-canoes.jpg   ← Brandon Oct 3 2026 — voyageur canoes on the river (updates.html recap)
      brandon-oct3-dock.jpg     ← Brandon Oct 3 2026 — boarding a canoe at the dock (updates.html recap)
      carousel-winnipeg.jpg     ← UNUSED — old placeholder, not referenced in index.html
      carousel-assiniboine.jpg  ← UNUSED — old placeholder, not referenced in index.html
```

Images are kept small on purpose (whole images folder ~5MB after a Dec 2026 compression pass; the Winnipeg photos came in as ~3MB PNGs). When adding photos, resize to about 1400px wide max and save as JPEG (quality ~80) before committing. Logo is an 800x1035 PNG with deliberate transparent padding; don't crop it (the hero layout depends on it).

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

(The "Get Notified" event-notify form/modal on events.html was removed Sept 2026, and the non-functional newsletter "Subscribe" box on updates.html was removed Dec 2026. The site owner doesn't want sign-up / subscribe / notify features for now. Don't re-add them, and avoid copy that promises notifications.)

---

## Content Structure

### Homepage (index.html) — Section Order
1. Nav + sacred colour strip
2. Hero — map background (Red River Settlement map), logo, tagline, CTAs
3. Map markers strip — Winnipeg / Brandon (city names only, no subtitle text)
4. Métis sash — real textile photo at 65px height, 0.55 opacity
5. Carousel — 7 slides auto-advancing every 4.5s
6. "Ways In" — 4 action cards (Join a Gathering / Meet the Team / Read Our Updates / Get in Touch), one per main page
7. Mission section — split grid (text left, dark panel with stats right)
8. Four seasons strip
9. About the project
10. CTA band (generic "Join Us at a Gathering" unless an upcoming gathering is confirmed; see the HTML comment there)
11. Partners bar (6 partners, clickable links)
12. Footer

**Nav and footer labels are action-style** on every page: Join a Gathering (events.html), Meet the Team (team.html), Read Our Updates (updates.html), Get in Touch (contact.html). The files/URLs keep their old names.

**Mission stats are hardcoded** (index.html): 5 gatherings held since Feb 2026 (Brandon Feb, Brandon Jun, Winnipeg Jul 6, Winnipeg Sep 2, Brandon Oct 3), 2 cities, "350+ people counted at four of five gatherings" (from the core team's Nov 2026 update deck: 200+ students Feb, 40+ youth and parents June, ~20 Sep, ~100 Oct; the July Winnipeg gathering, 12 to 15 people, wasn't in the count), 6 partners. Update these as gatherings happen.

The core team's deck (`mikanah_2026-update_v3.pptx`, in the project folder) also holds internal dot-polling results and trail intercept survey findings. Those are **not** published on the site: they're preliminary and were shared as a "core team update", so get the team's OK before putting any research findings on the site.

### Carousel Slides (index.html)
- Slide 1: brandon-event-1.png — Brandon Feb 2026 (collage of ~16 photos; uses the blur-backdrop treatment, not cover-cropped)
- Slide 2: brandon-june-opening.jpg — Brandon June 2026 (with caption)
- Slide 3: brandon-june-tipi.jpg — Brandon June 2026 (with caption)
- Slide 4: brandon-june-drum.jpg — Brandon June 2026 (with caption)
- Slide 5: winnipeg-sept-drumcircle-group.jpg — Winnipeg Sept 2026 (portrait photo; uses the blur-backdrop treatment)
- Slide 6: winnipeg-sept-medicinewheel-circle.jpg — Winnipeg Sept 2026 (with caption)
- Slide 7: winnipeg-sept-firepit-circle.jpg — Winnipeg Sept 2026 (with caption)

Two carousel image treatments exist in the CSS (see `.carousel-slide-img` vs `.carousel-slide-img-blur` + `.carousel-slide-img-contain`). The blur treatment is for photos where straight `cover` cropping would cut off people's heads (portrait-oriented photos, or the Brandon collage) — it shows the full photo uncropped over a blurred, darkened copy of itself as backdrop. Prefer the plain cover-cropped treatment when a suitable landscape-oriented photo is available; only fall back to blur when it isn't.

### Events (events.html)
Rolling 4-season window (see the `update-events` skill), 2 cities per section — Winnipeg and Brandon. Each with city/season filter tags. No "Get Notified" / email-capture feature — removed Sept 2026, the site owner didn't want it. Don't re-add it.

The "Dates to be confirmed" info box sits **below** the event grids, not above — moved there Sept 2026. Its copy deliberately doesn't promise notifications.

**Layout (Dec 2026 redesign):** each season is a `.season-block`: a full-width colored banner (`.season-head` + `.head-spring/summer/fall/winter`, the four sacred-season colors, with the glyph and tagline from the homepage seasons strip) followed by a 2-column `.events-grid` (1 column on phones), all inside a centred 1120px `.events-inner`. Inside each card the date is shown right under the tags (CSS `order`), above the title. A card with a confirmed date gets an extra gold "Date confirmed" tag (`.tag-confirmed`) and goes first in its season. The filter buttons also hide a season banner when none of its cards match. When rolling the season window, copy this block structure for the new season.

An older "coming soon" outline treatment (`.event-card-soon`) and a "View Poster" card link were used for the Oct 3, 2026 Brandon card and have been removed from the CSS; see git history (Oct to Nov 2026) if a poster treatment is wanted again.

### Team Page (team.html) — Section Order
1. Principal Investigators (Jon McGavock, Jaimy Fischer)
2. Knowledge Keepers & Cultural Advisors (Helen Settee, Brian Rice)
3. Community Partners — Winnipeg subsection (Diane Roussin, Katherine Rempel, Aidan Roberts, Anders Swanson), Brandon subsection (Dean Hammond, Ingrid Gatin, Devyn McKay)
4. Research Coordinator & Co-Investigators (Jana Apperley, Erin Millions, Mélanie Morris)

**Layout (Dec 2026 redesign, matches the events page):** each section has a full-width colored banner (`.team-head` + `.head-gold/red/black/cream`) and its cards sit in a 2- or 3-column grid (`.team-grid.cols-2` / `.cols-3`; 1 column on phones) with an accent color (`.accent-*`) carried onto the card top border and initials circle. Pick `cols-2` for 2 or 4 people and `cols-3` for 3 so no card is left alone in a row. Content is centred in a 1120px column via the `--gutter` CSS variable.

### Updates (updates.html)
Blog-style. Most recent post is `class="post-card featured"`. When adding a new post, change the previous featured post to `class="post-card"`. Posts are ordered newest first within `<main>`.

---

## Known Issues — Do Not Attempt to Fix

- **Map graininess:** The hero map (map-bg.jpg) is somewhat soft. This is a source image limitation. Further processing makes it worse. Accept as-is. (The team chose this map, so keep it in the hero. The only edit made was blending the Selkirk pin out of the top right, Dec 2026.)

---

## Outstanding To-Do

- [x] Add Winnipeg Summer Solstice event recap to updates.html — done (July 6 and Sept 2, 2026 Winnipeg gatherings added)
- [ ] Add team member photos to team.html when available
- [ ] Confirm and update event dates on events.html as they are scheduled
- [x] Dec 2026: rotated events.html (Fall 2026 removed since both the Sept 2 Winnipeg and Oct 3 Brandon gatherings happened; Fall 2027 added at the bottom), added the Oct 3 Brandon recap to updates.html, and updated the homepage stat to "350+ people counted" from the team's update deck.
- [ ] Not done yet, from the Dec 2026 site review: social-share (Open Graph) tags on every page, a search description on updates.html and contact.html, team member photos, a short "our story / what Mikanah means" (needs the team's own words), and a mobile pass
- [ ] Add talking circle / findings posts to updates.html as research progresses
- [ ] The Brandon Spring Event post in updates.html has a stray "Featured" tag pill even though its card isn't the featured one — likely leftover from before it was demoted. Cosmetic only.
- [x] Removed the Brandon Oct 3, 2026 poster from the homepage CTA band and the "Coming Soon" highlight from its events.html card (Nov 2026). CTA band is back to generic "Join Us at a Gathering" copy until the next gathering is confirmed.

---

## Key Contacts

| Role | Name | Contact |
|------|------|---------|
| Research Coordinator / Site Owner | Jana Apperley (Slaght) | jslaght@chrim.ca |
| Project phone | | (204) 789-3591 |
| Website | | mikanah.ca |
| Parent program | Urban Trails Research | urbantrailsresearch.ca |
