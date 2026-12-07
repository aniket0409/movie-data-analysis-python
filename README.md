# Movie Data Analysis using Python

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a movie dataset using Python.

The objective is to explore movie industry data, identify patterns, calculate statistical metrics, analyse profitability, and communicate findings through data visualizations.

The project uses a synthetic dataset generated with NumPy and analysed using Pandas, NumPy, and Matplotlib.

## Technologies Used

- **Python** – Core programming language
- **NumPy** – Numerical computations and statistical analysis
- **Pandas** – Data manipulation, aggregation, and filtering
- **Matplotlib** – Data visualization
- **Jupyter Notebook** – Interactive analysis

## Dataset Overview

The dataset contains 30 synthetic movie records with the following attributes:

| Column | Description |
|---|---|
| Movie_ID | Unique movie identifier |
| Movie | Movie name |
| Genre | Movie genre |
| Budget_Cr | Movie budget in Crores |
| Revenue_Cr | Movie revenue in Crores |
| Rating | Movie rating |
| Release_Year | Year of release |
| Platform | Distribution platform |

**Note:** The dataset is synthetically generated for educational and analytical practice. It does not represent actual movie industry statistics.

## Analysis Performed

### 1. Data Exploration
- Dataset dimensions and structure
- Average movie ratings
- Missing value analysis
- Release year range

### 2. NumPy Statistical Analysis
- Mean and median movie budget
- Standard deviation
- 75th percentile of revenue
- Highest-rated movie

### 3. Genre Analysis
- Movie count by genre
- Average rating by genre
- Total revenue by genre
- Average budget by genre

### 4. OTT Platform Analysis
- Movie count by platform
- Average ratings by platform
- Platform-wise comparisons

### 5. Profitability Analysis
- Movie profit calculation
- Most profitable movies
- Loss-making movies
- Movies with ratings above 8
- Movies generating profit above ₹100 Cr
- Percentage of profitable movies

### 6. Data Visualization
- Bar chart: Movies by genre
- Horizontal bar chart: Average rating by platform
- Scatter plot: Movie budget vs. revenue
- Histogram: Distribution of movie ratings

## Key Learning Outcomes

- Working with NumPy arrays and statistical functions
- Data manipulation using Pandas DataFrames
- Applying filtering, sorting, and grouping operations
- Creating calculated columns
- Performing exploratory data analysis
- Visualizing numerical and categorical data using Matplotlib

## Project Structure

```text
movie-data-analysis-python/
│
├── movie_data_analysis.ipynb
├── README.md
└── .gitignore
```

---

**Author:** Aniket Pardhi
