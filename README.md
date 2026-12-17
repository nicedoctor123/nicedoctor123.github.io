# 🧑‍🚀 XIA, Jasper Kun Homepage

This is [XIA, Jasper Kun (夏琨)](https://github.com/nicedoctor123)'s personal homepage, published at **https://nicedoctor123.github.io**.

The layout and all interactions come from [w-r-s/w-r-s.github.io](https://github.com/w-r-s/w-r-s.github.io) — "If you like it💓, feel free to steal this template."

## Folder guide

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: profile, news, publications, education and experience, projects, service, footer |
| `images/my/kx-hd.jpeg` | Portrait (square). Replace with another square photo to change it — it is also reused for the small author avatars and the "Meet me" intro |
| `images/paper/` | Thumbnail shown next to each publication |
| `images/experience/` | University logos, "Meet me" backdrops, footer landscapes |
| `assets/cv/` | `Kun_Xia_CV.pdf` and `cv-page-1.png` — what the CV button opens |
| `stylesheet.css`, `assets/academic-glass.css`, `assets/academic-glass.js`, `assets/ascii-ocean.js` | Styling and behaviour of the page (taken from the template; only owner-specific lines were changed) |
| `assets/gs_data_shieldsio.json`, `assets/stars_data_shieldsio.json`, `assets/project_stars.json`, `assets/project_stars_badges/` | Numbers behind the citation and star badges |
| `assets/get_scholar_github.py` | Refreshes the JSON files above |
| `.github/workflows/python-app.yml` | Runs that script on a schedule and commits the result |

## Editing

- **Text, news, publications, experience** — edit `index.html`. Each publication is a `<tr data-tags="…">` row; the tag words must match the `data-tag` of the filter buttons above the table.
- **CV** — replace `assets/cv/Kun_Xia_CV.pdf`, render its pages as `cv-page-1.png`, `cv-page-2.png`, …, and set `cvPageCount` in the PDF-modal script to the number of pages.
- **Address** — the site address appears only in `index.html` (`og:url`, `og:image`, `twitter:image`, the two shields.io badge URLs, the "Destroy this website" link and the visitor badge). Search for `nicedoctor123.github.io` to change all of them at once. Everything else uses relative paths.
- **Badges** — the workflow refreshes GitHub stars daily and Google Scholar weekly (Mondays). Scholar updates are most reliable with a `SERPAPI_KEY` repository secret; without it the script falls back to direct access, and the last stored number is kept if that fails. GitHub turns scheduled workflows off after 60 days without repository activity — re-enable the workflow under **Actions**.

## Publishing

The site is plain static files. Create a repository named `<username>.github.io` on the `nicedoctor123` account (a user site is served from the repository root), push the contents of this folder to `main`, and GitHub Pages serves it automatically.
