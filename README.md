# FLASH-CBF-RRT project website

A buildless, responsive research website inspired by https://existentialrobotics.org/bubblecbf/.

## Preview

From this repository, run `python3 -m http.server 8000`, then open http://localhost:8000.
No package installation or build step is needed. Opening `index.html` directly also works; clipboard support depends on the browser.

## Publish with GitHub Pages

Push the files, then in the repository's **Settings → Pages**, choose **Deploy from a branch**, your branch, and **/ (root)**. All asset URLs are relative and support the repository subpath. `.nojekyll` disables Jekyll processing. 

## Content and assets

- `index.html`: author information, paper summary, results, and BibTeX coming-soon notice.
- `style.css`: responsive academic layout.
- `script.js`: accessible method tabs and reduced-motion handling.
- `assets/documents/`: supplied paper and presentation, retained locally and excluded from Git.
- `assets/videos/`: original embedded slide videos and H.264 conversions of slide GIFs.
- `assets/images/`: slide-derived video posters.

The paper `icra_cbf_sdf-1.pdf` is the source of all quantitative results (Tables I and II). Videos and horizon illustrations are extracted from `FLASH-CBF-RRT_Presentation.pptx`. arXiv and code are labeled coming soon; the available implementation repository is private. BibTeX is marked coming soon. Update the citation and code link when those are public.

The page uses an optional Google Fonts stylesheet, with local system font fallbacks. No analytics, frameworks, or third-party scripts.
