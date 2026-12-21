# Khushal Narsaria · Engineering portfolio

[Visit the portfolio](https://khushal-narsaria.github.io/) · [Résumé](https://khushal-narsaria.github.io/resume.pdf) · [GitHub profile](https://github.com/Khushal-Narsaria)

Explore ten live project previews, then filter the project grid by discipline. Each project links to its source code and shows how the results were measured. Use **⌘ K** or **Ctrl K** for quick navigation.

[![Portfolio with live project carousel](docs/screenshot.png)](https://khushal-narsaria.github.io/)

## Interactive dashboards

| Dashboard | What to try |
|---|---|
| [Lead scoring](https://khushal-narsaria.github.io/lead-scoring.html) | Compare conversion rates and search the call list. |
| [Prospect research](https://khushal-narsaria.github.io/prospect-research.html) | Inspect an account brief alongside the extraction results. |
| [Revenue planning](https://khushal-narsaria.github.io/forecast.html) | Compare the six-month forecast with backtests. |
| [Manufacturing](https://khushal-narsaria.github.io/manufacturing.html) | Switch from downtime by cause to inspection priorities. |

These pages bundle snapshots of the public demo data. Their source repositories are linked from each report. Changes to those repositories do not automatically rebuild the snapshots.

## Site structure

- [data.js](data.js) holds the project list, experience and qualifications.
- [script.js](script.js) renders the carousel, project filters and search.
- [style.css](style.css) defines the responsive layout and color themes.
- [assets/projects](assets/projects) holds the desktop captures used by the carousel.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Pushing to `main` publishes the site through GitHub Pages.
