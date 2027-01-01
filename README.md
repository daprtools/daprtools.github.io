# Dapr Designer Website (`daprtools.github.io`)

This repository hosts the official website and user documentation for **Dapr Designer**, live at **https://daprtools.github.io/**.

- **Metamodel Repository:** https://github.com/daprtools/daprdesigner
- **Sirius Designer & Acceleo Generators:** https://github.com/daprtools/odesign
- **Downloadable Eclipse Plugin:** [`DaprDesignerUpdateSite.zip`](https://github.com/daprtools/odesign/raw/development/DaprDesignerUpdateSite.zip)

---

## Branches

- **`main`**: Live static website served directly by GitHub Pages (`.nojekyll`, `index.html`, `docs.html`, `styles.css`, `script.js`, `assets/`).
- **`development`**: Initial Hugo + Lotus Docs source (`hugo.toml`, `content/en/docs/`).

---

## Site Structure (`main`)

| Path | Purpose |
| --- | --- |
| `index.html` | Landing page with hero visual-to-YAML preview, feature highlights, interactive Building Blocks filter, Acceleo YAML output showcase, and 4-step installation guide. |
| `docs.html` | User Guide covering model organization, Java 21 + Sirius ELK + Acceleo installation prerequisites, first-project walkthrough, exported YAML guide, and running configs with `dapr run -f`. |
| `styles.css` | Responsive styles for landing page and documentation layout. |
| `script.js` | Mobile navigation toggle, building-block category filtering, YAML tab switching, and copy-to-clipboard. |
| `assets/DaprDesigner.svg` | Brand logo used in the navigation bar. |
| `assets/icons/` | 49 SVG icons used across the Dapr Designer Sirius diagrams and building-block cards. |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages so all static assets are served as-is. |

---

## Local Preview

No build step is required. Serve the `main` branch directory with any static HTTP server, for example:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/index.html` in your browser.

---

## License & Credits

- Created by [RKVS Raman](https://github.com/rkvsraman).
- Icons sourced from [Flaticon](https://www.flaticon.com) (free for personal use).
- Eclipse Sirius, Eclipse Acceleo, and Dapr are trademarks of their respective foundations.
