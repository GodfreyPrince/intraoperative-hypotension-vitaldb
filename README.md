# Can deep learning predict intraoperative hypotension better than a simple trend line? A locked evaluation across 1,009,264 decisions and a 600-surgery 100 Hz waveform + drug-infusion frontier in VitalDB

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25845751.svg)](https://doi.org/10.5281/zenodo.25845751)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Author:** Dr. Godfrey Prince  
**Affiliation:** Department of AI & Analytics, Apollo Hospitals, Chennai, Tamil Nadu 600008, India  
**ORCID:** [0009-0000-0746-7947](https://orcid.org/0009-0000-0746-7947)  
**Preprint (Zenodo):** [10.5281/zenodo.25845751](https://doi.org/10.5281/zenodo.25845751)  
**Contact:** drgodfreyprince_a@apollohospitals.com

## Abstract

A locked evaluation of intraoperative hypotension prediction across 3,683 adult VitalDB surgeries, 1,009,264 eligible 30-second decisions and 8,410.5 monitored hours, with an exploratory 600-surgery 100 Hz arterial waveform and drug-infusion frontier cohort. The primary endpoint was met: at 5 minutes, a 1D ResNet achieved average precision 0.290 versus 0.233 for a trend logistic regression using identical arterial pressure information and 0.216 for current MAP (paired difference +0.0568, 95% CI +0.0376 to +0.0767). A clinical reality check followed: under chronological 5-minute cooldown alarm replay, no model reached 80% actionable sensitivity, and the 1D ResNet triggered 10.16 versus 7.19 false alarms per hour for current MAP at about 74% sensitivity. The release includes the manuscript, 300 DPI figures, verified evaluation JSONs, reproducible source code, and the locked protocol review.

## Included Release Artifacts

| File | Size |
| --- | ---: |
| `CITATION.cff` | 1,823 B |
| `LICENSE` | 1,071 B |
| `README.md` | 3,333 B |
| `eval_results.json` | 2,990,150 B |
| `fig4_waveform_frontier_and_drugs.png` | 1,160,452 B |
| `p3_hypotension_dashboard.html` | 184,742 B |
| `paper.pdf` | 845,583 B |
| `project_03_hypotension.md` | 68,827 B |
| `wave_cohort_flow.json` | 23,253 B |
| `waveform_eval.json` | 1,085,978 B |

## Citation

See [`CITATION.cff`](CITATION.cff) or cite the Zenodo preprint:

> Prince, G. (2026). *Can deep learning predict intraoperative hypotension better than a simple trend line? A locked evaluation across 1,009,264 decisions and a 600-surgery 100 Hz waveform + drug-infusion frontier in VitalDB*. Zenodo. https://doi.org/10.5281/zenodo.25845751

## License

Code and repository release metadata are released under the [MIT License](LICENSE). The preprint manuscript (`paper.pdf`) follows the terms on Zenodo ([https://doi.org/10.5281/zenodo.25845751](https://doi.org/10.5281/zenodo.25845751)).
