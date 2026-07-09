# Auditing & Synthesizing a Cyber Threat Dataset

## Project Overview

This project evaluates the quality of a synthetic cyber threat dataset by auditing its statistical properties, structural patterns, fidelity, and privacy risks. The objective is to determine whether synthetic data preserves meaningful characteristics of the original cybersecurity dataset while minimizing privacy leakage.

The project demonstrates practical applications of data auditing techniques, synthetic data generation, statistical validation, and machine learning evaluation.

---

## Dataset

**Dataset:** Global Cybersecurity Threats (2015–2024)

Features include:

- Country
- Year
- Attack Type
- Target Industry
- Financial Loss
- Number of Affected Users
- Attack Source
- Security Vulnerability Type
- Defense Mechanism Used
- Incident Resolution Time

---

## Objectives

- Audit statistical properties of the dataset
- Evaluate feature distributions
- Analyze association structures
- Measure cluster formation
- Compare real and synthetic datasets
- Evaluate fidelity and privacy trade-offs

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Jupyter Notebook

---

## Methodology

The project follows these steps:

1. Data Loading
2. Statistical Auditing
3. Distribution Analysis
4. Association Matrix Analysis
5. Cluster Structure Evaluation
6. Synthetic Data Generation
7. Fidelity Assessment
8. Privacy Leakage Analysis
9. Comparative Evaluation

---

## Results

### Association Matrix

![Association Matrix](images/association_matrix.png)

---

### Cluster Structure

![Cluster Structure](images/cluster_structure.png)

---

### Fidelity vs Privacy Comparison

![Fidelity and Privacy](images/fidelity_privacy_comparison.png)

---

### Real vs Synthetic Associations

![Real vs Synthetic](images/real_vs_synthetic_association.png)

---

## Key Findings

- Numerical features exhibit approximately uniform distributions.
- Feature associations are minimal, indicating low structural dependency.
- Cluster analysis shows negligible inherent clustering.
- Gaussian Copula preserves limited statistical properties.
- Independent sampling provides competitive fidelity with reduced privacy leakage.
- CTGAN introduces additional complexity without significant performance improvements for this dataset.

---

## Project Structure

```
CyberAudit/
│
├── data/
│ └── Global_Cybersecurity_Threats_2015_2024.csv
│
├── images/
│ ├── association_matrix.png
│ ├── cluster_structure.png
│ ├── fidelity_privacy_comparison.png
│ └── real_vs_synthetic_association.png
│
├── notebooks/
│ └── Two_Sides_of_the_Same_Test_Auditing_and_Synthesizing_Structureless_Data.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/CyberAudit.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook using Jupyter Notebook or VS Code.

---

## Future Improvements

- Evaluate additional synthetic data generators.
- Apply differential privacy mechanisms.
- Extend the analysis to structured real-world cybersecurity datasets.
- Develop an interactive dashboard for auditing results.

---

## Author

**Chakiri Shanmukha Sai**

🎓 **B.Tech CSE**
