# Social Media’s Effect on Mood — Data Analysis

This repository contains Python scripts for analyzing data from the research paper "Social Media’s Effect on Mood" (Yadav Singh, PSYC 201W). The analysis uses raw data to examine the emotional impact of social media content.

## Tech Stack  
<p align="left">
  <img src="https://skillicons.dev/icons?i=python" />

</p>

## 📄 Overview

Scripts automate:

- Parsing and cleaning participant data
- Calculating Positive and Negative Affect Schedule (PANAS) scores
- Generating descriptive statistics (mean, standard deviation)
- Preparing results for research paper integration

All calculations are reproducible and transparent for peer review or further research.

## 📊 Research Context

This study investigates how the emotional valence of social media content influences mood, measured by PANAS before and after exposure. Findings contribute to social media psychology and digital well-being.

## ⚙️ Features

- **PANAS Integration:** Computes positive/negative affect scores
- **Automated Statistics:** Calculates mean and standard deviation
- **Modular Code:** Quick re-analysis with different datasets
- **CSV Data Input:** Works with exported survey/lab data

## 📦 Installation

Clone the repository and install dependencies (recommended: virtual environment):

```bash
git clone https://github.com/yadav412/psyc-201w-data-analysis.git
cd psyc-201w-data-analysis
pip install -r requirements.txt
```

## 🚀 Usage

Place your raw data file (CSV) in the repository folder, then run:

```bash
python analyze.py
```

Example output includes:

- Positive Affect mean & SD
- Negative Affect mean & SD
- PANAS change scores
- Table outputs for research paper inclusion

## 📁 Repository Structure

```
.
├── analyze.py          # Main analysis script
├── panas.py            # PANAS scoring functions
├── utils.py            # Data cleaning helpers
├── data/               # Raw and processed data
├── results/            # Output tables/statistics
├── requirements.txt    # Dependencies
└── README.md           # Documentation
```

## 📚 Dependencies

- pandas: data handling
- numpy: statistical calculations
- panas: PANAS scoring (local module)

Install all with:

```bash
pip install -r requirements.txt
```

## 🧪 Example Dataset

A sample dataset (`data/sample.csv`) demonstrates expected input format:

- participant_id
- time (pre or post)
- positive_item_scores
- negative_item_scores

## ✏️ Author

Yadav Singh  
📧 Contact: [GitHub Profile](https://github.com/yadav412)

## 📜 License

Released under the APACHE 2.0 License — see LICENSE for details.
