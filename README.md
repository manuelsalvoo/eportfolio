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
- `assets/`: place the two CV PDFs here:
  - `Manuel_Salvo_CV_EN.pdf`
  - `Manuel_Salvo_CV_IT.pdf`

The Download CV button automatically selects the PDF matching the currently selected language. The PDFs were not included among the supplied files, so add the two files above before publishing.

## Content notes
- The default theme is the warm bone/brown palette; navy and white remain selectable.
- Career forecast includes the two UK study programmes, the one-month Ri.Fra internship, the planned Paris-Saclay Erasmus and September 2029 graduation.
- Text and cards use scroll-triggered entrance animations, with reduced-motion preferences respected.
- No telephone number is displayed.
