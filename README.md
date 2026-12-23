# 🍷 Wine Quality – Exploratory Data Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a Wine Quality dataset using Python. The main objective is to understand the dataset, analyze statistical properties, identify patterns, and explore relationships between different physicochemical properties and wine quality ratings.

## 🎯 Objectives

- Understand the structure and characteristics of the dataset.
- Identify missing values and duplicate records.
- Analyze statistical properties of numerical features.
- Understand data distributions and skewness.
- Explore the relationship between alcohol content and wine quality.
- Identify correlations between variables using visualizations.

## 📊 Dataset Information

- **Dataset:** WineQT.csv
- **Total records:** 1,143
- **Total columns:** 13
- **Missing values:** 0
- **Duplicate records:** 0
- **Quality rating range:** 3–8

### Dataset Features

| Feature | Description |
|---|---|
| Fixed Acidity | Non-volatile acids present in wine |
| Volatile Acidity | Volatile acid content |
| Citric Acid | Citric acid concentration |
| Residual Sugar | Sugar remaining after fermentation |
| Chlorides | Salt content |
| Free Sulfur Dioxide | Free SO₂ concentration |
| Total Sulfur Dioxide | Total SO₂ concentration |
| Density | Density of wine |
| pH | Acidity level |
| Sulphates | Sulphate concentration |
| Alcohol | Alcohol content |
| Quality | Wine quality rating |
| Id | Unique record identifier |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Exploratory Data Analysis

### 1. Data Understanding

- Loading the dataset
- Inspecting rows and columns
- Checking data types
- Generating descriptive statistics

### 2. Data Quality Assessment

- Missing value detection
- Duplicate record detection
- Dataset structure inspection

### 3. Univariate Analysis

- Quality distribution
- Histograms
- Kernel Density Estimation (KDE)
- Skewness analysis
- Swarm plot

### 4. Bivariate and Multivariate Analysis

- Pair plots
- Violin plots
- Box plots
- Correlation heatmap
- Alcohol content versus wine quality analysis

## 📈 Data Visualizations

| Visualization | Purpose |
|---|---|
| Bar Chart | Wine quality distribution |
| Histogram | Numerical feature distributions |
| KDE Plot | Probability density estimation |
| Swarm Plot | Alcohol content distribution |
| Pair Plot | Relationships between features |
| Violin Plot | Alcohol distribution across quality ratings |
| Box Plot | Spread and potential outliers |
| Heatmap | Correlation between variables |

## 💡 Key Findings

- The dataset contains 1,143 records and 13 columns.
- No missing values were detected.
- No fully duplicated rows were detected.
- Wine quality ratings range from 3 to 8.
- The average wine quality rating is approximately 5.66.
- The average alcohol content is approximately 10.44%.
- Visualizations help explore relationships between wine properties and quality ratings.

## 📂 Project Structure

```text
Wine-Quality-Exploratory-Data-Analysis/
│
├── advance_eda_project.ipynb
├── WineQT.csv
└── README.md
```

## 🚀 How to Run the Project

### 1. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn notebook
```

### 2. Download the repository

Download or clone this repository and navigate to the project folder.

### 3. Load the dataset

Place `WineQT.csv` inside the project folder and update the dataset path in the notebook:

```python
df = pd.read_csv("WineQT.csv")
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `advance_eda_project.ipynb` and run the cells sequentially.

## 📚 Skills Demonstrated

- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Data Quality Assessment
- Correlation Analysis
- Python Programming
- Analytical Thinking

## 🔮 Future Improvements

- Perform detailed outlier analysis.
- Conduct statistical hypothesis testing.
- Build machine learning models for wine quality prediction.
- Develop an interactive data analytics dashboard.

## 👨‍💻 Author

**Likhith Kumar Reddy**

GitHub: [likhithreddy9](https://github.com/likhithreddy9)

---

⭐ If you find this project useful, consider giving the repository a star!
