# Titanic Dataset Exploratory Data Analysis (EDA)

## Project Overview

This project performs a comprehensive exploratory data analysis (EDA) on the famous Titanic dataset, available through the `seaborn` library. The analysis aims to uncover patterns and relationships within the data that can inform predictive modeling efforts.

## Analysis Components

### 1. Data Loading and Initial Inspection
- Loading the Titanic dataset from seaborn
- Examining dataset shape, column names, and data types
- Generating summary statistics for all features

### 2. Missing Value Analysis
- Identifying columns with missing data
- Quantifying the extent of missing values across features

### 3. Univariate Analysis
Analyzing the distribution of individual key features:
- `survived` - Survival status of passengers
- `sex` - Gender distribution
- `pclass` - Passenger class (1st, 2nd, 3rd)
- `age` - Age distribution of passengers

### 4. Bivariate and Multivariate Analysis
Exploring relationships between survival and other variables:
- Survival rates by gender (`sex`)
- Survival rates by passenger class (`pclass`)
- Survival patterns by age (`age`)
- Survival patterns by fare amount (`fare`)

### 5. Correlation Analysis
Visualizing correlations between numerical features using a correlation heatmap.

## Key Insights

### Survival Patterns

**Gender Impact**
- Females had a significantly higher survival rate compared to males
- Gender was a strong predictor of survival outcomes

**Socio-economic Status**
- First-class passengers had substantially better survival chances
- Higher passenger class correlated with increased survival rates

**Age Factor**
- Younger passengers, particularly children, showed higher survival rates
- Age was an important factor in determining survival outcomes

### Feature Correlations

- **Fare and Class**: Negative correlation between `fare` and `pclass` (lower class number = higher class = higher fare)
- The correlation heatmap reveals important relationships between numerical features

### Data Quality Issues

**Missing Data Summary:**
- `deck`: 77.22% missing - significant data loss
- `age`: 19.87% missing - moderate concern for modeling
- `embarked` and `embark_town`: 0.22% missing each - minimal impact

**Implications for Modeling:**
These missing values must be addressed through imputation or exclusion before building predictive models.

## Next Steps

The insights from this EDA provide a strong foundation for:
- Feature engineering and selection
- Predictive model development
- Understanding which variables are most important for survival prediction
- Developing strategies to handle missing data

## Requirements

```
pandas
numpy
seaborn
matplotlib
```

## Usage

Load the dataset and run the analysis notebook/script to reproduce the findings and visualizations.

---

*This analysis demonstrates the importance of thorough exploratory data analysis in understanding dataset characteristics and preparing for predictive modeling tasks.*
