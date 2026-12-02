# Almila Tanıtım demo: unslop pass (coding-agent prompt)

Work on the Almila Tanıtım demo site (`index.html`, `isler.html`, `style.css`, `img/`), the version published at https://claude.ai/artifact/LJpPqtXNqpCB9xfBRdFqwB on 2 December 2026. Apply the changes below, check desktop (1440×900) and phone (390×844) after each section, and hand back a reviewable diff. Keep all Turkish copy unless a change below names new wording. Do not invent facts, clients, partners or figures.

Method: *unslop* by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0.

## Verdict

**Light slop.** The page already has a real brand and should keep it:
- the red `#EC1C24`, slate `#596E7F` and ink `#2B3540` palette
- the logo
- Jost headings with Inter body
- square-cornered buttons and the red closing dot in "İyi fikir, iyi tasarım."

Work in **polish mode**. Fix the signs listed below and leave the palette, the fonts, the section order and the content in place.

## Direction (build every change around this)

- **Product:** an İzmir advertising agency that does print, outdoor, digital and software work for companies end to end.
- **Character:** exact, hands-on, confident.
- **World:** the print shop. Press sheets, cut lines, registration marks, trade-fair stands and building wraps.
- **Moments:** the agency's own finished work, which is the photography of Kapp, Ducomp, Has Medikal and Martı. That work carries the color; the chrome stays white, mist and ink.
- **Signature:** the red full stop that closes a headline ("İyi fikir, iyi tasarım**.**"). Use it on the hero `h1`, every section `h2` and the contact `h2`, and nowhere else. Move the inline `style="color:#EC1C24"` into one class: `.dot{color:var(--red)}`.

## Audit: signs found, and where

1. **Uppercase tracked labels.** They appear in five places:
   - `.eyebrow` (`letter-spacing:.14em; text-transform:uppercase`)
   - `.tech h3`
   - `.sub`
   - `.wcard .tag`
   - `.demo-flag`
2. **Three accents competing:**
   - the service cards use red, slate and ink top borders (`.card`, `.card.s`, `.card.k`)
   - the service icons are stroked in three different colors
   - `.stat` and `.insight` fill whole blocks in red and slate
   - the contact icons are red
3. **A looping motion that means nothing.** The client-logo marquee (`.marquee .track`, a 50 s infinite scroll).
4. **Hover lift on cards.** `.wcard:hover{transform:translateY(-4px);box-shadow:0 14px 34px …}`.
5. **Decorative filler.**
   - The diagonal stripe overlay (`.stripe`) on the hero and the contact band.
   - Background photos at 16–18% opacity behind the hero and the two dark service cards (`.hero-bg`, `.soft .bg`).
   - The hero's only visual is a giant white logo (`.hero .mark`).
6. **Off-grid spacing.** Values such as 13.5px/26.5px (`.btn.ghost` padding), 22, 26, 34, 18 and 14px.
7. **Vague or unverifiable copy.**
   - "En güzel teknolojiler arasından…"
   - "ve daha birçok Microsoft ürünü", "ve AWS'nin diğer tüm ürünleri", and the trailing "…" in the tech lists
   - The partner badges ("AWS Partner Network", "Google Cloud Partner") and the client logos are claims that need confirming (see *Ask the owner*).
8. **Accessibility.**
   - The work cards show their photos as CSS backgrounds with no alt text (`.wcard .ph`).
   - The menu button sets `aria-expanded` but the list has no id or `aria-controls`.

## Changes, in pass order

### 1. Spacing (4 px grid)
- Snap every padding, margin and gap to multiples of 4. Specifically:
  - `.btn` → `16px 28px`
  - `.btn.ghost` → `14px 26px` with a `2px` border, so both buttons are 52 px tall
  - `.hero p.lead` margin → `24px 0 0`
  - `.wcard .b` → `24px`
  - `.card` → `36px 32px` (keep)
  - `.about .txt p` margin → `0 0 16px`
  - `.marquee` padding → `24px 0`
- Section rhythm: keep `section{padding:96px 0}`. Heading → content is 48 px everywhere: `.svc`, `.works` and `.tech` all use `margin-top:48px`.
- Use `gap:24px` for all card grids (`.svc`, `.soft`, `.works`).

### 2. Color
- **Red is the only accent.** It goes on:
  - the primary button and the nav "İletişim" CTA
  - the red dot signature
  - the active nav underline
  - the 4 px bar under work photos (`.wcard .ph` bottom border)
  - the hero's 8 px `.redbar`
- **Slate becomes a neutral.** Use it for secondary text on dark surfaces and for the second dark surface. Do not use it as a second accent.
- **Service cards:**
  - All three share one top rule: `border-top:4px solid var(--ink)`, with the first card in red. Remove `.card.s` and `.card.k` border colors.
  - Icons take the text color `var(--ink)` at 1.5 stroke and 32 px. No per-card colors.
- **`.stat` blocks (isler.html):** white or mist cards with an ink figure; only the figure that matters most may be red. **`.insight`:** mist background with ink text.
- **Contact:** icons in `#AEB7BF` (secondary on ink) instead of red.
- **Borders:** one hairline token, `--rule: rgba(43,53,64,.10)`. Replace the scattered `#E3E5E6` and `#D1D3D4` borders with it.

### 3. Icons
- One set, one size: 20 px in the contact list and 32 px on the service cards, all at `stroke-width:1.5` and `currentColor`. Remove the hard-coded `stroke="#EC1C24"`, `#596E7F` and `#2B3540` attributes.

### 4. Copy
- **Hero lead:** keep it, but cut it to one line of facts: "İzmir’den geleneksel ve dijital reklam, baskı ve yazılım: fikirden üretime tek ekip". Keep the two buttons, "Yapılan İşler" (primary) and "Hizmetlerimiz" (ghost).
- **Ürün Yazılım Geliştirme:** replace "En güzel teknolojiler arasından ihtiyaçlarınıza uygun olanlarını seçerek…" with "İhtiyacınıza uygun teknolojiyi seçiyor; web, mobil ve masaüstü yazılımı teslime kadar takip ediyoruz".
- **Tech lists:**
  - drop the trailing "…", "ve daha birçok Microsoft ürünü" and "ve AWS'nin diğer tüm ürünleri"
  - list only what is named
  - use " · " as the only separator; remove the en dashes in "Android Native – Kotlin" and "NodeJS – Deno" and write "Kotlin" and "Node.js, Deno"
- **Short strings:** headings, labels and buttons end without a period, except the red-dot headlines, where the dot is the signature.
- **Footer:** the "Taslak" badge becomes quiet text: "Taslak" in 12 px, muted, sentence case.

### 5. Type
- **Uppercase labels go:** `.eyebrow`, `.tech h3`, `.sub`, `.wcard .tag` and `.demo-flag` become sentence case with `letter-spacing:0`.
  - `.eyebrow`: 14 px, weight 500, color `var(--red)`, which is the one small red text allowed.
  - `.tech h3`: Jost 18 px, weight 500, ink.
  - `.wcard .tag`: 13 px Inter, muted.
- **Weights:** headings stay Jost 400/500, body Inter 400, buttons Inter 500 instead of 600.
- **Numbers:** `.stat b` gets `font-variant-numeric:tabular-nums`.

### 6. Layout
- **Hero (asymmetric split):** keep the text on the left (`1.1fr`). Replace the logo mark on the right (`.hero .mark`) with **one real work photograph**: the Kapp trade-fair stand or the Ducomp building wrap from `img/`. Size it at least 45% of the width with aspect 4:5, `object-fit:cover`, sharp corners.
  - Remove `.hero-bg` (the 18% desk photo) and the `.stripe` overlay. The hero background becomes solid `var(--ink)`.
  - Keep the 8 px `.redbar` at the bottom.
  - On phones the photo comes after the buttons, at full width and aspect 4:3.
- **Client logos:** replace the marquee with a static grid: `repeat(auto-fit,minmax(140px,1fr))`, logos at 40 px height, grayscale at 70% opacity, full color on hover. Remove the duplicated `aria-hidden` logo set and the `@keyframes scroll` rule.
- **Dark service cards (`.soft`):** remove the `.bg` photo layers. The cards are solid slate and ink with the same 40 × 36 px padding.
- **Nav:** logo height 60 → 48 px, so the bar is 72 px tall.

### 7. Details
- **Work cards:**
  - Replace `div.ph` background images with `<img>` elements carrying real alt text, for example `alt="Kapp Mutfak fuar standı"`.
  - Keep `aspect-ratio:4/3`, with `object-fit:contain` for Has Medikal.
- **Hover:** `.wcard` changes surface only: the photo goes to `opacity:.92` and the title gets a red underline. No translate, no shadow.
- **Focus:** add `:focus-visible{outline:2px solid var(--red);outline-offset:2px}` to links, buttons and work cards.
- **Menu button:** add `aria-controls="nav-menu"` and `id="nav-menu"` on the `<ul>`. Close the menu on Escape and when a link is clicked.
- **About figure:** keep the red L-frame (`.about figure::after`); it is part of the brand. Snap its offset to 16 px and its thickness to 8 px.

### 8. Visuals
- No new graphics. The hero photo from pass 6 is the moment. If none of the existing photos crops well at 4:5, leave a solid `var(--slate)` slot of the same size, with no text, and list the needed photo in the hand-off: "Kapp fuar standı, dikey, en az 1200 × 1500 px".

### 9. Motion
- Remove the marquee animation (see pass 6) and the card lift.
- **Keep:** button background transitions at `160ms cubic-bezier(.22,1,.36,1)`, the logo grayscale → color hover at 200 ms, and `html{scroll-behavior:smooth}` inside `@media (prefers-reduced-motion:no-preference)`.
- No entrance animations.

## Ask the owner (do not publish until confirmed)

- Are all 16 client logos (FedEx, Garanti BBVA, Hürriyet …) real, current clients the agency may show? Remove any that are not.
- Are the "AWS Partner Network", "Microsoft Azure", "Google Cloud Partner", "Novatek", "Avva Mobile" and "Sight" partnerships current and allowed to be shown with logos? Remove any that are not.

## Done when

- None of the eight audit signs remains: no uppercase tracked labels, no second accent, no looping motion, no hover lift, no stripe or faded background photos, nothing off the 4 px grid, no vague claims, no missing alt or ARIA.
- The hero shows one real work photo next to the headline on desktop and below the buttons on phones.
- Red appears only in: the primary button and CTA, the dots, the eyebrows, the active nav state, the photo bars and the about frame.
- Both pages (`index.html`, `isler.html`) are checked at 1440 and 390 px, with keyboard navigation through the nav, cards and lightbox.
- Report the changed files and before/after screenshots of the hero and the services section.

---
unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0
