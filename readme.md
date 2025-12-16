# FDA Oral Drug-Likeness Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![RDKit](https://img.shields.io/badge/Cheminformatics-RDKit-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

This repository evaluates how well real-world, FDA-approved oral drugs adhere to classical drug-likeness filters (Lipinski, Veber, and Ghose).

## 📌 Overview

Virtual screening workflows commonly apply physicochemical filters to eliminate compounds considered "non-drug-like." However, blind application of these rules may discard viable candidates.

This project:
1.  Parses the **DrugBank** database to extract currently approved, oral, small-molecule drugs.
2.  Computes physicochemical descriptors using **RDKit**.
3.  Evaluates compliance with **Lipinski's Rule of 5**, **Veber's Rules**, and **Ghose's Filter**.
4.  Visualizes the chemical space of successful drugs versus these theoretical boundaries.

## 📊 Key Findings

Based on the analysis of FDA-approved oral drugs:
* **Lipinski's Rule** rejects ~23% of approved drugs.
* **Veber's Rule** rejects ~17% of approved drugs.
* **Ghose's Filter** rejects ~44% of approved drugs.

Many successful drugs exhibit high molecular weight, high TPSA, or extreme flexibility, demonstrating that **rule-based filters should be treated as soft guidelines rather than strict gates in virtual screening.**

