# Visual system

## Typography and tokens

- Background: porcelain silver `#F5F6F8`, never muddy gray or saturated wallpaper.
- Ink: normal `#2E3036`, strong `#22242A`, tertiary `#566163`. Use solid tertiary for readable metadata rather than fading all text. Reserve red for genuine destructive or error states and pair with language.
- Serif stack: Times New Roman, Times, Noto Serif SC, Songti SC, SimSun, serif. The installed fonts determine actual glyph fallback. Do not redistribute any proprietary font files.
- Body 16px / 1.52. Page title 32–40px / 1.16 / weight 700 / −0.015em. Section title 20px / 1.28 / weight 700. Subhead 16px. Secondary 14–15px, compact metadata 13.5px. No icon-only unlabeled action.
- Radius ladder: 10 / 14 / 20 / 26 / 30 / 999px. Use 26px on standalone cards and 30px on navigation chrome. Use 14px internal controls and capsule buttons.
- Gap `clamp(16px, 2vw, 24px)`, panel inset `clamp(20px, 2.2vw, 26px)`.

## Material and depth

Desktop card background white at 38% opacity, navigation at 32%, controls at 48%; 28px card blur and 32px navigation blur plus saturation near 185–190% on luminous backdrop. White top inset edge (98%), bottom inset edge (42%), subtle full white rim (72%), thin charcoal perimeter (5–8%), ambient shadow around 0 10px 30px at 4.8% opacity and close contact shadow at 2.2%. Keep text crisp. Prefer solid white for reduced transparency or unsupported backdrop filters. Mobile approximation: 14px blur, roughly 116% saturation. Don't stack nested blur layers. Inner rows can use quiet dividers rather than separate shadows.

Primary button: gentle graphite gradient, white ink, 42px desktop minimum height, expanded to 44px on touch. Secondary: white translucent control, regular serif weight, quiet rim. Settings links may use 46px minimum height, right-aligned metadata, 15px inset; use a chevron only for actual navigation. Destructive actions need explicit language and appropriate confirmation in target app.

## Layout

- Desktop: fixed or sticky floating side navigation, 224px width, 20px inset, 30px radius. Inner padding around 24px × 14px. 18px outline icons with about 1.65px strokes. Active page uses filled white pill-like plate, strong ink, bold label, visible current-page state.
- Main workspace starts about 272px from desktop left and uses up to 1060px actual content; page heading margin 32–46px top and common page gap below. Align cards and headers on same grid. Dashboard two equal columns; settings groups commonly one wide card or paired cards.
- Use grouped rows with aligned titles, metadata and controls. A group container has one material treatment, low-contrast internal separators, content-driven row heights, enough room for translated text.
- Below about 760px, switch to one column and a compact top or bottom navigation. In compact tablet layouts a narrower 176px navigation may be retained if readability permits. Use responsive wrapping, not fixed text truncation or viewport zoom restrictions.
- Dialogs: use target app's existing modality, translucent material where readable, solid fallback, clear heading and action order. Preserve focus management and dismissal semantics.

The provided sample uses system serif fallbacks, a subtle gradient background without external resources, and native details/select controls. It intentionally avoids copying original brand assets, specialized optical rendering and presentation-specific animation.
