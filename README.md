# Manuel Salvo — e-portfolio

Static bilingual portfolio (English / Italiano), built with HTML, CSS, JavaScript and JSON. No build step is required.

## Run locally
Because the site loads JSON files with `fetch()`, serve this folder through a local web server rather than opening `index.html` directly.

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Structure
- `index.html`: layout, styles, interactions and language/theme controls.
- `data/`: bilingual content (profile, projects, experience, education, skills, milestones, goals and sports).
- `assets/signature.png`: transparent, cropped signature used in the top navigation.
- `assets/`: add the two CV PDFs here:
  - `Manuel_Salvo_CV_EN.pdf`
  - `Manuel_Salvo_CV_IT.pdf`

The Download CV button automatically selects the PDF matching the currently selected language. The PDFs were not included among the supplied files, so add the two files above before publishing.

## Content notes
- Career forecast dates reflect the supplied corrections: Edinburgh (2022), University of Sussex/Brighton (2023), diploma (30 June 2025), IADT start (11 September 2025), Bingo Bash (October–December 2026), ForTraders tournament (December 2026), planned banking internships (Summer 2027), and expected graduation (September 2029).
- The ForTraders description distinguishes simulated results from live-account performance and describes the liquidity / Level II / Bookmap approach.
- The default theme is the warm bone/brown palette; navy and white remain selectable.
- Scroll-triggered entrance animations alternate direction and respect reduced-motion preferences.
- No telephone number is displayed.
