# Typst CV Template

A clean CV template built with [Typst](https://typst.app/).

<img src="docs/preview.png" alt="First page of the sample CV: header with contact icons, numbered section heading and three job entries" width="600">

<sub>Sample data. Full version: [cv-showcase.pdf](cv-showcase.pdf)</sub>

## Features

- Two-column entries: dates and location on the left, details on the right
- Automatically numbered section headings
- Contact line with Font Awesome icons
- Skills as a full-width list or grouped by category
- Colors, fonts and spacing in one `defaultTheme` dictionary

## Usage

Install [Typst](https://github.com/typst/typst) and the fonts [IBM Plex Sans](https://github.com/IBM/plex) and [Font Awesome Free](https://fontawesome.com/download) (desktop version), then:

```bash
git clone https://github.com/mathiswi/typst-resume.git
cd typst-resume
typst watch cv-showcase.typ
```

Edit `cv-showcase.typ`, or copy it to `cv-personal.typ`, which is ignored by git. Layout and styling live in `template.typ`.

A GitHub Actions workflow compiles the sample CV when a `.typ` file changes and uploads the PDF as an artifact.
