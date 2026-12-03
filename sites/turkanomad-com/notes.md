# turkanomad.com

## Audit (2026-11-19), ranked by impact

1. **Professionals are hidden.** The live app already has a per-city experts directory
   (`#/sehir/<city>/uzmanlar`, RPC `tn_public_experts`), but it is three taps deep, and the
   "Uzman olarak başvur" sign-up goes to Profil. There is no top-level way to browse by city or field.
2. **Admin is ads-only.** `#/yonetim/reklam` (RPC `tn_ad_admin`) only moderates ads. There is no queue
   for expert applications, members, reports or city status.
3. **Looks templated / AI-made.** The first screen is a uniform grid of 27 identical photo cards with
   no headline saying what the site is. Uppercase eyebrow labels everywhere ("HOLLANDA", "BİRLEŞİK KRALLIK").
   The brand red (#c92132 favicon / #a3151b token) is used almost nowhere and the in-app logo is black.
4. **Feels sluggish.** The whole app scrolls inside a fixed `100dvh` grid with absolutely positioned tabs,
   so the mobile address bar never collapses and momentum scroll feels off. Counts render as "– burada –
   yakında" until Supabase answers, which reads as broken. Pages swap instantly with no state transition,
   and loading shows "Yükleniyor…" text.
5. **Mobile.** The "Şehir seç" + segmented control row takes a quarter of the phone screen before any city shows.

## Changes (2026-11-19): demo `demos/turkanomad-com/index.html`

Request: "looks sluggish and AI-made; add an admin panel and a professionals tab for sign-ups and browsing in each city".
Skills: impeccable (Operate mode, craft floor), taste-skill (copy/hero and anti-generic check), Emil's motion rules, mobile-native.

- **Layout:** a real headline + one-line pitch + 3 stats on Keşfet. The 4 open cities are large photo cards;
  the other 23 are a compact "waiting to open" list. City pages get Rehber / Profesyoneller / Etkinlikler tabs.
- **New Profesyoneller tab** (desktop nav + mobile bottom bar): city select, search, field chips with counts,
  verified badge, contact + website actions, empty state that links to sign-up for that city.
- **Sign-up flow** `#/profesyoneller/kayit`: name, e-mail, field, city, short intro (160 chars), languages,
  website, optional document, consent; inline validation, progress bar, then an "İncelemede" status page.
- **Yönetim panel** `#/yonetim`: overview (pending counts, pros per city, activity log), Başvurular
  (approve / reject with reason), Profesyoneller (verify, hide), Üyeler (block), Raporlar, Reklamlar, Şehirler
  (open/close a city community). Approving an application puts it straight into the city listing.
- **Type/colour:** Montserrat kept; tighter display tracking, tabular numbers, no uppercase eyebrows.
  Brand red now carries the logo mark, active nav, primary actions and the headline accent. Dark mode added.
- **Motion:** 240 ms view fade+rise, 2px card lift and 1.03 photo zoom (hover devices only), button press
  scale, row slide-out on approve; all off under `prefers-reduced-motion`.
- **Speed/feel:** normal document scroll (no fixed-height scroller), sized lazy images, instant local filtering.
- **Mobile:** 5-item bottom bar with safe-area padding, 16px inputs (no zoom), admin tables become cards.

Not done: the live backend. Professionals and admin data in the demo are fictional and kept in the browser.
To ship it, the real app needs a `tn_expert_apply` / `tn_expert_admin` RPC pair and an admin role check
(the existing `tn_ad_admin` gate can be reused).

## Changes (2026-11-21): second round of requests

Request (TR): remove the List view; always show weather and ratings on the city cards; working profile photo
and notifications; make the city's Uzmanlar / Etkinlikler / Rehber sections more visible; put the links inside a
city into clear boxes; show active-user counts next to the dots on the map; new hero text; bring Kulüp back as a waitlist.

- **Keşfet:** only Şehirler (grid) and Harita now. Every card shows weather (°C + icon) and the member rating
  (★ average) at all times, on large cards as chips over the photo and on small cards under the name.
- **Hero text:** "… Türkçe konuşan profesyonellere ulaş. Ücretsiz bir şekilde üye ol!"
- **Map:** zoomed in on Europe; the 4 cities outside it sit at the edge. Each dot has its name and "N aktif" next to it.
  Labels are placed automatically so none overlap (verified: 0 overlapping pairs), with a leader line when a label sits away from its dot.
- **Top bar:** notification bell (unread badge, list, mark one or all as read, click goes to the page) and a profile
  avatar menu (upload a photo, cropped to a 160px square and stored in the browser; remove photo; links to profile, application, Kulüp, admin).
  New notifications are created on application submitted/approved/rejected, rating saved, and joining the Kulüp list.
- **City page:** Rehber / Uzmanlar / Etkinlikler are now three large tiles with an icon and a count; the active one is filled.
  Rehber shows boxes for weather, community, member ratings (4 criteria, with a working 1–5 star "Şehri puanla" form),
  "Bu şehirde" link boxes (experts, events, community, travel plan) and news links in boxes.
- **Kulüp tab (desktop nav + mobile bar):** "Yakında" premium membership page with the live site's planned-perks copy and
  a waitlist form (name, e-mail, city, interest) that shows your place in line and lets you leave. Admin has a new
  "Kulüp listesi" section with interest totals, removal and CSV export.

Demo only: weather, ratings, counts and the waitlist number are sample data. On the live site, weather comes from MET Norway,
ratings from tn_city_ratings (shown only after 3+ votes), and the waitlist needs a new table + RPC.

## Changes (2026-11-21): Seyahatler moved into Profil

- Seyahatler is no longer a tab (removed from the desktop nav and the mobile bottom bar, which is back to 5 items:
  Keşfet, Topluluk, Uzmanlar, Kulüp, Profil).
- It stays as an option: a "Seyahatlerim" box on the Profil page and a "Seyahatlerim" item in the avatar menu.
  The page itself (`#/seyahatler`) has a back link to Profil and keeps Profil highlighted in the nav.
  The "Gelme planı ekle" box on city pages still opens it.

## 2026-11-21: rebuilt as a real site in its own repo

The site now lives in https://github.com/emrebarin22-commits/turkanomad (branch `main`):
Vite front end in the demo's design + Supabase backend (`supabase/migrations/0001_init.sql`),
strong-password sign-up with required terms/KVKK consent, legal pages, data export and account deletion.
Future changes to turkanomad.com go there, not into demos/turkanomad-com. Setup steps are in that repo's README.

## 2026-11-24: polish pass ("elden geçir") on the TURKANOMAD repo

Branch `polish/2026-11-24` in emrebarin22-commits/TURKANOMAD (not yet merged into `main`).
Skills: impeccable polish playbook (states, contrast, focus, responsive). taste-skill's finish gate was not run:
it checks pages built with its own kit, which this app does not use.
Checked 17 routes × desktop, tablet, phone and dark mode, as guest and member, with automatic checks
(console errors, overflow, tap targets, unlabelled controls, alt text, headings) plus keyboard Tab order.

- Bug: `[hidden]` lost to component display rules, so the city rating form was always open and the bell badge
  could show with nothing unread. Fixed globally.
- Bug: a focus ring was drawn around the whole page after each navigation (thin white line under the content in dark mode).
- Colour: dark-mode buttons now use a deeper red fill token (`--red-fill`) so white text passes contrast.
- Structure: Profil has a real h1; admin "Belgeyi aç" is a full-size button; logo link is a 44px target.
- Tablet: open-city cards are 4:3 instead of 4:5.
Left as is: small inline text links inside sentences (allowed by WCAG 2.5.8); the demo-mode badge (demo builds only).

## Keşfet design pass (24 Nov 2026, TURKANOMAD `feature/discovery` 3f186c2)

- Live numbers (cities / members / professionals) moved directly under the headline. The intro band, which repeated the hero, is now a photo strip of five cities.
- "Neden TurkaNomad?": the six identical icon cards became a two-column editorial list.
- Map legend fits on one line. Open communities get a soft pulse that is off under reduced motion.
- "Nasıl çalışır" is now a numbered timeline. Sign-up buttons went from 6 to 3 (header, headline, final band).
- Filter chips no longer show the "27/27" coverage counts.
- Fixed a mobile horizontal overflow (legend and map hint) and the gap above the footer.
- Data: Nomads.com was reviewed as a source for internet, rent and trip cost. It was not imported because there is no reuse licence and its metrics don't match the definitions (average crowd-sourced internet speed, rent in the centre). Waiting for the owner to decide.
- Owner chose option (a): Nomads.com figures imported with credit (TURKANOMAD db73e10). Internet, rent and 7-day trip now filled for 27/27 cities; the TRY conversion uses the TCMB 24.11.2026 rate; fast-internet threshold is 50 Mbps; default budget is 60.000 ₺.

## Data completion + mobile polish (24 Nov 2026, TURKANOMAD 2e1a2d1)

- Culture now covers 27/27 cities. Zürich has a UNESCO site inside the city (Pile Dwellings). The other 6 cities have none inside their limits and now show "Şehirde UNESCO alanı yok". No "Veri yok" is left on the site.
- Mobile (mobile-native, impeccable/adapt):
  - hover styles gated to fine pointers (29 rules)
  - touch-action: manipulation, and no long-press selection on controls
  - 44px tap targets for footer and auth links
  - chip rows fade at the cut edge and snap
  - auth forms sit on the page instead of in a card
  - the compare pill sits next to the Şehirler title
  - email fields: no autocapitalize, "next" key
- Not done: real-device testing (sticky hover and keyboard behaviour need hardware), and overscroll-behavior. This is a content site, so pull-to-refresh is left on.

## 25 Nov 2026: Şehirler, map labels, member home, map fixes (TURKANOMAD main e5dc3cf)

- Şehirler: the grid comes first; the intro and the data note moved below it.
- Map pins: one-line labels with IATA codes and a bare count (`LON 151`); `<5` is dropped.
- Members land on their own city: weather, counts, shortcuts and upcoming events. The world map is at `#/kesfet/harita`. The visitor pitch is shown only to guests, and on mobile "neler var" now comes before "Neden".
- Map: zoom-out stops at the frame, which keeps the image's proportions (no empty bands). The legend strip was removed and replaced by a small credit in the corner.
- Pushed to main; the deploy branch was built. Hostinger does not pull it on its own and the FTP secrets are still missing, so the owner uploads the zip by hand.

## 26 Nov 2026: unslop pass (unslop by @heydamir, CC BY 4.0), TURKANOMAD branch `unslop/2026-11-26` (0fd0234)

- Audit (light slop):
  - 800-weight headings in 40 places
  - negative tracking on small text
  - tinted icon tiles
  - pill buttons everywhere
  - a looping pin pulse and hover zoom
  - a red gradient border on the pro box
  - a centred closing band
  - trailing periods on subheads
- The owner chose "go further".
- Direction:
  - Product: a free community that brings Turks abroad together city by city on one map.
  - Character: warm, trustworthy, guiding.
  - World: maps, passports, airport boards.
  - Moment: the satellite map (for members, their city photo).
  - Signature: the IATA code tag.
- Changes:
  - Figtree, Instrument Serif and IBM Plex Mono, self-hosted (OFL); Montserrat removed
  - warm paper ramp in light and dark, red as the one accent
  - line icons without tiles, 10px controls
  - hero: headline, owner's line, one primary plus a quiet link, mono numbers, then the map
  - code tags on the map, strip, Şehirler cards and the member city card
  - closing band split
  - no looping motion
- Fixed: the map frame was narrower than its box at 1440 px. This is a regression in the zip from 25 Nov.
- Before/after: `unslop-desktop.png`, `unslop-mobile.png`.

- 26 Nov: unslop pass merged to TURKANOMAD main (1189983); deploy branch built (cab1573). The FTP deploy failed again because the secrets are missing; the owner received turkanomad-canli-2026-11-26.zip to upload by hand.

## 2 Dec 2026: grid homepage, city guides, contact pop-up (TURKANOMAD branch `feature/grid-home-guides`, 1d8e461)

- The world map was removed entirely: code, satellite images, map data and build scripts.
- Keşfet for guests now has:
  - hero
  - four highlight tiles (events with the next one named, Turkish-speaking professionals, plan your route, city guides)
  - the city grid with search and filters
  - the pro sign-up and sponsored card
  - the landing sections
- Members still land on their own city.
- City guides for London, Barcelona, Berlin and Amsterdam cover where to eat, how to find a flat and nightlife. Each item cites a source and was checked 2 Dec 2026. Closed venues (Watergate) are left out.
- "Bize ulaş" pop-up in the lower right: a message form, an e-mail fallback and the FAQ. Migration 0004 adds contact_messages (anyone sends, admins read, 5 per hour per address), and admins see them under Yönetim → Mesajlar.
- Tests: 187 UI checks and the SQL scenarios pass. This branch includes İstanbul and the help button from feature/istanbul-help.

## 2 Dec 2026: release to main (TURKANOMAD 95ae4da)

- Backups:
  - branches `backup/2026-12-02-live-main` (1189983) and `backup/2026-12-02-grid-home` (c33a423); tag pushes were refused by the proxy
  - zip of the live page and its code (`index-C_yU3TMI.js`)
- All cities are open (migration 0005).
- Expert request on every professionals list; planned pilot events with "İlgileniyorum"; highlights alternate right/left.
- The owner asked for invented member counts and ratings; I declined.
- Instead, empty communities show an official figure with its source (Berlin city; England & Wales and Netherlands country level; nothing for Barcelona) or "Yeni açılıyor · ilk üyelerden ol". Cities without a rating show "Yeni · ilk puanı sen ver".
- FTP deploy reports success but still lands in a folder the site does not serve, so the live site is unchanged. The owner got `turkanomad-canli-2026-12-02.zip` to upload by hand.
- The owner must run migrations 0003–0005 in Supabase.

- 2 Dec: rotating hero (highlights out of the grid) merged to TURKANOMAD main e90f864, deploy branch 9910d37. The FTP deploy succeeded but the site is still unchanged (wrong folder); the owner got turkanomad-canli-2026-12-02b.zip.
