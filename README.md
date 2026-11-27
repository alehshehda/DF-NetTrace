# Network-Based Attribution of an Anonymous Online Post Author

[![View PDF](https://img.shields.io/badge/View-PDF-blue?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://alehshehda.github.io/DF-NetTrace/DF-NetTrace.pdf)
[![Download PDF](https://img.shields.io/badge/Download-PDF-success?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alehshehda/DF-NetTrace/releases/download/latest/DF-NetTrace.pdf)

Forensic report for the **Digital Forensics** course (*Informatyka Śledcza*) at Wrocław University of Science and Technology, Faculty of Information and Communication Technology (Cybersecurity).

## Author

- Aleh Shehda (272277)

**Supervisor:** dr inż. Robert Czechowski

## Repository Structure

```text
main.tex                              main LaTeX document file
.github/
  workflows/
    compile.yml                       automated PDF build and release workflow
config/
  metadata.tex                        document metadata and optional section toggles
  theme-pwr.tex                       WUST visual theme and colors
preamble/                             packages, page styles, macros, TikZ, and table settings
frontmatter/
  titlepage.tex                       title page layout
chapters/
  1_wprowadzenie.tex                  Case context, inquiry, and legal framework (PL / EU)
  2_sciezka_komunikacji.tex           Mobile communication chain, IPv4/CGNAT, IPv6, and proxy/CDN
  3_pozyskiwanie_danych.tex           Required evidence, Plan B, MVNO/roaming, and retention
  4_praktyka_i_utrudnienia.tex        Operational barriers, evasive practices, and attribution limits
  5_podsumowanie.tex                  Court evidence-request checklist and final conclusions
bib/
  references.bib                      BibTeX bibliography database
  plabbrv-fixed.bst                   Polish bibliography style
images/
  sciezka_komunikacji.tex             TikZ network path diagram (UE to web server)
  korelacja_sledcza.tex               TikZ forensic correlation sequence diagram
  icons/                              Affinity square_gray vector PDF icons
logos/                                university logos
```

## Build

The document is automatically compiled to `DF-NetTrace.pdf` and published to GitHub Releases and GitHub Pages via the GitHub Actions CI/CD workflow (`.github/workflows/compile.yml`) on every push to `main`.
