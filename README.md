# 🏙️ Gurgaon Real Estate Market Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-EDA-4C72B0)

An exploratory data analysis (EDA) project examining residential real estate listings in **Gurgaon, India**. Using Python, Pandas, and data visualization, the project compares property prices, premium localities, price per square foot, property configurations, RERA approval status, and builder-level pricing.

**[View Python analysis](Gurgaon%20Real%20Estate%20Market%20Analysis/main.py)** · **[Explore the dataset](Gurgaon%20Real%20Estate%20Market%20Analysis/data.csv)** · **[Read the project report](Gurgaon%20Real%20Estate%20Market%20Analysis/Gurgaon%20Real%20Estate%20Market%20Analysis.pdf)**

## 🎯 Business Problem

A real estate advisory firm needs data-backed insights to support homebuyers, investors, and developers in making informed decisions about residential properties in Gurgaon. This project explores listing-level attributes to identify pricing patterns and compare market segments.

## 🛠️ Tools & Technologies

- **Python** — analysis and execution
- **Pandas** — data cleaning, grouping, and aggregation
- **Matplotlib & Seaborn** — exploratory visualizations
- **Git & GitHub** — project version control and sharing

## 📂 Repository Structure

```text
Gurgaon-Real-Estate-Market-Analysis/
├── README.md
└── Gurgaon Real Estate Market Analysis/
    ├── data.csv
    ├── main.py
    └── Gurgaon Real Estate Market Analysis.pdf
```

## 📊 Dataset

The dataset contains residential property listings across Gurgaon localities, with fields used in the analysis including:

| Column | Description |
| --- | --- |
| `price` | Listed property price |
| `area` | Property area (sq. ft.) |
| `rate_per_sqft` | Listed price per square foot |
| `locality` | Gurgaon locality or sector |
| `bhk_count` | Number of bedrooms (BHK configuration) |
| `flat_type` | Property category |
| `status` | Construction / move-in status |
| `rera_approval` | RERA approval indicator |
| `company_name` | Builder or developer |
| `society` | Housing society or project |

**Source:** [Gurgaon Real Estate Dataset on Kaggle](https://www.kaggle.com/datasets/nikhilmehrahr26/gurgaon-real-estate-dataset). A copy of the data is included in this repository as `data.csv`.

## 🧹 Data Cleaning & Preparation

The Python script prepares the listing data by:

1. Standardizing column names to lowercase, underscore-separated names.
2. Removing duplicate rows.
3. Converting `price`, `area`, and `rate_per_sqft` into numeric columns after removing commas.
4. Normalizing text categories for `status` and `flat_type`.
5. Mapping RERA approval labels to Boolean values for comparison.

## 🔍 Business Questions Explored

| # | Business question | Approach in `main.py` |
| --- | --- | --- |
| 1 | Which is the most expensive listed flat? | Find the listing with the maximum price |
| 2 | Which locality has the highest average property price? | Group by locality and calculate mean price |
| 3 | Which locality has the highest average rate per sq. ft.? | Group by locality and calculate mean rate per sq. ft. |
| 4 | Do ready-to-move homes cost more than under-construction homes? | Compare mean listing prices by status |
| 5 | Do RERA-approved properties command a premium? | Compare mean listing prices by approval status |
| 6 | How does property area relate to total price? | Area-vs-price scatterplot code is included but commented out |
| 7 | Which BHK configuration has the highest average rate per sq. ft.? | Compare mean rate per sq. ft. by BHK count |
| 8 | Which property type has the highest average rate per sq. ft.? | Compare mean rate per sq. ft. by property type |
| 9 | Which builders have the highest average rate per sq. ft.? | Rank developers and print the top five |
| 10 | Are larger homes associated with higher rates per sq. ft.? | Plot area against rate per sq. ft. |

> **Metric note:** Questions 7–9 are evaluated using **average rate per square foot** in the current Python implementation. The project PDF describes some comparisons in terms of total property price. Similarly, the script uses **means** for questions 4 and 5, while the PDF proposes medians.

## 📈 Visualization

The runnable script generates a **scatter plot of property area versus rate per square foot**, helping examine whether larger homes consistently attract higher unit prices.

An additional scatter plot comparing **area versus total property price** is present in the code and can be enabled by uncommenting its two lines.

## 💡 Project Takeaways

The accompanying project report summarizes these broader observations:

- Premium localities tend to have higher listing prices and rates per square foot.
- Ready-to-move and RERA-approved listings tend to show pricing premiums.
- Builder reputation may be associated with differences in property pricing.
- Larger homes do not necessarily have a higher rate per square foot.
- Property categories have different pricing characteristics.

These statements are **descriptive findings from the project report**, not causal conclusions. The Python script prints the dataset-specific comparisons when run; outcomes can depend on the data and aggregation method.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sankethks27/Gurgaon-Real-Estate-Market-Analysis.git
cd Gurgaon-Real-Estate-Market-Analysis
```

### 2. Install dependencies

Use Python 3 and install the libraries imported by the script:

```bash
python -m pip install pandas matplotlib seaborn
```

### 3. Run the analysis

The script reads `data.csv` using a **relative path**, so run it from the project subfolder:

```bash
cd "Gurgaon Real Estate Market Analysis"
python main.py
```

The program prints answers to several pricing and location questions in your terminal and displays a scatter plot. Close the plot window to finish execution.

## 📌 Scope & Limitations

- The analysis uses **property listing data**, which may differ from final transaction prices.
- Group-level price differences may be influenced by property size, location, and other characteristics; they do not establish causation.
- This is an EDA project rather than a predictive pricing model.
- The current repository provides a Python script, CSV dataset, and PDF report; it does not contain a notebook or a separate charts folder.

## 👤 Author

**[Sankethks27](https://github.com/Sankethks27)**

Explore the project: [Gurgaon Real Estate Market Analysis](https://github.com/Sankethks27/Gurgaon-Real-Estate-Market-Analysis)

## 📧 **Contact**

**Sanketh Ks**  
- GitHub: [@Sankethks27](https://github.com/Sankethks27)
- LinkedIn: [Sanketh Ks](https://www.linkedin.com/in/sanketh-ks-181962273/)
- Email: sankethks27@gmail.com

---

⭐ **If you find this portfolio helpful or inspiring, please give it a star!** ⭐

---
