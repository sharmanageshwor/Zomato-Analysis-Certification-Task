# Zomato Restaurant Data Analysis (EDA)

An Exploratory Data Analysis (EDA) project examining Zomato restaurant records using Python. The analysis cleans and explores restaurant categories, customer ratings, vote counts, online-ordering and table-booking availability, and approximate dining costs for two people.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Repository Structure](#repository-structure)
- [Dataset Overview](#dataset-overview)
- [Tools & Libraries](#tools--libraries)
- [Analysis Workflow](#analysis-workflow)
- [Key Findings & Insights](#key-findings--insights)
- [Limitations](#limitations)
- [Getting Started](#getting-started)

---

## Project Objectives

- Inspect the dataset structure, data types, and summary statistics.
- Clean and standardize fields (convert string ratings like `4.1/5` to numeric floats and normalize column names).
- Check for missing values and duplicate records.
- Compare restaurant categories across total votes, record count, average rating, and approximate cost for two people.
- Analyze relationships between ratings, customer votes, and online-ordering or table-booking availability.

---

## Repository Structure

```text
Zomato-Analysis-Certification-Task/
├── Dataset/
│   ├── zomato_data.csv                  # Raw dataset (148 rows, 7 columns)
│   └── cleaned_zomato_dataset.csv       # Cleaned dataset with standardized columns and float ratings
├── Notebook/
│   └── Zomato_Analysis.ipynb            # Complete Jupyter Notebook with cleaning, EDA, and visualizations
├── Report/
│   └── Zomato_EDA_Project_Report..pdf   # Formatted project report documenting code, charts, and findings
└── README.md
```

---

## Dataset Overview

The dataset contains **148 restaurant records** across **7 columns**, with zero missing values and zero full duplicate rows.

| Raw Column (`zomato_data.csv`) | Cleaned Column (`cleaned_zomato_dataset.csv`) | Data Type (Cleaned) | Description |
| :--- | :--- | :--- | :--- |
| `Restaurant Name` | `restaurant name` | `str` | Name of the restaurant |
| `Online_Order` | `online_order` | `str` | Whether online ordering is available (`Yes` / `No`) |
| `Book_Table` | `book_table` | `str` | Whether table booking is available (`Yes` / `No`) |
| `Rate` | `rate` | `float64` | Restaurant rating out of 5 (converted from `x/5` format) |
| `Votes` | `votes` | `int64` | Total number of customer votes |
| `Approx_Cost(For Two People)` | `approx_cost` | `int64` | Approximate dining cost for two people |
| `Listed_In(Type)` | `listed_in(type)` | `str` | Restaurant category (`Dining`, `Cafes`, `Buffet`, `other`) |

---

## Tools & Libraries

- **Python**
- **Jupyter Notebook** (originally authored in Google Colab)
- **Pandas** — data loading, cleaning, grouping, and pivot tables
- **NumPy** — numerical operations
- **Matplotlib** — bar charts, histograms, scatter plots, and pie charts
- **Seaborn** — count plots, box plots, and heatmaps

---

## Analysis Workflow

1. **Data Loading & Inspection**: Loaded `zomato_data.csv` and inspected shape `(148, 7)`, data types, and summary statistics (`df.info()`, `df.describe(include="all")`).
2. **Data Cleaning & Preparation**:
   - Parsed `Rate` values from `x/5` string format into `float`.
   - Converted all column names to lowercase and renamed `approx_cost(for two people)` to `approx_cost`.
   - Verified data quality (`0` missing values, `0` duplicate rows).
3. **Exploratory Data Analysis (10 Core Questions)**:
   1. Total customer votes by restaurant type.
   2. Proportion of restaurants offering table booking.
   3. Top 5 restaurants by customer votes.
   4. Correlation and scatter relationship between ratings and votes.
   5. Average rating by restaurant type.
   6. Most common restaurant category in the dataset.
   7. Distribution of restaurant ratings.
   8. Average approximate cost for two people by restaurant type.
   9. Rating comparison between restaurants with and without online ordering.
   10. Heatmap of online-ordering availability across restaurant categories.

---

## Key Findings & Insights

- **Category Distribution**: `Dining` is the most common category, accounting for **110 of 148 records (74.3%)**, followed by `Cafes`, `other`, and `Buffet`.
- **Customer Votes by Category**: `Dining` received the highest total votes (**20,363**), followed by `other` (**9,367**), `Cafes` (**6,434**), and `Buffet` (**3,028**).
- **Top Voted Restaurants**: **Empire Restaurant** leads with **4,884 votes**, followed by **Meghana Foods** (**4,401 votes**). *Onesta* appears twice in the top 5 records (2,556 votes each).
- **Table Booking Availability**: Only **8 restaurants (5.4%)** offer table booking, while **140 (94.6%)** do not.
- **Ratings Overview**: Ratings range from **2.6 to 4.6**, with a **mean of 3.63**, **median of 3.7**, and **mode of 3.8**.
- **Average Rating by Category**: `other` has the highest mean rating (**3.91**), followed by `Buffet` (**3.84**), `Cafes` (**3.77**), and `Dining` (**3.57**).
- **Ratings vs. Votes**: Customer ratings and vote counts show a moderate positive correlation (**r ≈ 0.49**).
- **Average Cost for Two**: `Buffet` has the highest mean cost (**671.43**), followed by `other` (**668.75**), `Cafes` (**545.65**), and `Dining` (**357.27**).
- **Online Ordering Impact**: Restaurants offering online ordering achieve higher ratings on average (**mean 3.86**, median **3.9**) compared to those without (**mean 3.49**, median **3.4**).
- **Offline Dining Gap**: `Dining` has the largest number of records without online ordering (**77** `No` vs. **33** `Yes`).

---

## Limitations

- Findings reflect the **148 supplied records** and should not be generalized to all Zomato listings.
- Category counts represent restaurant-record frequencies in the dataset rather than actual customer order volumes.
- Observed associations (such as between ratings and votes, or online ordering and ratings) do not imply causation.

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/sharmanageshwor/Zomato-Analysis-Certification-Task.git
   cd Zomato-Analysis-Certification-Task
   ```

2. **Install required Python packages**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook Notebook/Zomato_Analysis.ipynb
   ```
   > **Note:** The notebook currently loads the dataset from `/content/zomato_data.csv` (Google Colab path). When running locally, update the file path in the data-loading cell to `../Dataset/zomato_data.csv`.
