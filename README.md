# U.S. Workplace Retaliation, Final Paycheck & HR Compliance Open Dataset

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25404480.svg)](https://doi.org/10.5281/zenodo.25404480)
[![Kaggle DOI](https://img.shields.io/badge/Kaggle_DOI-10.34740%2Fkaggle%2Fdsv%2F24525701-20BEFF.svg)](https://doi.org/10.34740/kaggle/dsv/24525701)
[![Hugging Face DOI](https://img.shields.io/badge/HF_DOI-10.57967%2Fhf%2F12573-FFD21E.svg)](https://doi.org/10.57967/hf/12573)
[![Figshare DOI](https://img.shields.io/badge/Figshare_DOI-10.6084%2Fm9.figshare.35438821-E62E6B.svg)](https://doi.org/10.6084/m9.figshare.35438821)
[![Internet Archive](https://img.shields.io/badge/Internet_Archive-Preserved-333333.svg)](https://archive.org/details/us-workplace-retaliation-statutes)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Version](https://img.shields.io/badge/Version-v1.0.0%20(2026%E2%80%932027)-indigo.svg)](https://retaliationcheck.com)

An open, structured, machine-readable dataset of **U.S. employment retaliation statutes, 50-state + D.C. final paycheck and PTO payout laws, landmark federal verdicts, and an HR wording risk-classification benchmark (146 risky-vs-compliant manager dialogue pairs)**.

Curated and maintained by the research team at **[RetaliationCheck](https://retaliationcheck.com)** (DragonVerse Media Inc.) to support HR compliance research, legal NLP benchmarking, and employer risk prevention.

> **Disclaimer:** This dataset is provided strictly for educational, compliance-research, and NLP benchmarking purposes. It does not constitute formal legal advice. Always consult qualified employment counsel for jurisdiction-specific disputes.

---

## Dataset Contents (`data/`)

| File | Format | Records | Description |
| :--- | :--- | ---: | :--- |
| `data/us_50_state_final_paycheck_pto.csv` | CSV | 51 | All 50 U.S. states + District of Columbia final wage deadlines (involuntary discharge vs. resignation), PTO/vacation payout mandates, and statutory waiting-time penalties. |
| `data/federal_retaliation_statutes_caps.csv` | CSV | 12 | Major federal anti-retaliation & leave statutes (Title VII, ADA, FMLA, PWFA, ADEA/OWBPA, FLSA, NLRA § 7, OSHA § 11(c), SOX, WARN Act, § 1981, plus CA FEHA benchmark) with agency deadlines, statutory damages caps, and 2× liquidated damages rules. |
| `data/federal_retaliation_verdicts.csv` | CSV | 14 | Structured summary of landmark federal retaliation, FMLA interference, ADA accommodation, and WARN Act verdicts/consent decrees. |
| `data/hr_retaliation_risk_phrases_benchmark.jsonl` | JSONL | 146 | Paired HR compliance NLP dataset: high-risk manager wording vs. legally defensible rewrite, statutory risk rationale, and category labels (`FMLA_LEAVE`, `ADA_ACCOMMODATION`, `EEOC_DISCRIMINATION`, `WAGE_HOUR`, `SAFETY_OSHA`, etc.). |

---

## Interactive Companion Calculators & Verification Tools

Every row in this dataset maps directly to live, free interactive compliance calculators and legal guides maintained at **[retaliationcheck.com](https://retaliationcheck.com)**:

- **Retaliation Settlement & Damages Model:** [https://retaliationcheck.com/tools/retaliation-settlement-calculator](https://retaliationcheck.com/tools/retaliation-settlement-calculator)
- **Employment Back Pay Calculator (Salary, FLSA 2× Overtime & EEOC):** [https://retaliationcheck.com/tools/back-pay-calculator](https://retaliationcheck.com/tools/back-pay-calculator)
- **50-State Final Paycheck & PTO Payout Calculator:** [https://retaliationcheck.com/tools/final-paycheck-calculator](https://retaliationcheck.com/tools/final-paycheck-calculator)
- **California Waiting Time Penalty Calculator (Lab. Code § 203):** [https://retaliationcheck.com/tools/california-waiting-time-penalty-calculator](https://retaliationcheck.com/tools/california-waiting-time-penalty-calculator)
- **12-Week FMLA & 1,250-Hour Eligibility Calculator:** [https://retaliationcheck.com/tools/fmla-hours-calculator](https://retaliationcheck.com/tools/fmla-hours-calculator)
- **Free HR Write-Up Forms & Templates Hub:** [https://retaliationcheck.com/templates](https://retaliationcheck.com/templates)
- **Federal Retaliation Verdicts Archive:** [https://retaliationcheck.com/cases](https://retaliationcheck.com/cases)

---

## Quick Start (Python)

```python
import pandas as pd

states = pd.read_csv("data/us_50_state_final_paycheck_pto.csv")
print(states[states["pto_payout_policy"] == "mandatory"][["state_code", "state_name", "governing_statute"]])

benchmark = pd.read_json("data/hr_retaliation_risk_phrases_benchmark.jsonl", lines=True)
print(benchmark["category"].value_counts())
```

---

## License & Attribution

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share, adapt, and use it for academic, commercial, or NLP benchmarking purposes provided you include attribution to **RetaliationCheck (https://retaliationcheck.com)**.

## Citation

If you use this dataset in research, legal-tech benchmarks, or HR compliance analysis, please cite:

```bibtex
@dataset{retaliationcheck_us_workplace_statutes_v1,
  author       = {{RetaliationCheck Research Team}},
  title        = {{U.S. Workplace Retaliation, Final Paycheck, and HR Compliance Open Dataset (v1.0.0, 2026--2027 Edition)}},
  year         = {2026},
  publisher    = {Zenodo / RetaliationCheck (DragonVerse Media Inc.)},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25404480},
  url          = {https://doi.org/10.5281/zenodo.25404480}
}
```
