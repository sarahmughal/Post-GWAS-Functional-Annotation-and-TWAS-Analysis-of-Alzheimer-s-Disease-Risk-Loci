# 🧬 From GWAS to TWAS: Functional Annotation and Gene-Level Modeling in Alzheimer’s Disease

## 📖 Overview

This project integrates post-GWAS functional annotation and transcriptome-wide association analysis (TWAS) to investigate biological mechanisms underlying Alzheimer’s disease risk loci.

- **Part 1:** Prioritization of candidate causal variants using HaploReg functional annotations (LD structure, regulatory marks, motif disruption, and eQTL evidence).
- **Part 2:** Implementation of an Elastic Net–based TWAS in Python to predict gene expression from SNP genotypes and test association with a trait.

Together, this workflow demonstrates how GWAS findings can be translated into biologically interpretable, gene-level associations.

---

## 🔬 Methods

### 1️⃣ Functional Annotation (Post-GWAS)

- Selected genome-wide significant SNPs from GWAS Catalog (Study: GCST90027158).
- Identified variants in strong LD (r² ≥ 0.8, EUR population) using HaploReg.
- Evaluated:
  - ChromHMM regulatory states (enhancer/promoter)
  - DNase hypersensitivity (open chromatin)
  - Transcription factor motif disruption
  - cis-eQTL evidence
- Prioritized plausible causal mechanisms (regulatory vs coding effects).

---

### 2️⃣ Transcriptome-Wide Association Study (TWAS)

- Trained an Elastic Net model (α = 0.5) to predict gene expression from SNPs.
- Selected lambda via 10-fold cross-validation.
- Generated predicted expression (ê) in an independent test dataset.
- Regressed trait outcome (Y) on predicted expression.

---

## 📊 Results

- Functional annotation suggests regulatory and/or coding mechanisms at Alzheimer’s disease risk loci (e.g., *BIN1*, *CR1*).
- Predicted gene expression was significantly associated with the trait  
  **β = 0.554, p < 0.001**
- Approximately **15% of trait variance** was explained by genetically predicted expression (R² = 0.149).

These findings support an expression-mediated mechanism underlying GWAS signals.

---

## 📁 Project Structure

```
project/
├── data/          # train.csv, test.csv
├── output/        # regression summaries, predictions
└── twas_analysis.ipynb
```

---

## 🛠 Tools & Libraries

- Python
  - pandas
  - scikit-learn
  - statsmodels
- ElasticNetCV
- HaploReg
- Jupyter Notebook
