# Rebuild to the reference language (Zara / Apple / McDonald's MA menu)

Parent instruction 2026-12-18 23:03: the user sent three references and said "make it like this shape".
Shared language to take (not their content, logos, photos or copy):
- full-bleed photography, edge to edge, no rounded cards floating on a background
- very large type scale: mobile headline ~44-52px on 390px, one or two lines, tight leading
- one idea per screen; a screen per idea; enormous padding between screens (>= 90px mobile)
- thin chrome: a wordmark and one action; no boxes, no borders, no badges
- legible and impressive before a word is read: the photograph does the work
- product/menu presented as a photo grid, image first, name and price small beneath
- light canvas (white / near-white) for the editorial screens, photography for the rest
  -> the cream page was explicitly called out as "a template with a cream background"

Evidence captured: /tmp/ref-https-www-apple-com--1.png and -2.png (live mobile render, 390 CSS px,
DSF 2). zara.com and mcdonalds.ma block automated capture (blank page / bot splash), so their
patterns above are from the parent's description and their known structure, not from a capture.

## Plan for the Copper Spoon page
1. Hero: full-bleed photograph at 100svh, wordmark top-left small, one line of type bottom-left
   (name + "East 6th, Austin"), single copper pill. No paragraph over the photo.
2. Statement screen on near-white: one sentence at 40-52px, centred, huge margins.
3. Menu as a photographic grid: 3 dishes per screen, big image, name + price beneath, 2-up on
   desktop, 1-up on phone with 100% bleed images.
4. Full-bleed room photograph, small caption only.
5. Visit screen on near-white: address as the headline, hours, phone as a large link, two buttons.
6. Footer: demo disclosure, credits, studio link. Keep robots noindex + Disallow.
Keep: real measured weight, reduced-motion handling, mobile call bar.
