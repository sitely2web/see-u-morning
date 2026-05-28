# Design decisions — See U Morning

## References
- Primary: sundayinbrooklyn.com — food-forward layout, neighbourhood warmth, editorial type hierarchy, operational clarity

## Photography
| Section | Asset | Photographer | Pexels URL |
|---------|-------|--------------|------------|
| Hero | Authentic street food stall, steamed buns | Mackenzie Ryder | https://www.pexels.com/photo/steamed-buns-at-market-6440094/ |
| Story | Hands crafting a dumpling, artisan close-up | Sean Connery | https://www.pexels.com/photo/a-person-holding-a-dumpling-14698648/ |
| Menu divider | Xiao long bao in bamboo steamer | Jonas F | https://www.pexels.com/photo/steamed-dumplings-in-the-bamboo-steamer-6752827/ |

## Favicon
- File: dumpling.png — round dumpling icon matches the brand's illustrated mascot style

## Typography
- Display: Playfair Display — warm editorial serif that elevates the handmade craft narrative without being stuffy
- Body: DM Sans — clean, modern, pairs naturally with Playfair; excellent legibility at menu-item scale

## Spacing
- Base unit: 8px — standard harmonic scale, consistent with Sunday in Brooklyn's disciplined rhythm

## Colour
- Background: #F7F4EE — warm off-white reads as morning light, pulled from logo packaging tone
- Gold accent: #C9A465 — extracted directly from logo stamp colour
- Dark: #1C1912 — warm near-black, avoids harshness of pure #000
- Linen (reviews bg): #EDE8DE — section contrast without introducing a new hue
- Muted text: #7A6E62 — warm grey, harmonises with the overall palette

## Motion
- Easing: cubic-bezier(0.25, 0, 0, 1) ease-out — confident, fast settle
- Duration: 500ms — enough to feel designed, not long enough to feel slow
- Property: opacity + translateY(24px) — hierarchy-supporting, not decorative

## Section decisions

### Nav
Transparent over hero, solidifies to rgba(247,244,238,0.95) + backdrop-filter blur on scroll. Brand name in Playfair, "Find Us" in tracked uppercase DM Sans. Both colours transition with the nav state. No hamburger — single anchor link is sufficient for a single-page site.

### Hero
Full-viewport, left-aligned (anti-pattern: centred hero with two symmetrical buttons avoided). Overlay is a bottom-heavy gradient — dark at foot where text sits, lighter at crown to show image detail. Headline uses clamp(42px, 7vw, 80px) for fluid scale. Sub-headline capped at 440px max-width for comfortable line length. Single CTA anchors to menu.

### Story
50/50 grid split: text left, image right. Image fill is `object-fit: cover` with a subtle hover scale (1.03) for tactile feedback. Copy is two short paragraphs — constrained to three sentences per design rules. "Made by hand, every morning" leads — specific, not generic. Staggered reveal on text elements (0 / 80 / 160 / 240ms).

### Menu Divider
320px atmospheric band — narrow so it reads as punctuation between story and menu, not a full section. Overlay at 52% — enough to ensure text legibility while preserving the bamboo steamer warmth. Chinese characters "菜 单" spaced wide and dimmed at 60% opacity — present but not competing.

### Menu
8 categories in a 2-column grid. Category headers use Playfair for the English name + gold label for the Chinese — bilingual without shouting. Items have a subtle half-opacity border between them. Add-on pricing for jianbing shown in a left-bordered callout block — visually distinct from item rows. Grid collapses to 1-column at 1024px for tablet readability.

### Reviews
Warm linen background (#EDE8DE) contrasts the white menu section above. Reviews sit in white cards without borders or shadows — padding and background alone create the containment (anti-pattern: card borders on testimonials avoided). Stars in gold. Author line in uppercase muted — low visual weight, supporting role. Grid collapses to 1-column at 1024px.

### Visit
Split layout: info left, map right. Hours presented as a definition list grid — semantic and scannable. Map iframe fills the right column at 420px height desktop. Address used verbatim from confirmed business details. Phone number is a real `tel:` link.

### Footer
Dark (#1C1912) for strong terminal contrast. Three tiers: brand name / meta info / photo credits. Credits link to individual Pexels photo pages as required by attribution rules.

## Polish pass notes
- Added `:focus-visible` gold outline globally — keyboard navigation accessible throughout
- Added `font-optical-sizing: auto` on Playfair Display headings — sharper rendering at large sizes
- Added `border-top: 2px solid var(--c-gold)` to review cards — visual anchor without a full border, avoids the anti-pattern of generic card borders
- Added `.footer__meta a` hover styles — phone link in footer was unstyled
- Removed inline `style` attribute from vegetarian jianbing menu item — moved to `.menu__item--spaced` utility class
- Verified: all `href="#*"` anchors resolve to real section IDs
- Verified: `overflow-x: hidden` present on html and body in reset.css
- Verified: Pexels attribution links point to individual photo pages
