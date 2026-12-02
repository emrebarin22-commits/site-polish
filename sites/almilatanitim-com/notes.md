# almilatanitim.com demo: notes

## 2 Dec 2026: polish pass (unslop + contrast), artifact LJpPqtXNqpCB9xfBRdFqwB v6

Request: "looks too slop, AI generated, colors seem off, no contrast, pls fix".

Skills: unslop (audit and passes), impeccable polish, ui-ux-pro-max pre-delivery checks (contrast, 44 px targets, focus, no horizontal scroll).

Measured before:
- White on brand red (buttons): 4.41:1.
- Red labels: 4.41:1 on white and 4.01:1 on mist.
- Lead and card text on slate: 4.46:1, with a faded photo and stripes underneath.

Changes:
- Color:
  - Red is the only accent. `--red-ink` #D2161E (5.4:1) is used for buttons and small red text; brand #EC1C24 is kept for the dots, bars and frame.
  - The hero background is solid ink (white text 12.5:1).
  - Slate card darkened to #3F5262.
  - The red dot on dark backgrounds is #F2464D (3.4:1).
  - All cards share one ink rule (the first is red); icons use currentColor.
- Layout:
  - The hero shows a real job (Kapp product shoot) instead of the white logo.
  - The stripe overlay and faded background photos are removed.
  - The client marquee became a static logo row.
  - The tech grid has 3 columns.
- Type and copy:
  - Uppercase tracked labels are now sentence case.
  - The hero lead was rewritten.
  - The tech lists name only real items ("…" and "ve daha birçok…" removed).
  - Case labels use sentence case.
  - Section h2s end with the red dot.
- Motion: the card lift and the marquee are removed; only colour and opacity hovers remain.
- Accessibility:
  - Work cards are now `<img>` with alt text.
  - The menu has `aria-controls`, closes on Escape and when a link is tapped.
  - Focus rings everywhere.
- Check: no text below AA on either page (desktop and 390 px), no horizontal scroll, all targets at least 44 px.

Open question for the owner: are all client and partner logos current and allowed to be shown?
