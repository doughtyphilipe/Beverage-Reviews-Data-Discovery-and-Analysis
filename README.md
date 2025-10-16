
---

# Wine Reviews Data Discovery and Analysis

This repository explores **30,000 wine reviews** from the [Kaggle Wine Reviews Dataset](https://www.kaggle.com/datasets/zynicide/wine-reviews).
The project analyzes how **wine price** relates to **wine quality (points)**, identifying top-performing **countries** and **grape varieties** through data discovery and exploratory analysis.

---

## 1. Discovery Session

### Objective

Understand the dataset’s structure, clean and prepare it for analysis, and define hypotheses related to price, quality, and wine origin.

### Steps

#### **1. Load and Inspect the Dataset**

```python
import pandas as pd

df = pd.read_csv("winemag-data-130k-v2.csv")
df.head()
```

**Explanation:**
Loads the Kaggle dataset into a pandas DataFrame and displays the first few rows for initial inspection.

---

#### **2. Explore the Dataset Structure**

```python
df.info()
df.describe()
```

**Explanation:**

* `df.info()` shows column types and missing values.
* `df.describe()` provides summary statistics for numerical columns such as `price` and `points`.

**Key Columns:**

| Column        | Description                         |
| ------------- | ----------------------------------- |
| `country`     | Country of origin                   |
| `points`      | Wine Enthusiast score (0–100)       |
| `price`       | Bottle price in USD                 |
| `variety`     | Type of grape used                  |
| `winery`      | Producer’s name                     |
| `description` | Tasting notes and reviewer comments |

---

#### **3. Data Cleaning and Preparation**

```python
# Drop irrelevant columns
df = df.drop(columns=["Unnamed: 0", "region_2"])

# Handle missing values
df = df.dropna(subset=["country", "price", "points"])
```

**Explanation:**
Removes redundant columns and rows with missing critical values to ensure accurate analysis.

---

## 2. Data Analysis

### Hypotheses

1. Is there a correlation between **price** and **quality (points)**?
2. Which **countries** produce the highest-rated wines?
3. Which **grape varieties** achieve the best scores?
4. What are the **best wines within each price range**?

---

### **1. Correlation Between Price and Quality**

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.scatterplot(x="price", y="points", data=df)
plt.title("Price vs Points")
plt.xlabel("Price (USD)")
plt.ylabel("Wine Quality (Points)")
plt.show()
```

**Explanation:**
Plots the relationship between wine price and quality.
Reveals a **positive but non-linear correlation**—expensive wines often score higher, but not always.

---

### **2. Average Wine Rating by Country**

```python
country_scores = (
    df.groupby("country")["points"]
    .mean()
    .sort_values(ascending=False)
    .head(10)
)

country_scores.plot(kind="bar", figsize=(10, 5), title="Top 10 Countries by Average Rating")
plt.ylabel("Average Points")
plt.show()
```

**Explanation:**
Aggregates wines by country to compare average ratings.
Helps identify regions that consistently produce high-quality wines.

---

### **3. Top Grape Varieties**

```python
variety_scores = (
    df.groupby("variety")["points"]
    .mean()
    .sort_values(ascending=False)
    .head(10)
)

variety_scores.plot(kind="bar", figsize=(10, 5), title="Top 10 Grape Varieties by Average Rating")
plt.ylabel("Average Points")
plt.show()
```

**Explanation:**
Identifies grape varieties that tend to achieve the best critic scores.

---

### **4. Price Segmentation Analysis**

```python
df["price_range"] = pd.cut(
    df["price"],
    bins=[0, 20, 50, 100, 200, 500],
    labels=["<$20", "$20–50", "$50–100", "$100–200", "$200+"]
)

price_segment = df.groupby("price_range")["points"].mean()

price_segment.plot(kind="bar", figsize=(8, 4), title="Average Rating by Price Range")
plt.ylabel("Average Points")
plt.show()
```

**Explanation:**
Groups wines into price segments to assess how average quality changes across price categories.

---

## 3. Key Findings

* **Price vs Quality:**
  There is a positive but diminishing correlation — higher prices tend to yield higher scores, though not always.
* **Top Countries:**
  The **United States**, **France**, and **Italy** dominate in both diversity and quality.
* **Best Varieties:**
  **Pinot Noir** and **Cabernet Sauvignon** consistently score among the highest.
* **Best Value Wines:**
  The **$20–50 price range** often offers the best quality-to-price ratio.

---

## 4. Technologies Used

* **Python 3**
* **pandas** – Data manipulation and cleaning
* **matplotlib** and **seaborn** – Visualization and plotting
* **numpy** – Numerical computations
* **Jupyter Notebook** – Interactive exploration

---

## 5. Notebook

All steps, visualizations, and conclusions are contained in:

> `discovery_price_vs_points.ipynb`

---
