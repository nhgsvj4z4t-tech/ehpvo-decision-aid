# EHPVO decision aid: a web-based tool for the surgical treatment of extrahepatic portal vein obstruction in children

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25081874.svg)](https://doi.org/10.5281/zenodo.25081874)

A web-based decision aid for the surgical treatment of extrahepatic portal vein obstruction (EHPVO) in children.

**Version 1.0 (11 December 2026)** — the version evaluated in the registered pilot study.

## What it does

1. **Selection algorithm.** The clinician enters age, weight, bleeding history, wedged hepatic venous portography (WHVP) findings and venous anatomy. The tool applies the institutional cascade of the National Children's Medical Center, Tashkent:
   - **Meso-Rex bypass** if the left portal vein is visualised on WHVP, the Rex recessus is ≥3 mm and the superior mesenteric vein is suitable;
   - otherwise a **distal splenorenal (Warren) shunt** if the splenic and left renal veins are suitable and there was no splenectomy;
   - otherwise the **Sugiura procedure**.

   It shows the recommended operation, the fallback option and warnings for missing data. The Rex threshold is editable.
2. **Evidence display.** Rebleeding, shunt or bypass dysfunction and reintervention after meso-Rex bypass versus portosystemic shunts, shown as icon arrays of 100 children with 95% confidence intervals and GRADE certainty, from the authors' meta-analysis (17 cohorts, 681 children; PROSPERO CRD420261555479).
3. **Parent summary.** A plain-language text for families, with a copy button.

## How to use

Open `index.html` in any modern browser. No installation, server or internet connection is needed. Entered values are kept only in the user's own browser.

Online version: https://nhgsvj4z4t-tech.github.io/ehpvo-decision-aid/

## Code DOI

Version 1.0.0: https://doi.org/10.5281/zenodo.25081874

## Study protocol

- OSF Registries: https://doi.org/10.17605/OSF.IO/H2KZM
- Full protocol: https://doi.org/10.5281/zenodo.25079363

## Disclaimer

This is a research prototype. The thresholds and algorithm reflect the practice of a single centre and are being evaluated in a pilot study. The tool does not replace the judgement of a multidisciplinary team.

## Authors

- Konstantin Semash — ORCID [0000-0001-5830-5235](https://orcid.org/0000-0001-5830-5235)
- Timur Dzhanbekov — ORCID [0000-0002-8857-947X](https://orcid.org/0000-0002-8857-947X)

Department of Minimally Invasive Surgery and Transplantation, National Children's Medical Center, Tashkent, Uzbekistan.

## How to cite

See `CITATION.cff`, or use the "Cite this repository" button on GitHub.

## License

MIT — see `LICENSE`.
