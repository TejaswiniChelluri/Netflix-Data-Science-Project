# Netflix Data Science Project

### A Five-Week Data Science and Machine Learning Project

This project presents an end-to-end analysis of the **Netflix Movies and TV Shows dataset**, covering data cleaning, exploratory data analysis, advanced visualization, statistical hypothesis testing, and machine learning model development.

---

## Project Overview

The objective of this project is to explore Netflix's content library, identify meaningful patterns and trends, perform statistical analysis, and develop machine learning models to predict whether a title is a Movie or a TV Show.

| Project Detail | Description |
|---|---|
| Project | Netflix Data Science Project |
| Duration | 5 Weeks |
| Dataset | Netflix Movies and TV Shows |
| Records | 8,807 |
| Features | 12 |
| Programming Language | Python |
| Environment | Google Colab / Jupyter Notebook |

---

## Weekly Project Breakdown

### Week 1 – Exploratory Data Analysis and Data Cleaning

- Inspected the dataset structure, columns, and data types.
- Identified and handled missing values.
- Checked and removed duplicate records.
- Analyzed Movies and TV Shows distribution.
- Explored countries, genres, ratings, and release years.
- Created visualizations to understand the dataset.

**Key Deliverables:** Cleaned dataset, Jupyter Notebook, analysis report, and visualizations.

### Week 2 – Advanced Data Visualization and Storytelling

- Analyzed Netflix content growth over time.
- Explored the most popular genres.
- Visualized country-wise content distribution.
- Compared ratings across Movies and TV Shows.
- Created release-year heatmaps.
- Developed interactive treemap and sunburst visualizations.

**Key Deliverables:** Advanced visualizations, interactive HTML charts, Jupyter Notebook, and report.

### Week 3 – Statistical Analysis and Hypothesis Testing

- Calculated descriptive statistics.
- Formulated null and alternative hypotheses.
- Performed an independent two-sample Welch's t-test.
- Calculated confidence intervals and effect size.
- Interpreted statistical significance.

**Research Question:** Is there a significant difference between the mean release years of Movies and TV Shows?

**Result:** The test identified a statistically significant difference between the two groups (p < 0.05).

### Week 4 – Machine Learning Model Development

Developed machine learning models to predict Netflix content type.

**Target Variable:** `type` (Movie / TV Show)

**Selected Features:**
- Release Year
- Rating
- Country
- Listed In (Genre)

**Models Implemented:**
1. Logistic Regression
2. Decision Tree Classifier

**Model Performance:**

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 98.35% | 77.07% |
| Precision (TV Show) | 97.74% | 59.24% |
| Recall (TV Show) | 96.82% | 78.50% |
| F1-Score (TV Show) | 97.28% | 67.52% |
| ROC-AUC | 0.999 | 0.820 |

**Observation:** Logistic Regression achieved better predictive performance than the Decision Tree model on the test dataset.

### Week 5 – Comprehensive Project Reporting

- Consolidated findings from Weeks 1–4.
- Documented the project methodology and results.
- Presented statistical and machine learning outcomes.
- Discussed potential business applications.
- Identified project limitations and future improvements.

**Key Deliverable:** Comprehensive Data Science Project Report.

---

## Technologies and Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab, Jupyter Notebook |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Plotly |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn |
| Version Control | Git, GitHub |

---

## Dataset Information

**Dataset:** Netflix Movies and TV Shows

**Dataset Size:** 8,807 records × 12 columns

The dataset contains information about Netflix titles, including:

- Show ID
- Type
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In (Genres)
- Description

---

## Repository Structure

```text
Netflix-Data-Science-Project/
│
├── week1/
│   ├── Week1_Netflix_Data_Analysis.ipynb
│   ├── netflix_titles.csv
│   ├── netflix_cleaned.csv
│   ├── Visualizations
│   └── Reports
│
├── week2/
│   ├── Week2_Advanced_Data_Visualization.ipynb
│   ├── netflix_cleaned.csv
│   ├── Interactive Visualizations
│   └── Reports
│
├── week3/
│   ├── Week3_Statistical_Analysis.ipynb
│   ├── netflix_cleaned.csv
│   ├── release_year_distribution.png
│   └── Reports
│
├── week4/
│   ├── Week4_Machine_Learning_Model.ipynb
│   ├── Model Evaluation Visualizations
│   └── Reports
│
├── week5/
│   └── Week5_Comprehensive_Data_Science_Project_Report.docx
│
├── .gitignore
└── README.md
```

---

## Key Outcomes

- Completed data cleaning and exploratory analysis of 8,807 Netflix records.
- Identified content distribution, genre, country, rating, and release-year patterns.
- Applied statistical hypothesis testing to compare Movies and TV Shows.
- Developed and evaluated two classification models.
- Achieved **98.35% test accuracy** using Logistic Regression.
- Documented the complete five-week workflow in a comprehensive report.

---

## Future Improvements

- Experiment with additional machine learning algorithms.
- Perform hyperparameter tuning and cross-validation.
- Explore recommendation systems for Netflix content.
- Apply NLP techniques to analyze title descriptions.
- Build an interactive dashboard for exploring insights.

---

## Conclusion

This project demonstrates an end-to-end Data Science workflow, starting with raw data preparation and exploratory analysis and progressing through advanced visualization, statistical testing, machine learning, and comprehensive reporting.

It provides practical experience in data analysis, visualization, statistical reasoning, and predictive modeling using Python.

---
