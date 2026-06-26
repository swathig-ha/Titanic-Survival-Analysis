# Titanic Survival Analysis

## Overview
This project explores the Titanic dataset to identify what factors most influenced passenger survival. The analysis uses Python, Pandas, Matplotlib and Seaborn to tell a data story through visualisation.

## Dataset
- **Source:** Seaborn built-in Titanic dataset (`sns.load_dataset("titanic")`)
- **Size:** 891 passengers, 15 columns
- **Key columns:** survived, pclass, sex, age, fare, embarked, class

## Project Structure
- `Titanic_Survival_Analysis.ipynb` — Full Jupyter notebook with exploration, cleaning, visualisations and conclusion
- `Titanic_Analysis_Summary.md` — Project overview and summary

## Analysis Steps

### 1. Setup & Load
Libraries imported and dataset loaded directly from Seaborn.

### 2. Data Exploration
- Inspected shape, column types and summary statistics
- Identified missing values across columns

### 3. Data Cleaning
- **age** (177 missing, 20%) — filled with median age
- **deck** (688 missing, 77%) — dropped due to too many missing values
- **embarked / embark_town** (2 missing) — filled with most common value

### 4. Visualisations
Six plots were created to explore survival patterns:
- Overall survival rate
- Survival by gender
- Survival by passenger class
- Age distribution by survival
- Fare distribution by class
- Survival by embarkation point
- Age distribution by class and survival (box plot)

## Key Questions Explored
- What was the overall survival rate?
- Did survival depend on sex?
- How did passenger class affect survival?
- What is the relationship between age and survival?
- How do sex, class, and age interact?

## Key Findings
- Only **38.4%** of passengers survived
- **Sex** was the strongest predictor — 74% of women survived vs 19% of men
- **Class** mattered — first class survival (63%) was more than double third class (24%)
- **Fare** varied widely within first class, while third class fares were tightly clustered and low
- **Children** had a slight survival advantage, especially in higher classes
- **Cherbourg** passengers had a higher survival rate, likely because more first class passengers boarded there
- **Third class men** had the lowest survival rate of any group

## Tools Used
- Python 3
- Pandas
- Seaborn
- Matplotlib
- Jupyter Notebook

## How to Run
```bash
pip install pandas seaborn matplotlib jupyter
jupyter notebook Titanic_Survival_Analysis.ipynb
```
or 

1. Download or clone the repository
2. Open `Titanic_Survival_Analysis.ipynb` in Jupyter Notebook or JupyterLab
3. Run the cells from top to bottom
