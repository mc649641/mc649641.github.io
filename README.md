# mc649641.github.io

Data science portfolio of **Peng Longrui (MC649641)**, master's student at the University of Macau.

Live site: <https://mc649641.github.io>

## What is here

A single static page, no build step, no dependencies. `index.html` carries its own CSS and one small script for the light/dark toggle and the scroll reveal. `.nojekyll` stops GitHub Pages from running the file through Jekyll, so the folder is served exactly as committed.

```
index.html      the whole site
assets/         hero artwork and the figures used in the project cards
.nojekyll       serve files as-is
```

## The projects it shows

| Card | Project | Repository |
|---|---|---|
| 01 | What actually moves a house price — linear, polynomial and Ridge models on 21,613 King County sales, with the in-sample and held-out R² reported separately | [cisc7204-assignment-01](https://github.com/mc649641/cisc7204-assignment-01) |
| 02 | Which chart can be defended — thirteen visualisation notebooks across Matplotlib, Seaborn, Folium and geoplotlib | [cisc7204-assignment-02](https://github.com/mc649641/cisc7204-assignment-02) |
| 03 | Race and shelter access across California — logistic modelling of sheltered vs. unsheltered counts from HUD PIT and HIC data | [CISC7204-ClassL-Team03-FinalProject](https://github.com/hummingetmoremoney/CISC7204-ClassL-Team03-FinalProject) |

Each card states the research question, one concrete finding with its number, at least one limitation, a link to the repository, and a status.

## Editing it

Text and figures live directly in `index.html`. The three project cards sit inside `<div class="projects">`; each card is an `<article class="project">` block. To swap a figure, replace the file in `assets/` and update the `src` and `alt` text together.

## Publishing

Push to `main`. Under **Settings → Pages**, set the source to *Deploy from a branch*, branch `main`, folder `/ (root)`. The site is live at `https://mc649641.github.io` within a minute or two.

## Local preview

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Credits

Page structure adapted from the CISC7204 sample portfolio. Hero artwork supplied with that sample. Figures are my own outputs from the two repositories above.
