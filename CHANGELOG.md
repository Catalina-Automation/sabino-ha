# Changelog

## 2.2.2

The docs now cover the Home Assistant Marketplace, which replaced HACS in Home Assistant 2026.11.
The theme and fonts are the same as in 2.2.1, so there is nothing to do after updating.

- Install steps for **Settings › Marketplace**, with a new button that opens Sabino there. On
  versions before 2026.11, the button opens Sabino in HACS.
- Shorter steps for loading the theme: the Marketplace does it by itself, and newer Home Assistant
  configs are already set up for it.

## 2.2.1

- The sidebar is now set in Funnel Sans, like the rest of the interface. It was Roboto. This
  needs [card-mod](https://github.com/thomasloven/lovelace-card-mod).
- Removed some card-mod styles for older text that never took effect.
- New screenshots that show Funnel Sans.

The fonts are the same as in 2.2.0, so updating the theme is all you need to do.

## 2.2.0

Interface text is now set in Funnel Sans, the companion to the Funnel Display headings. It was
Geist. The colors are the same.

### Do this after updating

HACS updates the theme but not the fonts. If you added `sabino-fonts.js`:

1. Replace `/config/www/sabino-fonts.js` with the
   [new one](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-fonts.js).
2. In **Settings › Dashboards › ⋮ › Resources**, change the end of its URL to `?v=2.2.0`.
3. Reload the page. On the phone app, pull to refresh once.

Skip this and everything still works: text stays in Geist. `sabino-serif.js` has the same font as
before, so there's no need to replace it.

If a card of yours names `'Geist'`, change it to `var(--font-ui)` so it follows the theme.

## 2.1.1

New screenshots that show the 2.1 colors. The theme is the same as in 2.1.0, so there is
nothing to do after updating.

## 2.1.0

Sabino Night gets a softer accent and a warmer glow, and Sabino Day gets a truer turquoise.
The fonts are the same, so updating in HACS is all you need to do.

### What changed at night

- **Cactus bloom is a dusty rose.** Buttons, sliders and links go from a bright pink,
  `#F08EB4`, to `#D99CAC`.
- **Lights and switches that are on glow canyon light**, a soft peach, `#EFAE7C`. They
  were gold.
- **Gold only means a warning now.** At night, a lamp that was on used to be the same gold
  as a warning.
- **Warning buttons are gold too.** Their light background was still orange.

### What changed by day

- **Turquoise is lighter.** Water, fans, cooling and charts go from a dark teal, `#02646D`, to
  `#2A9A98`. Text and code use a slightly deeper one, `#107C80`, so they stay easy to read.

If your own styles use `--brand`, `--pear-*`, `--on-glow`, `--amber-color` or `--agave-*`, they
follow. For turquoise text, use the new `--agave-ink`.

## 2.0.0

**Your dashboards will look different after this update.** Sabino has new colors and new
fonts. Nothing about your setup changes: the theme is still called Sabino, it still
follows Light, Dark and Auto, and your cards and layouts are untouched.

### Do this after updating

HACS updates the colors but not the fonts. If you added `sabino-fonts.js`:

1. Replace `/config/www/sabino-fonts.js` with the
   [new one](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-fonts.js).
2. In **Settings › Dashboards › ⋮ › Resources**, change the end of its URL to `?v=2.0.0`.
3. Reload the page. On the phone app, pull to refresh once.

Skip this and everything still works: text stays in Hanken Grotesk, the font you have now,
and headings use it too.

**Want to keep the serif headings?** Choose the new **Sabino Serif** theme in your Profile.
It has the 2.0 colors with Newsreader headings. Once you replace the fonts file, also add
[`sabino-serif.js`](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-serif.js),
as described in the [README](README.md#sabino-serif).

### What changed

| | 1.x | 2.0 |
|---|---|---|
| **Night background** | Dark green | Canyon twilight, a deep, red-leaning purple |
| **Buttons, sliders, links** | Clay by day, gold by night | Prickly pear by day, cactus bloom pink by night |
| **Errors and heating** | Terracotta | Terracotta, now kept for these alone |
| **Warnings at night** | Orange | Gold |
| **Water, fans, batteries** | Dusty green-blue | Turquoise |
| **Headings** | Newsreader, a serif | Funnel Display, a sans (or Newsreader, in Sabino Serif) |
| **Card titles** | Interface font | Heading font |
| **Interface text** | Hanken Grotesk | Geist |

Sabino Day keeps its cream paper, dark ink and green. Lights that are on still glow gold.

### Why

- **Buttons looked like errors.** The day accent and the error red were nearly the same
  color, so a slider and a fault could look alike. Now terracotta is kept for problems
  and heat.
- **Green got lost at night.** "Locked", "closed" and "OK" were muted green on a dark
  green background. Now green, gold and red all stand out.
- **Red-leaning, because dark purple usually leans blue.** Most purple-heavy themes do,
  and an early draft of 2.0 did too. It looked cold next to Day. Canyon twilight leans red
  instead, toward Day's prickly pear, so the two modes look like the same place at
  different hours.
- **It was hard to read in places.** Some accent text at night fell short of the usual
  contrast guideline (4.5:1). The theme's main text, status and button colors now meet it
  in both modes.
- **Numbers and labels are clearer on a wall tablet** in fonts drawn for screens. The new
  fonts file is also smaller.
- **It looks more like the Sonoran Desert:** prickly pear, turquoise and a canyon at dusk.

### If you use Sabino's colors or fonts in your own cards

- `--brand`, `--ok`, `--warn`, `--alert` and the other names all still work.
- `--clay-50` to `--clay-700`, `--text-on-clay` and `--tint-clay` still work, but are now
  prickly pear or cactus bloom. The new names are `--pear-50` to `--pear-700`,
  `--text-on-brand` and `--tint-pear`.
- **If you used a clay color to mean a problem or heat, switch it to `--alert`.**
- Colors you typed in as hex codes won't change. Look for old greens such as `#1F3328` in
  cards made for Night.
- **If a header still shows a serif**, its card has the old font typed in. Replace
  `'Newsreader'` with `var(--font-display)` so it follows the theme. For
  `'Hanken Grotesk'`, use `var(--font-ui)`.

### Prefer the old look?

For the serif headings alone, use Sabino Serif. For the old colors too, go back to 1.1.3.

In HACS, open Sabino, choose **⋮ › Redownload**, and pick **v1.1.3**. Keep your current
`sabino-fonts.js`; it's the one that version uses.

## 1.1.3

Adds more Sonora design tokens to the theme.

## 1.1.2

Fixes HACS installing the fonts file instead of the theme.
