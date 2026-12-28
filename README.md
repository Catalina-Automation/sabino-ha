<div align="center">

# Sabino for Home Assistant

**A Sonoran theme for Home Assistant**, by [Catalina Automation](https://usecatalina.ai).
Sabino Day in canyon sand, Sabino Night in canyon twilight, switching with your device.

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?style=flat-square)](https://hacs.xyz/)
[![Release](https://img.shields.io/github/v/release/Catalina-Automation/sabino-ha?style=flat-square&label=release)](https://github.com/Catalina-Automation/sabino-ha/releases)
[![Stars](https://img.shields.io/github/stars/Catalina-Automation/sabino-ha?style=flat-square)](https://github.com/Catalina-Automation/sabino-ha/stargazers)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.10-18BCF2?style=flat-square)](https://www.home-assistant.io/)
[![License](https://img.shields.io/github/license/Catalina-Automation/sabino-ha?style=flat-square)](https://github.com/Catalina-Automation/sabino-ha/blob/main/LICENSE)

[Install](#install) · [Screenshots](#screenshots) · [Fonts and cards](#fonts-and-cards) · [Sabino for terminals and editors](https://github.com/Catalina-Automation/sabino-theme)

<img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/day.webp" alt="Sabino Day on a Home Assistant dashboard" width="100%">

</div>

## Why Sabino?

Home Assistant's default colors are bright and generic: stock red, green, and yellow
for every state, on every card. Sabino replaces all of them with one restrained
palette. Green means it worked, terracotta means it stopped, gold means look at this.
Everything you can press is prickly pear by day and cactus bloom by night.

## Features

| | |
|---|---|
| **Day and Night** | One theme with light and dark modes. Set Home Assistant to Auto and it follows your device. |
| **Every color** | Overrides every color variable Home Assistant's frontend defines, as of 2026.10, so no stock color shows through. |
| **State colors** | Gauges, tiles, badges, alerts, and climate modes draw from the palette instead of Home Assistant's defaults. |
| **Typography** | Funnel Display for headings, Funnel Sans for interface text, JetBrains Mono for times and code. Prefer serif headings? Choose [Sabino Serif](#sabino-serif). |
| **Bubble Card** | Radii, surfaces, shadows, accent, and climate colors cascade to every Bubble Card with no extra setup. |
| **Design tokens** | The raw palette (`--pear-500`, `--sage-500`, `--sand-200`, …) and aliases such as `--brand` are CSS variables your own cards can use. |

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/day.webp" alt="Sabino Day"><br><sub><b>Sabino Day</b> · canyon sand surfaces, prickly pear accent</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/night.webp" alt="Sabino Night"><br><sub><b>Sabino Night</b> · canyon twilight surfaces, cactus bloom accent</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/day-serif.webp" alt="Sabino Serif by day"><br><sub><b>Sabino Serif, Day</b> · the same colors with Newsreader headings</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/night-serif.webp" alt="Sabino Serif by night"><br><sub><b>Sabino Serif, Night</b> · the same colors with Newsreader headings</sub></td>
  </tr>
</table>

Both themes come in the one download. Here they are side by side:

<img src="https://raw.githubusercontent.com/Catalina-Automation/sabino-ha/main/images/headings.webp" alt="Sabino with Funnel Display headings, left, and Sabino Serif with Newsreader headings, right, by day and by night" width="100%">

To use the serif one, see [Sabino Serif](#sabino-serif).

## Updating from an older version

2.0 and 2.2 change the fonts, and HACS only updates the theme. After updating:

1. Replace `/config/www/sabino-fonts.js` with the
   [new one](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-fonts.js).
2. In **Settings › Dashboards › ⋮ › Resources**, change the end of its URL to `?v=2.2.0`.
3. Reload the page.

Coming from 1.x: if a header still shows a serif after that, its card has the old font typed in: replace
`'Newsreader'` with `var(--font-display)` in that card.

Until you update the fonts, text stays in the font you have now. To keep the serif
headings, choose [Sabino Serif](#sabino-serif). What changed and why, and how to stay on the old look, is in the [changelog](CHANGELOG.md).

## Install

### 1. Download with HACS

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Catalina-Automation&repository=sabino-ha&category=theme)

Or open **HACS** in Home Assistant, search for **Sabino**, open it and choose
**Download**. Sabino is in HACS's default list, so there's no repository to add.

<details>
<summary>Manual download (without HACS)</summary>

Copy [`themes/sabino.yaml`](themes/sabino.yaml) into the `themes/` folder of your
Home Assistant config.

</details>

### 2. Load themes

Home Assistant only reads the `themes/` folder if `configuration.yaml` says so. If
yours doesn't already, add this and restart:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

> 💡 Already have a `frontend:` section? Add `themes:` to it instead of adding a second one.

Otherwise, run the `frontend.reload_themes` action to pick up the new theme without
restarting.

### 3. Choose Sabino

Open your **Profile**, set **Theme** to **Sabino**, and leave the mode on **Auto** to
follow your device. Choose Light or Dark to pin one.

To make Sabino the default for everyone, call `frontend.set_theme` with
`name: Sabino` twice, once with `mode: light` and once with `mode: dark`.

### 4. Add the fonts

The theme names its fonts but can't load them itself, so add them once as a
dashboard resource. Skip this and everything still works, in Home Assistant's
default font.

1. Download [`sabino-fonts.js`](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-fonts.js)
   and put it in your config's `www/` folder, so it's at `/config/www/sabino-fonts.js`.
2. **Settings › Dashboards › ⋮ › Resources › Add resource.** Enter the URL
   `/local/sabino-fonts.js?v=2.2.0` and choose **JavaScript module**.
3. Reload the page. On the phone app, pull to refresh once.

When a release updates the fonts, replace the file and change `?v=` to the new
version, so browsers don't keep the old copy.

#### Sabino Serif

The download includes a second theme, **Sabino Serif**: the same colors, with headings in
Newsreader, the serif Sabino used before 2.0. To use it:

1. Add the fonts as above, then do the same for
   [`sabino-serif.js`](https://github.com/Catalina-Automation/sabino-ha/raw/main/fonts/sabino-serif.js), with the URL
   `/local/sabino-serif.js?v=2.2.0`. Without it, headings use Georgia or your
   device's own serif.
2. In your **Profile**, set **Theme** to **Sabino Serif**.

See the two [side by side](#screenshots).

The heading font covers card titles, Home Assistant's own page headings, and any card of
yours that uses `var(--font-display)`. Home Assistant doesn't let a theme change the font
of section headings or Markdown cards, so those stay in Funnel Sans in both themes. The greeting in
the screenshots is a Markdown card styled with card-mod to use the heading font.

## Fonts and cards

- **Fonts** come from `sabino-fonts.js` ([step 4](#4-add-the-fonts)): Funnel
  Display, Funnel Sans and JetBrains Mono, embedded so they load offline and show up
  reliably when the phone app opens. They're latin subsets under the
  [SIL Open Font License](fonts/licenses/); other alphabets use your system's fonts.
  More in [`fonts/`](fonts/README.md).
- **[card-mod](https://github.com/thomasloven/lovelace-card-mod)** is optional. With
  it, the sidebar is set in Funnel Sans too. Without it, the sidebar stays in Roboto.
- **[Bubble Card](https://github.com/Clooos/Bubble-Card)** is optional. If you use it,
  it picks up the theme on its own.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

"Sabino" and "Catalina Automation" are trademarks of Catalina Automation LLC and
aren't covered by the GPL: modified versions need a different name. See
[NOTICE](NOTICE). The fonts are under the SIL Open Font License.
