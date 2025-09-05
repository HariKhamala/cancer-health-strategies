# 🧬 Integrating Lifestyle and Liquid Biopsy for Cancer Health Strategies

This repository contains the research code, datasets (links), and results for our project **Integrating Lifestyle and Liquid Biopsy for Cancer Health Strategies**, where we combine **lifestyle risk factors** and **liquid biopsy biomarkers** to develop hybrid models for cancer detection, staging, and personalized recommendations.

---

## 📌 Overview
Cancer prevention and early detection require **multimodal strategies** that integrate lifestyle data (e.g., smoking, diet, environmental exposures) with **liquid biopsy signals** (circulating tumor DNA, gene expression).  
This project explores **lung cancer** and **breast cancer** case studies:

- **Lung Cancer**  
  - Lifestyle dataset: epidemiological and clinical features.  
  - cfDNA dataset: mutation profiles (EGFR, KRAS, BRAF, VAF%, cfDNA input).  
- **Breast Cancer**  
  - Lifestyle dataset: Cuban cohort with risk factors (biopsies, exercise, menopause, etc.).  
  - Gene expression dataset: RNA-seq (TEP, ~57,000 genes, GSE68086).  

We build **machine learning models** (Logistic Regression, Random Forests, SHAP explainability) to provide:  
✅ Risk stratification  
✅ Stage classification  
✅ Patient-specific recommendations  
✅ Hybrid integration of lifestyle + biopsy models  

---

## 🗂️ Datasets

| Cancer Type  | Dataset | Source |
|--------------|---------|--------|
| **Lung (Lifestyle)** | Cancer Patient Data Sets (`cancer patient data sets.csv`) | [Kaggle](https://www.kaggle.com/datasets) |
| **Lung (Liquid Biopsy)** | cfDNA mutation profiles (`43856_2025_921_MOESM5_ESM.xlsx`, `43856_2025_921_MOESM6_ESM.xlsx`) | [Nature 2025 Supplementary Data](https://www.nature.com/) |
| **Breast (Lifestyle)** | CubanDataset.csv | [Open-access clinical dataset] |
| **Breast (Liquid Biopsy)** | TEP RNA-seq data (GSE68086_TEP_data_matrix.csv) | [GEO Database](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE68086) |

---

## ⚙️ Methodology

1. **Preprocessing**
   - Handling missing values, encoding categorical features.
   - Feature selection using correlation and ANOVA F-test.

2. **Modeling**
   - Lung lifestyle: Logistic Regression (multiclass risk).  
   - Lung cfDNA: Random Forest (early vs. late-stage).  
   - Breast lifestyle: Random Forest (binary classification).  
   - Breast gene expression: Random Forest with SHAP gene ranking.

3. **Explainability**
   - SHAP values for feature/biomarker contribution.  
   - Correlation analysis between lifestyle and cfDNA/gene risk.

4. **Hybrid Integration**
   - Merge lifestyle and liquid biopsy predictions.  
   - Generate **personalized patient-level recommendations**.  

---

## 📊 Results

- **Lung Lifestyle Model**: Accuracy = **96%**, F1 = **0.96**  
- **Lung cfDNA Model**: Accuracy = **95%**, ROC AUC = **0.96**  
- **Breast Lifestyle Model**: Accuracy = **93%**, ROC AUC = **0.99**  
- **Breast Gene Expression Model**: Accuracy = **74%**, ROC AUC = **0.83**  

🔬 **Key Insights**  
- Lung: Occupational hazards, air pollution, smoking, fatigue strongly correlated.  
- Breast: Biopsies, exercise, menopause, emotional stress were major risk factors.  
- cfDNA mutations (EGFR/KRAS) and gene expression signatures were decisive in late-stage vs. early-stage classification.  
- Hybrid models improved interpretability and **provided actionable recommendations** for patients.

---

