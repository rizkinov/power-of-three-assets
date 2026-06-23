# Power of Three — Bizzabo site assets

Public asset host for the **Power of Three** APAC campaign Bizzabo event microsite.
Files here are served over HTTPS via GitHub Pages (with permissive CORS), so they can
be referenced from Bizzabo's custom HTML page widgets and Custom CSS field.

**Base URL:** `https://rizkinov.github.io/power-of-three-assets/`

## Fonts

CBRE brand web fonts (`@font-face`-ready). Paste into the Bizzabo **Custom CSS** field:

```css
/* Calibre — body font */
@font-face {
  font-family: "Calibre";
  src: url("https://rizkinov.github.io/power-of-three-assets/fonts/calibre/calibre-web-regular.woff2") format("woff2"),
       url("https://rizkinov.github.io/power-of-three-assets/fonts/calibre/calibre-web-regular.woff") format("woff");
  font-weight: 400; font-style: normal; font-display: swap;
}
@font-face {
  font-family: "Calibre";
  src: url("https://rizkinov.github.io/power-of-three-assets/fonts/calibre/calibre-web-semibold.woff2") format("woff2"),
       url("https://rizkinov.github.io/power-of-three-assets/fonts/calibre/calibre-web-semibold.woff") format("woff");
  font-weight: 600; font-style: normal; font-display: swap;
}

/* Financier Display — headings */
@font-face {
  font-family: "Financier Display";
  src: url("https://rizkinov.github.io/power-of-three-assets/fonts/financier-display/financier-display-web-regular.woff2") format("woff2"),
       url("https://rizkinov.github.io/power-of-three-assets/fonts/financier-display/financier-display-web-regular.woff") format("woff");
  font-weight: 400; font-style: normal; font-display: swap;
}
```

Map the `font-weight` to the matching file (`-light` 300, `-regular` 400, `-medium` 500,
`-semibold` 600, `-bold` 700; add `font-style: italic` blocks using the `*-italic` files).

### Available font families
| Family | Folder | Formats |
| --- | --- | --- |
| Calibre | `fonts/calibre/` | woff2, woff |
| Financier Display | `fonts/financier-display/` | woff2, woff |
| Noto Sans | `fonts/noto-sans/` | ttf |
| Space Mono | `fonts/space-mono/` | ttf |

## Images

| File | Use |
| --- | --- |
| `images/power-of-three-web.jpg` | **Use this on the live page** — ~2400px wide, ~450 KB |
| `images/power-of-three-full.jpg` | Original 11418×4500, 19 MB — archival / download only |

```html
<img src="https://rizkinov.github.io/power-of-three-assets/images/power-of-three-web.jpg"
     alt="Power of Three" style="width:100%;height:auto;" />
```

## Licensing
- **Noto Sans** and **Space Mono** are open-licensed (OFL) — see the license files in
  their folders.
- **Calibre** and **Financier Display** are licensed commercial CBRE brand fonts,
  hosted here in web format for use on official CBRE campaign properties only.
