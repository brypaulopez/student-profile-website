# Student Profile Website

A responsive personal profile website built with vanilla HTML5 and CSS3, supporting a Junior High School ICT – Computer Programming Second Term Final Performance Task.

Developed by **Bryan Paulo Lopez** as an educational side project supporting a student's performance task. This repository is an anonymized portfolio adaptation, with fictional personal details and original SVG placeholder illustrations. It does not contain the student's original submission or family photographs.

## Academic context and objectives

The project demonstrates semantic HTML, structured personal information, lists, tables, a family tree, CSS Grid and Flexbox, responsive layouts, and CSS interaction effects. It supports learning foundational web development and organizing a complete static website without frameworks or build tools. The original rubric was not supplied, so independent rubric compliance has not been verified.

## Features

- Sticky navigation with links to nine profile sections.
- Editorial hero with outlined typography and a profile-image hover effect.
- Personal information table, biography, hobbies, skills, and favorites.
- Family tree and wide family illustration.
- Career goals, motto, and a contact form layout.
- Desktop, tablet, and mobile CSS breakpoints at 1024px and 600px.
- Reduced-motion preference support.
- Local assets and system fonts; no runtime dependencies or tracking.

## Technology stack

HTML5, vanilla CSS3, CSS Grid, Flexbox, responsive web design, Git, GitHub, and GitHub Pages. No JavaScript framework, npm install, or build step is required.

## Design system

The existing black, white, and red editorial style is retained. Typography uses Arial, Helvetica, and sans-serif system fallbacks; Georgia is used for the decorative quotation mark. Layout uses a 1600px maximum container width, fluid headings, reusable cards, and responsive grids.

| Token | Color | Purpose |
| --- | --- | --- |
| `--black` | `#0a0a0a` | Main background |
| `--dark` | `#141414` | Secondary surfaces |
| `--card` | `#1a1a1a` | Cards |
| `--red` | `#ed3939` | Accent and featured sections |
| `--white` | `#ffffff` | Primary text |
| `--gray` | `#aaaaaa` | Secondary text |
| `--border` | `#303030` | Dividers and outlines |

## Project folder structure

```text
student-profile-website/
├── index.html
├── styles.css
├── assets/
│   ├── profile.svg
│   ├── father.svg
│   ├── mother.svg
│   ├── sibling.svg
│   └── family.svg
├── README.md
├── .gitignore
└── .nojekyll
```

## Local development

Open `index.html` directly in a modern browser. Keep the stylesheet and assets in their relative locations. Edit HTML and CSS, save, and refresh the browser. No internet access or dependencies are required.

Alternatively, from this directory, run `python3 -m http.server 8000` if Python is available, then visit `http://localhost:8000`.

All asset references are relative, making them suitable for a GitHub Pages repository subdirectory as well as direct file opening.

## Live demo

[View the live website](https://brypaulopez.github.io/student-profile-website/)

Deployed from the `main` branch, root directory, with HTTPS enforced. The live site, image loading, and section targets were verified on November 27, 2026 (Asia/Manila).

## Screenshots

Desktop and mobile layouts were visually inspected in the browser. Screenshot files are not included in this repository.

## Validation and known limitations

- Static checks passed for local image references, image alt text, unique IDs, and internal navigation targets in both original and public versions.
- Public privacy checks passed for removal of original identifiers and photographs.
- Live desktop (1280px) and mobile (390px) layouts were inspected with no horizontal page overflow. All six image instances loaded, all internal navigation targets resolved, and the family navigation link was tested.
- The contact form is a visual demonstration with a disabled button and no backend. It cannot send messages. The sample email uses the reserved `example.com` domain.
- SVG placeholders are illustrations, not photographs of real people.
- No automated accessibility certification or complete cross-browser audit has been performed. White text on the red accent may require further contrast review.
- The original private student package is intentionally excluded from this repository.

## Developer attribution

**Bryan Paulo Lopez** — developer of this educational side project supporting a Junior High School student's Second Term Final Performance Task for ICT – Computer Programming.

Sample profile content is fictional. No permission to publish the original student's personal data or family photographs is implied. No open-source license has been selected.
