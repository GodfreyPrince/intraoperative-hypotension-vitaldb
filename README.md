# Can deep learning predict intraoperative hypotension better than a simple trend line? A locked evaluation across 1,009,264 decisions and a 600-surgery 100 Hz waveform + drug-infusion frontier in VitalDB

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25845751.svg)](https://doi.org/10.5281/zenodo.25845751)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--0746--7947-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0746-7947)
[![License: MIT](https://img.shields.io/badge/Code-MIT-blue.svg)](LICENSE)
[![Preprint: CC-BY-4.0](https://img.shields.io/badge/Preprint-CC--BY--4.0-lightgrey.svg)](https://zenodo.org/records/25845751)

**Author:** Godfrey Prince (Independent Researcher · [ORCID: 0009-0000-0746-7947](https://orcid.org/0009-0000-0746-7947))  
**Preprint (Zenodo):** [10.5281/zenodo.25845751](https://zenodo.org/records/25845751)  
**Release Date:** 2026-12-31 · **Version:** 1.0.0

## Abstract

A locked evaluation of intraoperative hypotension prediction across 3,683 adult VitalDB surgeries, 1,009,264 eligible 30-second decisions and 8,410.5 monitored hours, with an exploratory 600-surgery 100 Hz arterial waveform and drug-infusion frontier cohort. The primary endpoint was met: at 5 minutes, a 1D ResNet achieved average precision 0.290 versus 0.233 for a trend logistic regression using identical arterial pressure information and 0.216 for current MAP (paired difference +0.0568, 95% CI +0.0376 to +0.0767). A clinical reality check followed: under chronological 5-minute cooldown alarm replay, no model reached 80% actionable sensitivity, and the 1D ResNet triggered 10.16 versus 7.19 false alarms per hour for current MAP at about 74% sensitivity. The release includes the manuscript, 300 DPI figures, verified evaluation JSONs, reproducible source code, and the locked protocol review.

## Keywords

`intraoperative hypotension`, `VitalDB`, `arterial blood pressure`, `alarm burden`, `clinical alarm replay`, `100 Hz waveform`, `drug infusion`, `clinical AI`, `reproducibility`

## Preprint & Artifacts

- **Full Manuscript PDF:** Available on Zenodo at [https://zenodo.org/records/25845751](https://zenodo.org/records/25845751)
- **Code Repository:** [https://github.com/GodfreyPrince/intraoperative-hypotension-vitaldb](https://github.com/GodfreyPrince/intraoperative-hypotension-vitaldb)

> Note: Code and reproducibility scripts in this repository are being staged alongside the Zenodo preprint release. Third-party clinical datasets and model weights are not redistributed.

## Citation

```bibtex
@article{prince_2026_25845751,
  author  = {Prince, Godfrey},
  title   = {Can deep learning predict intraoperative hypotension better than a simple trend line? A locked evaluation across 1,009,264 decisions and a 600-surgery 100 Hz waveform + drug-infusion frontier in VitalDB},
  year    = {2026},
  month   = {12},
  publisher = {Zenodo},
  doi     = {10.5281/zenodo.25845751},
  url     = {https://doi.org/10.5281/zenodo.25845751},
  keywords = {intraoperative hypotension, VitalDB, arterial blood pressure, alarm burden, clinical alarm replay, 100 Hz waveform, drug infusion, clinical AI, reproducibility},
  note    = {Preprint}
}
```

## License

- **Code:** [MIT License](LICENSE)
- **Manuscript & Figures:** Creative Commons Attribution 4.0 International (CC-BY-4.0)
