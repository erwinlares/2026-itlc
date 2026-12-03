---
purl: false
---

# Automate the Tedium, Not the Thinking

Slides and materials for a talk given at ITLC 2026.

- **Speaker:** Erwin Lares, Research Cyberinfrastructure (RCI),
  Division of Information Technology, UW-Madison
- **Date:** 2026-12-07, 1:45 to 2:45 PM CST
- **Format:** hybrid, Quad B+D, HSLC (room 3110) and online
- **Repository:** <https://github.com/erwinlares/2026-itlc>

## What this talk is about

Most researchers learn about reproducibility the hard way. A project
works on their laptop, then breaks when someone else runs it. Or, six
months later, they can't remember what their own script did.

Usually the analysis is fine. What breaks is the structure around it:
the tedious setup work that is easy to skip and costly to have
skipped.

The talk walks through three common friction points in a project's
life:

1. **Project structure:** setting up folders by hand versus letting
   one function do it and write the rules down.
2. **Execution context:** scripts that only work when run one way
   versus code that detects where it is running.
3. **Saving outputs:** files saved with no record versus clean file
   names and a record of every save.

For each one, the slides show the way most of us do it by hand, then
how [toolero](https://github.com/erwinlares/toolero), an R package I
maintain, automates that piece of tedium. Each section ends with a
lesson that applies to any language.

You don't need to know R to follow the talk.

## Just want to read the slides?

You don't need Quarto or R. Download the PDF version of the slides:

**[`reports/automate-the-tedium.pdf`](reports/automate-the-tedium.pdf)**

On GitHub, open the file and use the download button in the top-right
corner of the file view.

## What's in this repository

| Path | What it is |
|---|---|
| `reports/automate-the-tedium.pdf` | The slides as a PDF |
| `reports/automate-the-tedium.qmd` | The source of the slides (a Quarto reveal.js presentation) |
| `assets/uw-theme.scss` | The UW-Madison theme for the slides |
| `_toolero.yml` | The project's folder layout, written by toolero |
| `renv.lock` | The R package versions used to build the slides |

## Building the slides yourself

You only need this section if you want to change the slides or render
them from source.

### What you need

- [Quarto](https://quarto.org) 1.4 or newer
- R 4.2 or newer
- Google Chrome. Quarto uses it to turn the diagrams into images
  while rendering.
- An internet connection the first time you render, to download the
  slide fonts (Red Hat Display, Red Hat Text and Red Hat Mono)

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/erwinlares/2026-itlc.git
   cd 2026-itlc
   ```

2. Open R in the project folder and install the recorded package
   versions:

   ```r
   install.packages("renv")
   renv::restore()
   ```

3. Render the slides:

   ```bash
   quarto render reports/automate-the-tedium.qmd
   ```

   The result is a single `.html` file next to the source. It
   contains everything it needs, so you can share it on its own.

### Making a new PDF

1. Open the rendered `.html` file in Chrome.
2. Press `E` to switch to print view.
3. Print the page and choose **Save as PDF**.

## About toolero

toolero is an R package for research projects that are easier to come
back to, share, and rerun.

- Install from CRAN: `install.packages("toolero")`
- Install the development version: `pak::pak("erwinlares/toolero")`
- Source and issues: <https://github.com/erwinlares/toolero>

Some of the functions shown in the talk may only be in the
development version.

## Citation

If you refer to this talk, please cite it as:

> Lares, Erwin. 2026. "Automate the Tedium, Not the Thinking."
> Presented at ITLC 2026, University of Wisconsin-Madison, December 7.
> <https://github.com/erwinlares/2026-itlc>

## License

The slides, text and diagrams are shared under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You may reuse and adapt them, including in your own talks, as long as you give credit.

The code in this repository, including the code shown on the slides, is shared under the [MIT License](LICENSE-CODE.md), the same license as [toolero](https://github.com/erwinlares/toolero).

## Contact

Erwin Lares, Research Cyberinfrastructure, DoIT, UW-Madison\
<erwin.lares@wisc.edu>\
ORCID: [0000-0002-3284-828X](https://orcid.org/0000-0002-3284-828X)

Questions, corrections, and ideas are welcome by email or as a GitHub issue.

## Version

- 2026-12-07: version presented at ITLC 2026
