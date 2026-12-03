# Roof Installations Ltd — Premium Homepage Concept (Demo)

A custom, mobile-first, GitHub Pages–ready homepage concept for
[Roof Installations Ltd](https://roofinstallationsltd.co.uk/), UK specialists in
domestic, residential, commercial and industrial flat roofing (est. 2013).

This is a **design concept / demonstration** homepage. It is marked `noindex` so it
never competes with the live company website in search results.

## Stack

- HTML5 + CSS3 + vanilla JavaScript — no frameworks, no build step, no backend.
- Self-hosted WOFF2 fonts: **Oswald** (display) + **Manrope** (body).
- Custom inline/SVG sprite iconography (`assets/icons/sprite.svg`) — no emoji.
- Original site imagery, re-processed to WebP; original logo retained with its
  background removed (geometry untouched).

## Brand extraction (from the original site)

| Token   | Value     | Source                                  |
|---------|-----------|-----------------------------------------|
| Navy    | `#283444` | sampled from original logo panel        |
| Navy 2  | `#394555` | sampled from original logo panel        |
| Gold    | `#B8955D` | sampled from logo rule                  |
| White   | `#F9FBFC` | sampled from logo wordmark              |
| Paper   | `#F4F2EC` | neutral tint for light sections         |

## Structure

```
website-demo/
├── index.html
├── assets/
│   ├── docs/    carbon-reduction-plan-2023.pdf (original document)
│   ├── fonts/   self-hosted Oswald + Manrope woff2
│   ├── icons/   sprite.svg (custom stroke icon set)
│   ├── images/  original site photography (WebP) + accreditation logos
│   └── logo/    logo-transparent.png (bg removed), favicon set, original logo
├── css/style.css
├── js/script.js
├── .nojekyll
└── README.md
```

## Sections

Utility bar → sticky header → hero (Primark Birmingham) → accreditation trust bar
(Constructionline Gold, RoSPA, TrustMark, Safe2Torch, MHFA, NFRC) → about →
six roof systems → why us → six featured projects → process → FAQ → contact CTA → footer.
Mobile adds a full-screen menu and a floating call button.

## Contact details used (all genuine, from the original site)

- info@roofinstallationsltd.co.uk
- 07983 174 809 (contact page / LRWA listing) and 07813 807539 (homepage)

## Local preview

Any static server works, e.g. `python3 -m http.server` from this folder.
On GitHub Pages the site loads from `index.html` with fully relative paths.
