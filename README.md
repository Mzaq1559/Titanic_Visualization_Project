# Titanic Survival Analysis & Visualization

A comprehensive Exploratory Data Analysis (EDA) of the Titanic dataset using Python to uncover demographic patterns and survival factors.

## Overview

This project performs an in-depth exploratory data analysis to understand the demographics and survival rates of passengers aboard the RMS Titanic. 

**Dataset Used:** The famous Titanic dataset (sourced from Kaggle), consisting of a training set of 891 passengers and a test set of 418 passengers.

**Questions Answered:**
- Which factors (such as age, gender, passenger class, or family size) most strongly correlated with survival?
- How did a passenger's socioeconomic status (represented by ticket class and fare) impact their likelihood of rescue?
- Does the "women and children first" historical narrative hold up in the data?

## Key Findings

- **Women and Children First:** Females had a significantly higher survival rate (~74.2%) compared to males (~18.9%). Children (under 12 years old) also experienced noticeably higher survival rates (~57.9%) than adults.
- **The Socioeconomic Divide:** 1st-class passengers were much more likely to survive (~63.0%) than 3rd-class passengers (~24.2%). This highlights a strong socioeconomic factor in rescue prioritization.
- **Family Size Matters:** Passengers traveling with small families (1 to 3 members) had better survival outcomes than those traveling entirely alone or with very large families.
- **Embarkation Port:** Passengers who boarded at Cherbourg (C) had the highest survival rate (~55.4%). Further analysis reveals this correlates with a higher proportion of 1st-class passengers embarking from that port.

## Visualizations

The notebook includes a variety of custom charts to explore the data:

- **Missing Values Heatmap & Bar Chart:** Visualizes dataset completeness, highlighting the significant lack of data in the 'Cabin' and 'Age' columns.
- **Age Distribution Histograms & Box Plots:** Shows the demographic breakdown of passengers by age.
- **Gender & Class Distribution Pie/Bar Charts:** Illustrates the proportions of male vs. female and 1st, 2nd, and 3rd-class passengers.
- **Survival Rate by Gender & Class (Bar & Stacked Charts):** Clearly highlights the massive disparity in survival based on sex and socioeconomic status.
- **Survival by Age Group & Family Size:** Line and count plots demonstrating how being a child or having a small family increased survival odds.
- **Fare Distribution & Embarkation Port Analysis:** Log-scale box plots and count plots analyzing ticket prices and boarding locations.
- **Correlation Heatmap & Pair Plots (Scatter Matrix):** Uncovers statistical relationships and clusters between numerical features like Age, Fare, SibSp, and Parch.
- **Survival Analysis Dashboard:** A comprehensive 6-panel combined figure summarizing the most critical survival insights in one unified view.

## Tech Stack

- **Python 3**
- **Jupyter Notebook**
- **Pandas** — Data manipulation and cleaning
- **NumPy** — Numerical computations
- **Matplotlib** — Foundational plotting and charting
- **Seaborn** — Statistical data visualization and aesthetics

## How To Run

To run this notebook locally on your machine, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Mzaq1559/Titanic_Visualization_Project.git
   cd Titanic_Visualization_Project
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

5. **Open the notebook:**
   Click on `titanic_analysis.ipynb` (or `titanic_analysis_annotated.ipynb`) in the Jupyter interface to view and run the cells.

## Project Structure

```text
Titanic_Visualization_Project/
├── Data/
│   ├── train.csv                      # Training dataset
│   └── test.csv                       # Test dataset
├── titanic_analysis.ipynb             # Main EDA and visualization notebook
├── titanic_analysis_annotated.ipynb   # Annotated version of the analysis
└── README.md                          # Project documentation
```

## What I Learned

Throughout this project, I practiced conducting a thorough Exploratory Data Analysis (EDA) on a real-world dataset. I improved my skills in identifying and handling missing data, and engineered new features (such as `FamilySize` and `AgeGroup`) to extract deeper insights. Crucially, I learned how to create compelling, multi-faceted visualizations using Seaborn and Matplotlib—culminating in a comprehensive dashboard—to effectively tell a story with data.

## Dataset Source

The data was sourced from the [Kaggle Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic) competition.
