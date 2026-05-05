# uOttawa Legal Tech Lab Website

This repository contains the umbrella website for the uOttawa Legal Tech Lab.

The site is built with [Quarto](https://quarto.org/) and is intended to be published with GitHub Pages.

## Local Preview

Install Quarto, then run:

```sh
quarto preview
```

## What To Customize

Start with these files:

- `_quarto.yml`: lab name, GitHub links, site URL, navigation, footer
- `index.qmd`: home page copy and featured projects
- `about.qmd`: lab description, people, affiliation, contact
- `projects/index.qmd`: project listing page
- `projects/*.qmd`: one page per project
- `styles.scss`: colors, typography, spacing

## Render

```sh
quarto render
```

The rendered site is written to `docs/`, which can be published by GitHub Pages from the `main` branch.

## Project Pattern

Each project should usually have:

- a page under `projects/`,
- a live output, such as a Shiny app or static report,
- a GitHub repository with source code.

Example:

```text
Umbrella page:
https://walschner.github.io/uottawa-legal-tech-lab.github.io/projects/decoding-supreme-court-canada.html

Live dashboard:
https://app.powerbi.com/

Code:
https://github.com/WAlschner/uottawa-legal-tech-lab.github.io
```

## GitHub Pages Setup

After rendering the site:

1. Push this repository to GitHub.
2. Go to repository settings.
3. Open Pages.
4. Set the source to `Deploy from a branch`.
5. Choose `main` and `/docs`.

GitHub Pages will publish the rendered site.

For this repository, the expected GitHub Pages URL is:

```text
https://walschner.github.io/uottawa-legal-tech-lab.github.io/
```

## License

Website code is licensed under the MIT License. Text, images, logos, and project documentation are copyright their respective owners unless otherwise noted.
