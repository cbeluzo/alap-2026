# Methodological Innovations in Predictive Modeling of Birth Outcomes Using Brazilian Vital Statistics Data (2012–2024)

Repository accompanying the paper:

**Beluzo CE, Alves LC. Methodological Innovations in Predictive Modeling of Birth Outcomes Using Brazilian Vital Statistics Data (2012–2024).**

This repository provides the original computational workflow used in the study, including data ingestion, longitudinal harmonization, predictive modeling and interpretability analyses based on Brazilian nationwide live birth microdata from the **Sistema de Informações sobre Nascidos Vivos (SINASC)**.

The analytical framework combines demographic interpretation, reproducible workflows and machine learning methods for large-scale population analyses using administrative records :contentReference[oaicite:0]{index=0}.

---

# Overview

The project investigates adverse neonatal outcomes using nationwide Brazilian vital statistics.

Analytical database:

- ~67.8 million live births

- Brazil

- 2012–2024

- 27 harmonized variables

Investigated outcomes:

1. Prematurity

2. Low Birth Weight

3. Combined Adverse Outcome

Models:

- Logistic Regression (LR)

- XGBoost

Interpretability:

- SHAP (SHapley Additive exPlanations)

---

# Repository Structure

```text
repository/

│
├── Supplementary_Appendix_A_SINASC_original.ipynb
│
├── figures/
│   ├── maternal_age_distribution_comparison.pdf
│   ├── consultas_area_prop_2012_2023.pdf
│   ├── pipeline_sinasc.pdf
│   ├── risco_prematuridade_shap_bar.pdf
│   ├── risco_baixo_peso_shap_bar.pdf
│   └── risco_ambos_shap_beeswarm.pdf
│
├── outputs/
│   ├── metrics/
│   ├── shap/
│   └── models/
│
├── article/
│   └── ALAP_2026_Final.pdf
│
└── README.md
```

Main workflow:

```text
Supplementary_Appendix_A_SINASC_original.ipynb
```

---

# Analytical Workflow

The notebook implements the complete analytical pipeline:

```text
SINASC raw files (2012–2024)
            ↓

Annual ingestion
            ↓

Longitudinal harmonization
            ↓

Quality assessment
            ↓

Feature engineering
            ↓

Leakage prevention
            ↓

Predictive modeling
(LR + XGBoost)
            ↓

Cross-validation
            ↓

Minority-class evaluation
            ↓

SHAP interpretation
```

The workflow integrates ingestion, harmonization, quality assessment, predictive modeling and interpretability analyses :contentReference[oaicite:1]{index=1}.

---

# Data Source

Original microdata:

**Sistema de Informações sobre Nascidos Vivos (SINASC)**

Brazilian Ministry of Health Open Data Platform:

https://dadosabertos.saude.gov.br/dataset/sistema-de-informacao-sobre-nascidos-vivos-sinasc

The repository **does not redistribute raw microdata**.

Users must download original files directly from the Ministry of Health portal.

---

# Demographic Context

The workflow includes contextual demographic analyses before predictive modeling:

- maternal age distribution;

- fertility postponement patterns;

- prenatal care utilization;

- temporal changes in maternal healthcare access.

These dimensions support demographic interpretation of predictive results :contentReference[oaicite:2]{index=2}.

---

# Leakage Prevention

The analytical framework adopts a strictly leakage-free predictor space.

Excluded predictors:

```text
GESTACAO
PESO
```

Outcome definitions:

```python
prematurity =
gestational_age < 37

low_birth_weight =
birth_weight < 2500

combined =
prematurity &
low_birth_weight
```

These variables were used exclusively for target construction.

---

# Implemented Analyses

## Longitudinal Harmonization

- annual ingestion

- category harmonization

- variable standardization

- missing-value treatment

- completeness checks

- DuckDB analytical repository

---

## Predictive Modeling

Models:

- Logistic Regression

- XGBoost

Validation:

- Stratified 5-fold cross-validation

Metrics:

Global:

- ROC-AUC

- Macro-F1

- Weighted-F1

Minority-class:

- Precision

- Recall

- F1-risk

---

## Interpretability

Implemented outputs:

- SHAP bar plots

- SHAP beeswarm plots

- demographic interpretation

- sensitivity analyses

---

# Environment

Main stack:

- Python

- DuckDB

- Pandas

- NumPy

- Scikit-learn

- XGBoost

- SHAP

- Matplotlib

- Jupyter

---

# Execution

Create environment:

```bash
python -m venv venv
```

Activate:

Linux / macOS:

```bash
source venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
```

Open:

```bash
jupyter notebook
```

Run:

```text
Supplementary_Appendix_A_SINASC_original.ipynb
```

---

# Reproducibility

The workflow was designed as a reproducible analytical framework integrating:

- demographic interpretation

- longitudinal harmonization

- quality assessment

- predictive modeling

- explainable AI

using exclusively open-source tools.

---

# Citation

If using this repository:

```bibtex
@misc{Beluzo2026SINASC,

author={
Carlos Eduardo Beluzo and
Luciana Correia Alves
},

title={
Methodological Innovations in Predictive Modeling of Birth Outcomes Using Brazilian Vital Statistics Data (2012–2024)
},

year={2026},

note={GitHub repository}

}
```

---

# Authors

## Carlos Eduardo Beluzo

Instituto Federal de São Paulo (IFSP)

University of Campinas (UNICAMP)

ORCID:

https://orcid.org/0000-0003-1760-5121

Lattes:

http://lattes.cnpq.br/0351306309236913

LinkedIn:

https://linkedin.com/in/cbeluzo

---

## Luciana Correia Alves

University of Campinas (UNICAMP)

---

# Related Publication

Beluzo CE, Alves LC.

Methodological Innovations in Predictive Modeling of Birth Outcomes Using Brazilian Vital Statistics Data (2012–2024).

ALAP 2026.

---

# License

Academic and research use.

Please cite the associated publication when reusing code or analytical procedures.
