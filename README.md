<div align="center">

<img src="assets/banner.png" alt="Matplotlib Guide" width="100%">

# Matplotlib Guide

**From your first `plt.plot()` to subplots: simple explanations, ready-to-run code, and the output of every example**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Arrays-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=for-the-badge)

[Contents](#toc) · [Cheat Sheet](#l11)

</div>

---

<a id="toc"></a>

## Table of Contents

### Section 1: Getting Started

| # | Lesson | What is it for? |
|:-:|---|---|
| 1 | [Importing Libraries and Data](#l1) | Setting up the tools |
| 2 | [Figure and Axes](#lfig) | How a plot is built |

### Section 2: Lines and Chart Styling

| # | Lesson | What is it for? |
|:-:|---|---|
| 3 | [Your First Plot: Line Plot](#l2) | Change over time |
| 4 | [Customizing Lines and Markers](#l3) | Controlling the look |
| 5 | [Title, Labels and Annotations](#l4) | Making the plot clear |
| 6 | [Grid Lines](#l5) | Easier reading |

### Section 3: Chart Types

| # | Lesson | What is it for? |
|:-:|---|---|
| 7 | [Bar Chart](#l6) | Comparing categories |
| 8 | [Pie Chart](#l7) | Parts of a whole |
| 9 | [Scatter Plot](#l8) | Relationship between two variables |
| 10 | [Histogram](#l9) | Distribution of values |
| 11 | [Box Plot](#lbox) | Distributions and outliers |

### Section 4: Going Further

| # | Lesson | What is it for? |
|:-:|---|---|
| 12 | [Multiple Charts and Saving](#l10) | Several plots in one figure |
| 13 | [Advanced Customization with fig and ax](#loo) | Precise control |
| 14 | [Plotting with Pandas](#lp) | Quick plots from tables |

### Section 5: Project and Review

| # | Lesson | What is it for? |
|:-:|---|---|
| 15 | [Project: Sales Dashboard](#lproj) | Putting it all together |
| 16 | [Cheat Sheet, Exercises and Review](#l11) | Review |

---

# Section 1: Getting Started

<a id="l1"></a>

---
## 1. Importing Libraries and Data

### What is Data Visualization?

**Data visualization** means representing data with visual elements such as charts and graphs.

**Why use Matplotlib?**

- Explore patterns and trends.
- Compare categories.
- Understand distributions.
- Communicate analytical findings.

**Matplotlib** is the core plotting library in Python. Its **`pyplot`** module provides a user-friendly interface for plotting.

| Library | Alias | Purpose |
|---|:-:|---|
| `matplotlib.pyplot` | `plt` | Plotting |
| `numpy` | `np` | Arrays and numerical operations |
| `pandas` | `pd` | Data tables (used in the real-data examples) |

```python
import pandas as pd                 # Data tables
import numpy as np                  # Arrays and math
import matplotlib.pyplot as plt     # Plotting
```

**Output:** none (this cell only imports libraries or defines variables).

### What is Matplotlib?

- A library for creating **static, interactive, and animated** visualizations in Python.
- Main plot types: line, bar, scatter, histogram, pie, and many others (including 3D).
- Highly customizable: you build complex plots by **layering** elements.

**Why it matters in data analysis:**

- Shows data and insights graphically.
- Makes **patterns, trends, and outliers** easier to spot.
- Works smoothly with **Pandas** and **NumPy**.

The convention is to import `matplotlib.pyplot` as `plt`. Official plot gallery: [matplotlib.org](https://matplotlib.org/stable/plot_types/index.html).

### Installing the Libraries

If they are not installed yet, run one of these in a notebook cell:

```python
%conda install matplotlib
%pip install -U matplotlib datasets
```

> In Google Colab, `datasets` needs to be installed again in every new session.

<a id="data"></a>

### Loading the Jobs Dataset

Many examples below use the [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) dataset of data-related job postings. **Run this cell first**; those examples need `df`.

```python
# Install datasets Library (if not already installed)
# !pip install -U datasets

# Importing Libraries
import pandas as pd
from datasets import load_dataset
import matplotlib.pyplot as plt  # we will use this for plotting

# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()

# Data Cleanup
df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
```

| Line | What it does |
|---|---|
| `load_dataset(...)` | Downloads the dataset |
| `to_pandas()` | Converts it to a pandas DataFrame |
| `pd.to_datetime(...)` | Converts the posting date to a real date type |

**Output:** no result to show (it loads the data into `df`; you may see a download bar or a warning).

<a id="sales"></a>

### Loading the Sales Dataset

A fixed dataset of **150 sales transactions from 2025**, stored in `Sales_Data.csv`. Keep that file in the same folder as your notebook.

| Column | Description |
|---|---|
| `Order_ID` | Unique order identifier |
| `Order_Date` | Date of the order |
| `City` | Customer city |
| `Category` | Product category |
| `Product` | Product name |
| `Quantity` | Units sold |
| `Unit_Price` | Price per unit |
| `Revenue` | Quantity multiplied by unit price |
| `Sales_Channel` | Sales channel |
| `Customer_Age` | Customer age |

```python
# =====================================
# Setup - Import Libraries
# =====================================

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.read_csv("Sales_Data.csv")

df
```

**Output:**

```text
    Order_ID  Order_Date        City     Category   Product  Quantity  \
0    ORD0001  2025-06-08        Giza  Electronics    Laptop         6   
1    ORD0002  2025-09-19       Cairo    Furniture     Chair         7   
2    ORD0003  2025-10-13    Mansoura    Furniture     Chair         3   
3    ORD0004  2025-11-21    Mansoura    Furniture      Desk         2   
4    ORD0005  2025-01-25    Mansoura  Electronics   Monitor         6   
..       ...         ...         ...          ...       ...       ...   
145  ORD0146  2025-07-28  Alexandria  Accessories  Keyboard         1   
146  ORD0147  2025-11-07  Alexandria  Electronics    Webcam         3   
147  ORD0148  2025-12-23  Alexandria   Stationery  Notebook         5   
148  ORD0149  2025-06-01       Cairo  Electronics   Monitor         1   
149  ORD0150  2025-05-30    Mansoura  Accessories  Keyboard         4   

     Unit_Price  Revenue Sales_Channel  Customer_Age  
0        841.69  5050.14        Online            59  
1        135.43   948.01        Online            55  
2        138.88   416.64        Online            48  
3        181.57   363.14         Store            21  
4        234.41  1406.46         Store            64  
..          ...      ...           ...           ...  
145       43.17    43.17        Online            21  
146       55.69   167.07        Online            23  
147        4.77    23.85        Online            32  
148      225.10   225.10        Online            59  
149       43.80   175.20         Store            38  

[150 rows x 10 columns]
```

Convert the date column to a real date type. The monthly examples need this:

```python
df["Order_Date"] = pd.to_datetime(df["Order_Date"])
```

> **Two datasets, one name:** both this and the jobs dataset are stored in `df`. When you switch between them, run the matching load cell again.

[Back to contents](#toc)

<a id="lfig"></a>

---
## 2. Figure and Axes

| Term | Meaning |
|---|---|
| **Figure** (`fig`) | The whole canvas, containing one or more plots |
| **Axes** (`ax`) | One plotting area inside the figure, with its title, labels, and ticks |

- `plt.figure(figsize=(w, h))` creates a figure and sets its size.
- `plt.subplots()` creates a figure and one or more axes.

### One Figure, One Axes

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 2 - Figure and Axes
# =====================================

fig, ax = plt.subplots(figsize=(9, 4))

category_revenue = df.groupby("Category")["Revenue"].sum()

ax.bar(category_revenue.index, category_revenue.values)
ax.set_title("Revenue by Category")
ax.set_xlabel("Category")
ax.set_ylabel("Revenue")

plt.show()
```

**Output:**

<p align="center"><img src="assets/s13_figure_axes.png" alt="figure axes"></p>

### One Figure, Two Axes

```python
# =====================================
# Part 2 - Multiple Axes
# =====================================

fig, axes = plt.subplots(nrows=1, ncols=2, figsize=(12, 4))

city_revenue = df.groupby("City")["Revenue"].sum()
axes[0].bar(city_revenue.index, city_revenue.values)
axes[0].set_title("Revenue by City")
axes[0].tick_params(axis="x", rotation=45)

axes[1].hist(df["Customer_Age"], bins=8)
axes[1].set_title("Customer Age Distribution")
axes[1].set_xlabel("Age")

plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s14_two_axes.png" alt="two axes"></p>

[Back to contents](#toc)

---

# Section 2: Lines and Chart Styling

<a id="l2"></a>

---
## 3. Your First Plot: Line Plot

A **line plot** connects data points with a line. It is great for showing **change over time**.

| Command | Meaning |
|---|---|
| `plt.plot(x, y)` | Plot `y` (vertical axis) against `x` (horizontal axis) |
| `plt.show()` | Display the plot |

> `x` and `y` must have the **same number of elements**, otherwise you get a `ValueError`.

```python
x = [2020, 2021, 2022, 2023]    # Horizontal axis: years
y = [100, 120, 80, 60]          # Vertical axis: number of students

plt.plot(x, y)                  # plot(x-axis, y-axis)
plt.show()                      # Display the plot
```

**Output:**

<p align="center"><img src="assets/01_line_basic.png" alt="line basic"></p>

**Reading the plot:** the number rose from 100 to 120 in 2021, then dropped to 60 by 2023.

Notice that the horizontal axis may show fractional years (such as `2020.5`). We fix this with `plt.xticks(x)` in lesson 5.

> **Note:** in Jupyter the plot usually appears even without `plt.show()`, but in regular `.py` files you need it. Make it a habit.

### The Simplest Line Plot

```python
x = [1, 2, 3, 4]
y = [1, 2, 3, 4]

plt.plot(x, y)
```

**Output:**

```text
[<matplotlib.lines.Line2D at 0x3485d5250>]
```

<p align="center"><img src="assets/12_simple_line.png" alt="simple line"></p>

The text above the plot (`[<matplotlib.lines.Line2D ...>]`) is the value returned by `plt.plot()`. Adding `plt.show()` hides it:

```python
x = [1, 2, 3, 4]
y = [1, 2, 3, 4]

plt.plot(x, y)
plt.show()
```

**Output:**

<p align="center"><img src="assets/13_simple_line_show.png" alt="simple line show"></p>

> **About `plt.show()`:** Jupyter backends call it automatically at the end of every cell ([documentation](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.show.html)), so there it is optional.

### Line Graphs with Real Data

- `plt.plot(x, y)`: the first argument is the **x-axis**, the second is the **y-axis**.
- By default it draws a line from point to point.
- Ideal for **trends over time** or continuous data.

> **Jobs dataset:** these examples use the jobs `df`. Run [Loading the Jobs Dataset](#data) first.

**Step 1: plot the date column against itself**

```python
plt.plot(df['job_posted_date'], df['job_posted_date'])
```

**Output:**

<p align="center"><img src="assets/14_dates_raw.png" alt="dates raw"></p>

**A shorter way**, passing column names with `data=df`:

```python
plt.plot('job_posted_date', 'job_posted_date', data=df)
```

**Output:**

<p align="center"><img src="assets/15_dates_data_arg.png" alt="dates data arg"></p>

This only shows dates against dates. What we really want is the **number of jobs over time**.

**Step 2: count the postings per date**

```python
date_counts = df['job_posted_date'].value_counts()

date_counts = date_counts.sort_index()

date_counts
```

**Output:**

```text
job_posted_date
2023-01-01 00:00:04    1
2023-01-01 00:00:07    1
2023-01-01 00:00:22    1
2023-01-01 00:00:24    1
2023-01-01 00:00:27    1
                      ..
2023-12-31 23:40:18    2
2023-12-31 23:40:22    2
2023-12-31 23:40:31    2
2023-12-31 23:40:32    1
2023-12-31 23:59:58    2
Name: count, Length: 607192, dtype: int64
```


`date_counts` is a **Series**, not a DataFrame. Its `index` holds the dates and its values hold the counts.

```python
plt.plot(date_counts.index, date_counts)
```

**Output:**

<p align="center"><img src="assets/16_date_counts.png" alt="date counts"></p>

Passing `.values` (a 1-D array) gives the same result:

```python
plt.plot(date_counts.index, date_counts.values)
```

**Output:**

<p align="center"><img src="assets/17_date_counts_values.png" alt="date counts values"></p>

The plot is a mess: almost every timestamp is unique, so there are far too many points.

**Step 3: group by month**

Use the `.dt.month` accessor to extract the month, then count:

```python
# Assuming 'job_posted_date' is already converted to datetime format in the original df
df['job_posted_month'] = df['job_posted_date'].dt.month

# Group by 'month' and count the job postings
monthly_counts = df['job_posted_month'].value_counts()

# Sort the months
monthly_counts = monthly_counts.sort_index()

monthly_counts
```

**Output:**

```text
job_posted_month
1     91822
2     64578
3     64084
4     62919
5     52104
6     61572
7     63777
8     75162
9     62359
10    66611
11    64450
12    56303
Name: count, dtype: int64
```


```python
plt.plot(monthly_counts.index, monthly_counts)
```

**Output:**

<p align="center"><img src="assets/18_monthly_counts.png" alt="monthly counts"></p>

**Reading the plot:** January has the most postings (91,822) and May the fewest (52,104).

### Series vs. DataFrame

A **Series** is like a single column of data:

| Property | Meaning |
|---|---|
| One-dimensional | One column of values |
| Indexed | Every value has a label (number, date, string...) |
| One data type | The whole Series has one `dtype` (mixed values become `object`) |

A **DataFrame** is a table made of several columns, and each column is a Series.

```python
# Creating a Series from a list
data = [10, 20, 30, 40, 50]
series = pd.Series(data, index=['a', 'b', 'c', 'd', 'e'])
```

**Output:** none (this cell only defines variables).

```python
series.values      # The values
```

**Output:**

```text
array([10, 20, 30, 40, 50])
```

```python
series.index       # The labels
```

**Output:**

```text
Index(['a', 'b', 'c', 'd', 'e'], dtype='object')
```

### First Line Plot with Sales Data

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

A line plot is useful when the **order** of values matters, such as sales over time.

```python
# =====================================
# Part 1 - First Line Plot 
# ===================================== 
daily_revenue =  df.groupby("Order_Date")["Revenue"].sum()
daily_revenue
```

**Output:**

```text
Order_Date
2025-01-02     208.30
2025-01-03      81.48
2025-01-04     355.65
2025-01-07     451.72
2025-01-12    5703.39
               ...   
2025-12-22      26.66
2025-12-23      23.85
2025-12-26      14.55
2025-12-28     128.16
2025-12-29      15.76
Name: Revenue, Length: 122, dtype: float64
```

```python
# =====================================
# Part 1 - First Line Plot
# =====================================

plt.plot(daily_revenue.index, daily_revenue.values)
plt.show()
```

**Output:**

<p align="center"><img src="assets/s09_daily_revenue.png" alt="daily revenue"></p>

> The x labels overlap because each date is still plain text with its own label. Converting to dates and grouping by month fixes it.

### Monthly Revenue

```python
# =====================================
# Part 3 - Line Plot
# =====================================
df["Order_Date"] = pd.to_datetime(df["Order_Date"])
monthly_revenue = (
    df.set_index("Order_Date")
      .resample("MS")["Revenue"]
      .sum()
)

plt.figure(figsize=(10, 4))
plt.plot(monthly_revenue.index, monthly_revenue.values, marker="o")
plt.title("Monthly Revenue")
plt.xlabel("Month")
plt.ylabel("Revenue")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s20_monthly_revenue.png" alt="monthly revenue"></p>

**Reading the plot:** October is the strongest month, followed by June. February is the weakest.

### Practice

**Question:** Create a line plot showing the first 10 order revenues using `Order_ID` on the x-axis and `Revenue` on the y-axis.

**Expected Output:** A line chart containing 10 orders.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="l3"></a>

---
## 4. Customizing Lines and Markers

| Parameter | Controls | Examples |
|---|---|---|
| `marker` | Marker shape | `"."` point, `"o"` circle, `"v"` triangle down, `"s"` square, `"*"` star |
| `markersize` | Marker size | `10` |
| `markerfacecolor` | Marker fill color | `"red"` or `"#ff0000"` |
| `markeredgecolor` | Marker border color | Color name or hex |
| `linestyle` | Line style | `"solid"` (default), `"dashed"`, `"dotted"`, `"dashdot"`, `"None"` |
| `linewidth` | Line width | Default is `1.5` |
| `color` | Line color | `"skyblue"` |

> The circle marker is a **lowercase** `"o"`, and the dotted style is spelled `"dotted"`.

First we prepare the data. `np.array` turns a list into a NumPy array. We have 3 groups (`y1`, `y2`, `y3`) over the same years:

```python
x  = np.array([2023, 2024, 2025, 2026])   # Years
y1 = np.array([15, 25, 30, 20])           # First group
y2 = np.array([17, 23, 38, 5])            # Second group
y3 = np.array([13, 15, 20, 30])           # Third group
```

**Output:** none (this cell only imports libraries or defines variables).

```python
plt.plot(x, y1,
         marker=".",                # Marker shape
         markersize=10,             # Marker size
         markerfacecolor="red",     # Marker fill color
         markeredgecolor="red",     # Marker border color
         linestyle="dashed",        # Dashed line (default is solid)
         linewidth=2,               # Line width
         color="skyblue")           # Line color

plt.show()
```

**Output:**

<p align="center"><img src="assets/02_line_custom.png" alt="line custom"></p>

### Extra: Plotting All 3 Lines Together

Every `plt.plot` call before `plt.show()` draws on the **same figure**. `label` with `plt.legend()` creates a key that identifies each line.

```python
plt.plot(x, y1, marker="o", label="Group 1")
plt.plot(x, y2, marker="s", label="Group 2", linestyle="dashed")
plt.plot(x, y3, marker="v", label="Group 3", linestyle="dotted")

plt.xticks(x)
plt.legend()
plt.show()
```

**Output:**

<p align="center"><img src="assets/03_multi_lines.png" alt="multi lines"></p>

### Customizing a Sales Line Plot

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 4 - Customized Line Plot
# =====================================

monthly_revenue = (
    df.set_index("Order_Date")
      .resample("MS")["Revenue"]
      .sum()
)

plt.figure(figsize=(11, 5))
plt.plot(
    monthly_revenue.index,
    monthly_revenue.values,
    color="navy",
    linestyle="--",
    marker="o",
    label="Monthly Revenue"
)

plt.title("Monthly Revenue Trend", fontsize=16)
plt.xlabel("Month")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.grid(True, alpha=0.3)
plt.legend()
plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s29_custom_line.png" alt="custom line"></p>

[Back to contents](#toc)

<a id="l4"></a>

---
## 5. Title, Labels and Annotations

A plot without a title is a plot nobody understands 

| Command | Purpose |
|---|---|
| `plt.title()` | Plot title |
| `plt.xlabel()` | Horizontal axis label |
| `plt.ylabel()` | Vertical axis label |
| `plt.xticks()` | Choose which values appear on the horizontal axis |
| `plt.tick_params()` | Style the tick marks |
| `plt.subplots_adjust()` | Adjust the plot position and margins |

**Text properties** (work with the first three): `fontsize`, `fontfamily` (e.g. `"serif"`, or `"Arial"` if installed), `fontweight` (e.g. `"bold"`), and `color`.

```python
plt.plot(x, y1, marker=".", markersize=10, markerfacecolor="red",
         markeredgecolor="red", linestyle="dashed", linewidth=2, color="skyblue")

# Title
plt.title("Class Student", fontsize=20, fontweight="bold", color="skyblue")

# Horizontal axis label
plt.xlabel("Year", fontsize=18, fontweight="bold", color="#000000")

# Vertical axis label
plt.ylabel("Size", fontsize=18, fontweight="bold", color="#000000")

# Show only the years in the data
plt.xticks(x)

# Color the tick marks on both axes
plt.tick_params(axis="both", color="#f504c1")

# Widen the bottom and left margins
plt.subplots_adjust(bottom=0.14, left=0.175)

plt.show()
```

**Output:**

<p align="center"><img src="assets/04_labels_title.png" alt="labels title"></p>

> **Notes:**
> - `color` in `tick_params` colors the **tick marks** only. To color the **numbers**, use `labelcolor`.
> - `subplots_adjust` values are fractions from `0` to `1` of the whole figure.
> - `#000000` is the hex code for black.

### Labeling a Real Chart

| Function | Purpose |
|---|---|
| `title()` | Chart title |
| `xlabel()` / `ylabel()` | Axis labels |
| `xticks()` / `yticks()` | Customize the ticks on each axis |
| `rotation=45` | Rotate tick labels by 45 degrees |

> **Jobs dataset:** these examples use the jobs `df`. Run [Loading the Jobs Dataset](#data) first.

**The data:**

```python
job_counts = df['job_title_short'].value_counts()

job_counts
```

**Output:**

```text
job_title_short
Data Analyst                 196075
Data Engineer                186241
Data Scientist               172286
Business Analyst              49063
Software Engineer             44929
Senior Data Engineer          44563
Senior Data Scientist         36957
Senior Data Analyst           29216
Machine Learning Engineer     14080
Cloud Engineer                12331
Name: count, dtype: int64
```


**The original plot, without labels:**

```python
# Original Plot
plt.bar(job_counts.index, job_counts)
```

**Output:**

```text
<BarContainer object of 10 artists>
```

<p align="center"><img src="assets/19_jobs_unlabeled.png" alt="jobs unlabeled"></p>

**Adding a title, a y label, and rotated x labels** (no x label needed, the names explain themselves):

```python
plt.bar(job_counts.index, job_counts)  
plt.ylabel('Count of Postings') # no xlabel required as I feel it's self explanatory
plt.title('Job Postings by Job Title')
plt.xticks(rotation=45)
```

**Output:**

<p align="center"><img src="assets/20_jobs_labeled.png" alt="jobs labeled"></p>

`plt.xticks()` also returns a long list of tick positions and text objects, which Jupyter prints above the plot. Use `plt.show()` to display only the chart:

```python
plt.bar(job_counts.index, job_counts)  
plt.ylabel('Count of Postings')
plt.title('Job Postings by Job Title')
plt.xticks(rotation=45) 
plt.show()
```

**Output:**

<p align="center"><img src="assets/21_jobs_show.png" alt="jobs show"></p>

**Fixing the label alignment.** The rotated names do not line up with their bars:

| Argument | Effect |
|---|---|
| `ha='right'` | The **right end** of each label sits at its tick |
| `va='top'` | The **top** of each label sits at the anchor point, so the text hangs below the axis (already the default for x labels) |

```python
plt.bar(job_counts.index, job_counts)  
plt.ylabel('Count of Postings')
plt.title('Job Postings by Job Title')
plt.xticks(rotation=45, ha='right') 
plt.show()
```

**Output:**

<p align="center"><img src="assets/22_jobs_aligned.png" alt="jobs aligned"></p>

### Common Customization Options

| Option | Purpose |
|---|---|
| `title` | Add a descriptive chart title |
| `xlabel()` and `ylabel()` | Describe the axes |
| `color` | Change the chart color |
| `linestyle` | Change the line appearance |
| `marker` | Highlight individual data points |
| `figsize` | Control the figure dimensions |
| `legend()` | Identify multiple data series |
| `grid()` | Add reference grid lines |
| `xticks()` and `yticks()` | Customize tick positions and labels |
| `annotate()` | Add explanatory notes to a chart |

### Adding Annotations

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

`plt.annotate()` adds a note with an arrow: `xy` is the point, `xytext` is where the text goes.

```python
# =====================================
# Part 4 - Adding Annotations
# =====================================

best_month = monthly_revenue.idxmax()
best_revenue = monthly_revenue.max()

plt.figure(figsize=(10, 4))
plt.plot(monthly_revenue.index, monthly_revenue.values, marker="o")
plt.annotate(
    "Highest month",
    xy=(best_month, best_revenue),
    xytext=(best_month, best_revenue * 0.85),
    arrowprops={"arrowstyle": "->"}
)
plt.title("Monthly Revenue with Annotation")
plt.xlabel("Month")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s30_annotation.png" alt="annotation"></p>

### Practice

**Question:** Create a bar chart of revenue by city. Add a title, axis labels, grid lines, and rotate the city labels by 45 degrees.

**Expected Output:** A readable customized bar chart showing revenue for each city.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="l5"></a>

---
## 6. Grid Lines

`plt.grid()` adds **reference lines** that make values easier to read.

| Parameter | Values |
|---|---|
| `axis` | `"x"` vertical lines, `"y"` horizontal lines, `"both"` (default) |
| `linewidth` | Line width (default `0.8`) |
| `color` | Color |
| `linestyle` | `"solid"` (default), `"dashed"`, `"dotted"` |

```python
x = np.array([1, 2, 3, 4, 5])
y = np.array([5, 10, 15, 20, 25])

plt.plot(x, y)

plt.grid(axis="both",         # "x", "y" or "both"
         linewidth=0.52,      # Grid line width
         color="skyblue",     # Color
         linestyle="dashed")  # Dashed line

plt.show()
```

**Output:**

<p align="center"><img src="assets/05_grid.png" alt="grid"></p>

[Back to contents](#toc)

---

# Section 3: Chart Types

<a id="l6"></a>

---
## 7. Bar Chart

Used to **compare categories**, with one bar per category.

| Command | Direction | When to use |
|---|---|---|
| `plt.bar()` | Vertical | Few categories with short names |
| `plt.barh()` | Horizontal | Long names or many categories |

```python
categories = np.array(["Grains", "Fruit", "Vegetables", "Protein", "Dairy", "Sweets"])
values     = np.array([440, 332, 200, 511, 321, 500])
```

**Output:** none (this cell only imports libraries or defines variables).

### Vertical Bars

```python
plt.bar(categories, values, color="red")

plt.title("Food Values", fontsize=15, fontweight="bold", color="#000000")
plt.xlabel("Food",   fontsize=14, fontweight="bold", color="#070707")
plt.ylabel("Values", fontsize=14, fontweight="bold", color="#070707")

plt.grid(axis="y", color="skyblue", linewidth=0.3)   # Horizontal grid only

plt.show()
```

**Output:**

<p align="center"><img src="assets/06_bar_vertical.png" alt="bar vertical"></p>

### Horizontal Bars

Notice that the **axes are swapped**: values are now on `x` and categories on `y`, so the grid uses `axis="x"`.

```python
plt.barh(categories, values, color="skyblue")

plt.title("Food Values")
plt.xlabel("Values", fontsize=14, fontweight="bold", color="#070707")
plt.ylabel("Food",   fontsize=14, fontweight="bold", color="#070707")

plt.grid(axis="x", linestyle="dashed", linewidth=0.125, color="#000000")

plt.show()
```

**Output:**

<p align="center"><img src="assets/07_bar_horizontal.png" alt="bar horizontal"></p>

### Bar Charts with Real Data

Bar charts compare **different groups**, and are best for **categorical** data.

> **Jobs dataset:** these examples use the jobs `df`. Run [Loading the Jobs Dataset](#data) first.

**Count the postings for each job title:**

```python
# Get the value counts of the job titles for the filtered DataFrame
job_counts = df['job_title_short'].value_counts()

job_counts
```

**Output:**

```text
job_title_short
Data Analyst                 196075
Data Engineer                186241
Data Scientist               172286
Business Analyst              49063
Software Engineer             44929
Senior Data Engineer          44563
Senior Data Scientist         36957
Senior Data Analyst           29216
Machine Learning Engineer     14080
Cloud Engineer                12331
Name: count, dtype: int64
```


```python
plt.bar(job_counts.index, job_counts.values)
plt.show()
```

**Output:**

<p align="center"><img src="assets/23_bar_all_titles.png" alt="bar all titles"></p>

The names overlap and cannot be read. One fix is to keep only the **top 3**:

```python
# Get the value counts of the job titles for the filtered DataFrame
job_counts = df['job_title_short'].value_counts().head(3) # Only top 3 

# Plot the job counts
plt.bar(job_counts.index, job_counts.values)
```

**Output:**

```text
<BarContainer object of 3 artists>
```

<p align="center"><img src="assets/24_bar_top3.png" alt="bar top3"></p>

### Horizontal Bars for Long Names

`plt.barh(categories, values)` is better when labels are long, and lets us show more jobs. Here are the **top 6**, sorted so the largest ends up on top:

```python
# Get the value counts of the job titles for the filtered DataFrame
job_counts = df['job_title_short'].value_counts()
job_counts = job_counts.head(6)
job_counts = job_counts.sort_values(ascending=True)

job_counts
```

**Output:**

```text
job_title_short
Senior Data Engineer     44563
Software Engineer        44929
Business Analyst         49063
Data Scientist          172286
Data Engineer           186241
Data Analyst            196075
Name: count, dtype: int64
```


The same steps can be written as one chain. Wrapping it in **parentheses** makes it easy to read:

```python
job_counts = (
    df['job_title_short']
    .value_counts()
    .head(6)
    .sort_values(ascending=True)
)

job_counts
```

**Output:**

```text
job_title_short
Senior Data Engineer     44563
Software Engineer        44929
Business Analyst         49063
Data Scientist          172286
Data Engineer           186241
Data Analyst            196075
Name: count, dtype: int64
```


```python
plt.barh(job_counts.index, job_counts)  # Changed this to be a horizontal bar chart instead
plt.show()
```

**Output:**

<p align="center"><img src="assets/25_barh_top6.png" alt="barh top6"></p>

### Vertical vs. Horizontal with Sales Data

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 3 - Bar and Horizontal Bar Charts
# =====================================

category_revenue = df.groupby("Category")["Revenue"].sum().sort_values()

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

axes[0].bar(category_revenue.index, category_revenue.values)
axes[0].set_title("Revenue by Category")

axes[1].barh(category_revenue.index, category_revenue.values)
axes[1].set_title("Revenue by Category (Horizontal)")

plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s21_bar_barh.png" alt="bar barh"></p>

**Reading the plot:** Electronics brings in far more revenue than the other categories.

[Back to contents](#toc)

<a id="l7"></a>

---
## 8. Pie Chart

A circle divided into slices, where each slice shows a **percentage of the total**. Best for showing the distribution among a few categories.

| Parameter | Purpose |
|---|---|
| `labels` | Name of each slice |
| `autopct` | Show percentages. `"%1.2f%%"` means two decimal places followed by `%` |
| `colors` | Color of each slice |
| `explode` | Pull a slice away from the center (`0` keeps it in place) |
| `shadow` | Add a shadow |
| `startangle` | Starting angle (`0` and `360` give the same result, try `90`) |

> `explode` and `labels` must have the same number of items as the values.

```python
categories = ["Freshmen", "Sophomores", "Juniors", "Seniors"]   # College years, first to fourth
values     = np.array([300, 250, 275, 225])
colors     = ["red", "yellow", "blue", "green"]
```

**Output:** none (this cell only imports libraries or defines variables).

```python
plt.pie(values,
        labels=categories,
        autopct="%1.2f%%",          # Show percentages
        colors=colors,
        explode=[0, 0, 0, 0.1],     # Highlight the last slice
        shadow=True,                # Shadow
        startangle=360)             # Starting angle

plt.title("Distribution")
plt.show()
```

**Output:**

<p align="center"><img src="assets/08_pie.png" alt="pie"></p>

### Revenue Share by Sales Channel

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 3 - Pie Chart
# =====================================

channel_revenue = df.groupby("Sales_Channel")["Revenue"].sum()

plt.figure(figsize=(6, 6))
plt.pie(
    channel_revenue.values,
    labels=channel_revenue.index,
    autopct="%1.1f%%"
)
plt.title("Revenue Share by Sales Channel")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s24_pie_channel.png" alt="pie channel"></p>

**Reading the plot:** Online is the largest channel at 63.7%.

[Back to contents](#toc)

<a id="l8"></a>

---
## 9. Scatter Plot

Shows the **relationship between two variables** and helps identify **correlation**:

| Type | Meaning |
|---|---|
| Positive | As `x` increases, `y` increases |
| Negative | As `x` increases, `y` decreases |
| None | No clear relationship |

**Example:** study hours vs. test scores

```python
x1 = np.array([0, 1, 1, 2, 3, 4, 5, 6, 7, 7, 8])              # Hours studied
y1 = np.array([55, 60, 65, 62, 68, 70, 75, 78, 82, 85, 87])   # Grades

x2 = np.array([0, 1, 2, 2, 3, 4, 5, 6, 7, 8, 8])              # Hours studied
y2 = np.array([50, 58, 65, 70, 72, 78, 83, 88, 92, 95, 97])   # Grades
```

**Output:** none (this cell only imports libraries or defines variables).

| Parameter | Purpose |
|---|---|
| `alpha` | Transparency: from `0` (invisible) to `1` (opaque) |
| `s` | Marker size |
| `edgecolor` | Marker border color |
| `label` | Name shown in `plt.legend()` |

```python
plt.scatter(x1, y1, color="red",  alpha=0.5, s=100, edgecolor="black", label="Grade1")
plt.scatter(x2, y2, color="blue", alpha=0.5, s=100, edgecolor="black", label="Grade2")

plt.title("Study Hours vs Grades")
plt.xlabel("Hours Studied")
plt.ylabel("Grade")
plt.legend()                    # Legend
plt.show()
```

**Output:**

<p align="center"><img src="assets/09_scatter.png" alt="scatter"></p>

**Conclusion:** both groups show a **positive correlation**: more study hours go with higher grades. The second group's grades rise faster.

> Correlation does **not** necessarily mean causation.

### Quantity vs. Revenue

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 3 - Scatter Plot
# =====================================

plt.figure(figsize=(7, 4))
plt.scatter(df["Quantity"], df["Revenue"])
plt.title("Quantity vs Revenue")
plt.xlabel("Quantity")
plt.ylabel("Revenue")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s22_scatter_quantity.png" alt="scatter quantity"></p>

### Practice

**Question:** Create a scatter plot to explore the relationship between `Unit_Price` and `Revenue`.

**Expected Output:** A scatter plot with Unit_Price on the x-axis and Revenue on the y-axis.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="l9"></a>

---
## 10. Histogram

Shows the **distribution of numerical data**: it groups values into intervals called **bins** and counts how many fall in each one.

| Bar Chart | Histogram |
|---|---|
| Compares **categories** (foods, departments...) | Shows the distribution of **numbers** |
| Gaps between bars | Bars touch each other |

**Generating the data:**

| Code | Meaning |
|---|---|
| `np.random.normal` | Random numbers from a normal distribution |
| `loc=80` | Mean |
| `scale=10` | Standard deviation |
| `size=100` | How many numbers |
| `np.clip(scores, 0, 100)` | Values below 0 become 0, values above 100 become 100 |

```python
np.random.seed(42)      # Fixes the random numbers so results repeat every run

scores = np.random.normal(loc=80, scale=10, size=100)
scores = np.clip(scores, 0, 100)
```

**Output:** none (this cell only imports libraries or defines variables).

```python
plt.hist(scores, bins=20, color="skyblue", edgecolor="black")

plt.title("Exam Distribution")
plt.xlabel("Score")
plt.ylabel("Number of Students")
plt.show()
```

**Output:**

<p align="center"><img src="assets/10_histogram.png" alt="histogram"></p>

> **Try it:** change `bins` to `5`, then `50`. Too few hides detail, too many makes the plot noisy.

### Customer Age Distribution

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 3 - Histogram
# =====================================

plt.figure(figsize=(7, 4))
plt.hist(df["Customer_Age"], bins=10)
plt.title("Customer Age Distribution")
plt.xlabel("Customer Age")
plt.ylabel("Frequency")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s23_hist_age.png" alt="hist age"></p>

[Back to contents](#toc)

<a id="lbox"></a>

---
## 11. Box Plot

A **box plot** compares distributions and helps identify potential **outliers**.

| Part | Meaning |
|---|---|
| Box | The middle 50% of the values |
| Line inside the box | The median |
| Whiskers | The range of typical values |
| Separate circles | Potential outliers |

### Revenue Distribution

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 3 - Box Plot
# =====================================

plt.figure(figsize=(7, 4))
plt.boxplot(df["Revenue"])
plt.title("Revenue Distribution")
plt.ylabel("Revenue")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s25_boxplot.png" alt="boxplot"></p>

**Reading the plot:** most orders are small, and a few very large ones appear as outliers.

### Which Chart Should I Choose?

| Chart | Useful for |
|---|---|
| Line | Trends over an ordered variable, especially time |
| Bar | Comparing categories |
| Horizontal bar | Long category names, or ranking |
| Scatter | Relationship between two numbers |
| Histogram | Distribution of one number |
| Pie | Parts of a whole, with few categories |
| Box | Comparing distributions and spotting outliers |

[Back to contents](#toc)

---

# Section 4: Going Further

<a id="l10"></a>

---
## 12. Multiple Charts and Saving

- `plt.subplots(rows, cols)` creates **multiple plots** in one figure and returns `fig` (the whole figure) and `axes` (the individual plots).
- With `axes`, method names change slightly: `set_title` instead of `title`.
- `fig.savefig()` saves the figure as an image. Call it **before** `plt.show()`.

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))   # 1 row, 2 columns

axes[0].bar(["A", "B", "C"], [3, 7, 5], color="skyblue")
axes[0].set_title("Bar")

axes[1].hist(scores, bins=10, color="salmon", edgecolor="black")
axes[1].set_title("Histogram")

fig.tight_layout()                                # Prevents overlapping elements
fig.savefig("my_plots.png", dpi=150)              # Save the image
plt.show()
```

**Output:**

<p align="center"><img src="assets/11_subplots.png" alt="subplots"></p>

### Ways to Build Multiple Charts

| Tool | Meaning |
|---|---|
| `plt.subplot()` | Creates or selects one area in a grid |
| `plt.subplots()` | Returns the figure and an array of axes (usually more convenient) |
| `nrows`, `ncols` | The layout |
| `sharex=True`, `sharey=True` | Share an axis |
| `plt.tight_layout()` | Reduces overlapping |

### A 2 × 2 Sales Dashboard

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 5 - Subplots
# =====================================

fig, axes = plt.subplots(2, 2, figsize=(12, 8))

category_revenue = df.groupby("Category")["Revenue"].sum()
city_revenue = df.groupby("City")["Revenue"].sum()
channel_revenue = df.groupby("Sales_Channel")["Revenue"].sum()

axes[0, 0].bar(category_revenue.index, category_revenue.values)
axes[0, 0].set_title("Revenue by Category")

axes[0, 1].bar(city_revenue.index, city_revenue.values)
axes[0, 1].set_title("Revenue by City")
axes[0, 1].tick_params(axis="x", rotation=30)

axes[1, 0].pie(channel_revenue.values, labels=channel_revenue.index, autopct="%1.1f%%")
axes[1, 0].set_title("Revenue by Channel")

axes[1, 1].hist(df["Customer_Age"], bins=8)
axes[1, 1].set_title("Customer Age Distribution")

fig.suptitle("Sales Dashboard", fontsize=16)
plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s34_dashboard_2x2.png" alt="dashboard 2x2"></p>

### Shared Axes

```python
# =====================================
# Part 5 - Shared Axes
# =====================================

fig, axes = plt.subplots(2, 1, figsize=(9, 6), sharex=True)

monthly_orders = (
    df.set_index("Order_Date")
      .resample("MS")["Order_ID"]
      .count()
)

axes[0].plot(monthly_revenue.index, monthly_revenue.values, marker="o")
axes[0].set_ylabel("Revenue")
axes[0].set_title("Monthly Revenue and Orders")

axes[1].plot(monthly_orders.index, monthly_orders.values, marker="s")
axes[1].set_ylabel("Orders")
axes[1].set_xlabel("Month")

plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s35_shared_axes.png" alt="shared axes"></p>

### Practice

**Question:** Create two subplots side by side: a bar chart for revenue by category and a histogram for customer age.

**Expected Output:** One Figure containing two charts arranged in one row.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="loo"></a>

---
## 13. Advanced Customization with fig and ax

The **object-oriented interface** (`fig, ax`) gives direct control over each chart.

| Method | Purpose |
|---|---|
| `ax.plot()`, `ax.bar()` | Draw |
| `ax.set_title()` | Title |
| `ax.set_xlabel()`, `ax.set_ylabel()` | Axis labels |
| `ax.set_xlim()`, `ax.set_ylim()` | Axis limits |
| `ax.axhline()`, `ax.axvline()` | Horizontal / vertical reference lines |
| `ax.text()`, `ax.annotate()` | Notes |
| `fig.savefig()` | Save as an image |

### Reference Line for the Average

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 6 - Object-Oriented Interface
# =====================================

fig, ax = plt.subplots(figsize=(9, 4))

city_revenue = df.groupby("City")["Revenue"].sum().sort_values(ascending=False)
ax.bar(city_revenue.index, city_revenue.values)

average_revenue = city_revenue.mean()
ax.axhline(average_revenue, linestyle="--", label="Average City Revenue")

ax.set_title("Revenue by City")
ax.set_xlabel("City")
ax.set_ylabel("Revenue")
ax.set_ylim(0, city_revenue.max() * 1.2)
ax.legend()

plt.show()
```

**Output:**

<p align="center"><img src="assets/s39_average_line.png" alt="average line"></p>

### Multiple Lines and a Reference Line

```python
# =====================================
# Part 6 - Multiple Lines and Reference Lines
# =====================================

monthly_channel = (
    df.pivot_table(
        index=pd.Grouper(key="Order_Date", freq="MS"),
        columns="Sales_Channel",
        values="Revenue",
        aggfunc="sum"
    )
)

fig, ax = plt.subplots(figsize=(10, 5))

for channel in monthly_channel.columns:
    ax.plot(monthly_channel.index, monthly_channel[channel], marker="o", label=channel)

ax.set_title("Monthly Revenue by Sales Channel")
ax.set_xlabel("Month")
ax.set_ylabel("Revenue")
ax.axhline(df["Revenue"].mean() * 10, linestyle=":", label="Reference Level")
ax.legend()
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s40_channels.png" alt="channels"></p>

> The reference level here is simply 10 times the average order revenue, as an illustration.

### Saving a High-Quality Figure

`dpi=300` gives a sharp image, and `bbox_inches="tight"` trims extra margins.

```python
# =====================================
# Part 6 - Saving a Figure
# =====================================

fig, ax = plt.subplots(figsize=(8, 4))
ax.bar(category_revenue.index, category_revenue.values)
ax.set_title("Revenue by Category")

fig.savefig("revenue_by_category.png", dpi=300, bbox_inches="tight")
plt.show()
```

**Output:**

<p align="center"><img src="assets/s41_saved_figure.png" alt="saved figure"></p>

### Practice

**Question:** Using `fig, ax`, create a line chart of monthly revenue and add a horizontal reference line for the average monthly revenue.

**Expected Output:** A monthly revenue line chart with an average reference line.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="lp"></a>

---
## 14. Plotting with Pandas

Pandas can draw plots directly with `.plot()`. It is mostly used for **quick charts during analysis**; Matplotlib remains the more common tool. More in the [pandas visualization guide](https://pandas.pydata.org/docs/user_guide/visualization.html).

> **Jobs dataset:** these examples use the jobs `df`. Run [Loading the Jobs Dataset](#data) first. The counts here are slightly higher than in earlier lessons because this notebook was run on a newer copy of the dataset.

### Plotting a Series

```python
job_counts = df['job_title_short'].value_counts()

job_counts
```

**Output:**

```text
job_title_short
Data Analyst                 196593
Data Engineer                186678
Data Scientist               172727
Business Analyst              49160
Software Engineer             45019
Senior Data Engineer          44692
Senior Data Scientist         37076
Senior Data Analyst           29289
Machine Learning Engineer     14106
Cloud Engineer                12346
Name: count, dtype: int64
```


**With Matplotlib:**

```python
plt.bar(job_counts.index, job_counts) 
plt.show()
```

**Output:**

<p align="center"><img src="assets/26_series_matplotlib.png" alt="series matplotlib"></p>

**The same chart with Pandas:**

```python
job_counts.plot(kind='bar')
plt.show()
```

**Output:**

<p align="center"><img src="assets/27_series_pandas.png" alt="series pandas"></p>

**Matplotlib labeling functions work on Pandas plots too:**

```python
job_counts.plot(kind='bar')
plt.xlabel('')
plt.ylabel('Count of Postings')
plt.title('Job Postings by Job Title')
plt.xticks(rotation=45, ha='right') 
plt.show()
```

**Output:**

<p align="center"><img src="assets/28_series_pandas_labeled.png" alt="series pandas labeled"></p>

### Plotting a DataFrame

```python
df.plot(x='job_posted_date', y='salary_year_avg', kind='line')
```

**Output:**

```text
<Axes: xlabel='job_posted_date'>
```

<p align="center"><img src="assets/29_df_line.png" alt="df line"></p>

Large DataFrames often need cleaning first. Here we make the date the **index** and sort by it:

```python
# Sort by job posted date
df = df.set_index('job_posted_date')
df.sort_index(inplace=True)
df.head()
```

**Output:** (a preview of the first 5 rows)

```text
                           job_title_short                    job_title  \
job_posted_date                                                           
2022-12-31 06:01:15           Data Analyst  BA/Data Analyst with Oracle   
2022-12-31 06:01:17           Data Analyst             Data Analyst III   
2022-12-31 06:01:32    Senior Data Analyst          Senior Data Analyst   
2022-12-31 06:02:02         Data Scientist               Data Scientist   
2022-12-31 06:02:12  Senior Data Scientist        Senior Data Scientist   

                        job_location                job_via job_schedule_type  \
job_posted_date                                                                 
2022-12-31 06:01:15       Irving, TX   via Big Country Jobs         Full-time   
2022-12-31 06:01:17  San Antonio, TX              via BeBee         Full-time   
2022-12-31 06:01:32      Chicago, IL              via BeBee         Full-time   
2022-12-31 06:02:02     New York, NY            via Monster         Full-time   
2022-12-31 06:02:12   Marysville, OH  via My Stateline Jobs         Full-time   

                     job_work_from_home          search_location  \
job_posted_date                                                    
2022-12-31 06:01:15               False     Texas, United States   
2022-12-31 06:01:17               False     Texas, United States   
2022-12-31 06:01:32               False  Illinois, United States   
2022-12-31 06:02:02               False  New York, United States   
2022-12-31 06:02:12               False  New York, United States   

                     job_no_degree_mention  job_health_insurance  \
job_posted_date                                                    
2022-12-31 06:01:15                  False                 False   
2022-12-31 06:01:17                  False                  True   
2022-12-31 06:01:32                   True                 False   
2022-12-31 06:02:02                  False                  True   
2022-12-31 06:02:12                  False                 False   

                       job_country salary_rate  salary_year_avg  \
job_posted_date                                                   
2022-12-31 06:01:15  United States        None              NaN   
2022-12-31 06:01:17  United States        None              NaN   
2022-12-31 06:01:32  United States        None              NaN   
2022-12-31 06:02:02  United States        None              NaN   
2022-12-31 06:02:12  United States        None              NaN   

                     salary_hour_avg                     company_name  \
job_posted_date                                                         
2022-12-31 06:01:15              NaN   LTI - Larsen & Toubro Infotech   
2022-12-31 06:01:17              NaN              Superior HealthPlan   
2022-12-31 06:01:32              NaN  Quantum World Technologies Inc.   
2022-12-31 06:02:02              NaN                       Afficiency   
2022-12-31 06:02:12              NaN                            Rudis   

                                                            job_skills  \
job_posted_date                                                          
2022-12-31 06:01:15                                   ['sql', 'excel']   
2022-12-31 06:01:17                                   ['sql', 'excel']   
2022-12-31 06:01:32  ['sql', 't-sql', 'mongo', 'python', 'java', 'o...   
2022-12-31 06:02:02  ['sql', 'r', 'python', 'java', 'kotlin', 'matl...   
2022-12-31 06:02:12                ['sql', 'r', 'tableau', 'power bi']   

                                                       job_type_skills  
job_posted_date                                                         
2022-12-31 06:01:15  {'analyst_tools': ['excel'], 'programming': ['...  
2022-12-31 06:01:17  {'analyst_tools': ['excel'], 'programming': ['...  
2022-12-31 06:01:32  {'analyst_tools': ['tableau', 'alteryx', 'ssis...  
2022-12-31 06:02:02  {'analyst_tools': ['tableau'], 'libraries': ['...  
2022-12-31 06:02:12  {'analyst_tools': ['tableau', 'power bi'], 'pr...
```

Now the x-axis comes from the index automatically:

```python
df.plot(y='salary_year_avg', kind='line')
```

**Output:**

<p align="center"><img src="assets/30_df_sorted.png" alt="df sorted"></p>

| Pandas | Matplotlib equivalent |
|---|---|
| `s.plot(kind='bar')` | `plt.bar(s.index, s)` |
| `s.plot(kind='barh')` | `plt.barh(s.index, s)` |
| `df.plot(x='a', y='b', kind='line')` | `plt.plot('a', 'b', data=df)` |

### Common Pandas Plot Types

`kind=` can be `"line"`, `"bar"`, `"barh"`, `"hist"`, `"scatter"`, or `"box"`. You can still customize the result with Matplotlib.

### Line Plot from Pandas

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 7 - Pandas Line Plot
# =====================================

monthly_revenue.plot(
    kind="line",
    figsize=(10, 4),
    marker="o",
    title="Monthly Revenue Using Pandas"
)

plt.xlabel("Month")
plt.ylabel("Revenue")
plt.grid(True, alpha=0.3)
plt.show()
```

**Output:**

<p align="center"><img src="assets/s45_pandas_line.png" alt="pandas line"></p>

### Bar Plot from Pandas

```python
# =====================================
# Part 7 - Pandas Bar Plot
# =====================================

category_revenue.plot(
    kind="bar",
    figsize=(8, 4),
    title="Revenue by Category Using Pandas"
)

plt.xlabel("Category")
plt.ylabel("Revenue")
plt.xticks(rotation=30)
plt.show()
```

**Output:**

<p align="center"><img src="assets/s46_pandas_bar.png" alt="pandas bar"></p>

### Histogram and Scatter Side by Side

```python
# =====================================
# Part 7 - Pandas Histogram and Scatter
# =====================================

fig, axes = plt.subplots(1, 2, figsize=(12, 4))

df["Customer_Age"].plot(kind="hist", bins=10, ax=axes[0], title="Customer Age")
df.plot(
    kind="scatter",
    x="Unit_Price",
    y="Revenue",
    ax=axes[1],
    title="Unit Price vs Revenue"
)

plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s47_pandas_hist_scatter.png" alt="pandas hist scatter"></p>

### Practice

**Question:** Use the Pandas `.plot()` method to create a horizontal bar chart showing total revenue by city.

**Expected Output:** A horizontal bar chart with cities and their total revenue.

```python
# Write your answer here
```

[Back to contents](#toc)

---

# Section 5: Project and Review

<a id="lproj"></a>

---
## 15. Project: Sales Dashboard

### Business Scenario

You are a Data Analyst working for a retail company. The management team wants a visual overview of sales performance during 2025.

Use the same `df` DataFrame to create a small sales dashboard.

**Required Visualizations**
1. Monthly Revenue Trend.
2. Revenue by Product Category.
3. Top 10 Products by Revenue.
4. Revenue Distribution.
5. Relationship Between Quantity and Revenue.
6. Revenue by City.

**Dashboard Requirements**
- Use an appropriate chart for each business question.
- Add meaningful titles and axis labels.
- Include legends where needed.
- Keep labels readable.
- Arrange the charts in one Figure using subplots.
- Add at least one reference line or annotation.

**Business Insights**
After creating the dashboard, write 3–5 observations based on the charts. Do not describe only what the chart looks like; explain what the information may mean for the business.

### Step 1: Prepare the Metrics

> **Sales dataset:** these examples use the sales `df`. Run [Loading the Sales Dataset](#sales) first.

```python
# =====================================
# Part 8 - Practical Project
# =====================================

# Prepare the metrics
monthly_revenue = (
    df.set_index("Order_Date")
      .resample("MS")["Revenue"]
      .sum()
)
category_revenue = df.groupby("Category")["Revenue"].sum().sort_values()
top_products = df.groupby("Product")["Revenue"].sum().nlargest(10).sort_values()
city_revenue = df.groupby("City")["Revenue"].sum()
```

**Output:** none (this cell only defines variables).

### Step 2: Build the Dashboard

```python
# =====================================
# Part 8 - Build the Sales Dashboard
# =====================================

fig, axes = plt.subplots(3, 2, figsize=(15, 14))

axes[0, 0].plot(monthly_revenue.index, monthly_revenue.values, marker="o")
axes[0, 0].set_title("Monthly Revenue Trend")
axes[0, 0].set_xlabel("Month")
axes[0, 0].set_ylabel("Revenue")
axes[0, 0].tick_params(axis="x", rotation=30)

axes[0, 1].bar(category_revenue.index, category_revenue.values)
axes[0, 1].set_title("Revenue by Category")
axes[0, 1].tick_params(axis="x", rotation=30)

axes[1, 0].barh(top_products.index, top_products.values)
axes[1, 0].set_title("Top 10 Products by Revenue")

axes[1, 1].hist(df["Revenue"], bins=12)
axes[1, 1].set_title("Revenue Distribution")
axes[1, 1].set_xlabel("Revenue")

axes[2, 0].scatter(df["Quantity"], df["Revenue"], alpha=0.7)
axes[2, 0].set_title("Quantity vs Revenue")
axes[2, 0].set_xlabel("Quantity")
axes[2, 0].set_ylabel("Revenue")

axes[2, 1].bar(city_revenue.index, city_revenue.values)
axes[2, 1].set_title("Revenue by City")
axes[2, 1].tick_params(axis="x", rotation=30)

fig.suptitle("Retail Sales Performance Dashboard", fontsize=18)
plt.tight_layout()
plt.show()
```

**Output:**

<p align="center"><img src="assets/s52_retail_dashboard.png" alt="retail dashboard"></p>

> **Note:** the requirements ask for at least one reference line or annotation, and this code does not include one yet. Add this line before `plt.tight_layout()`:
>
> `axes[0, 0].axhline(monthly_revenue.mean(), linestyle="--")`

### Sample Business Insights

1. **Electronics** drives most of the revenue, so its stock and availability matter most. Relying on one category is also a risk.
2. **Laptops** are far ahead of every other product.
3. **Cairo** earns more than twice as much as any other city; the others may have room to grow.
4. Revenue **swings strongly by month** (peaks in June and October), which is worth investigating before planning stock.
5. Most orders are **small**, while a few large ones raise the totals.

### Practice

**Question:** Create one additional chart that answers this question: Which sales channel generated the highest total revenue?

**Expected Output:** A chart comparing total revenue across Online, Store, and Phone channels.

```python
# Write your answer here
```

[Back to contents](#toc)

<a id="l11"></a>

---
## 16. Cheat Sheet, Exercises and Review

| What do you want to do? | Command |
|---|---|
| Show change over time | `plt.plot(x, y)` |
| Compare categories | `plt.bar()` or `plt.barh()` |
| Show percentages | `plt.pie()` |
| See a relationship between two variables | `plt.scatter()` |
| See a distribution | `plt.hist()` |
| Title and axis labels | `plt.title()` `plt.xlabel()` `plt.ylabel()` |
| Grid | `plt.grid()` |
| Legend | `plt.legend()` |
| Save | `plt.savefig("name.png")` |
| Create figure and axes | `fig, ax = plt.subplots()` |
| Compare distributions, find outliers | `plt.boxplot()` |
| Add a note | `plt.annotate()` |
| Reference line | `ax.axhline()` |
| Fix overlapping | `plt.tight_layout()` |
| Display | `plt.show()` |
| Rotate tick labels | `plt.xticks(rotation=45, ha='right')` |
| Plot from pandas | `series.plot(kind='bar')` |
| Count values | `df['col'].value_counts()` |

## Exercises

1. Plot a week of temperatures with a green line and `"o"` markers.
2. Make a bar chart of your monthly expenses with a title and horizontal grid lines.
3. Make a pie chart of how you spend your day and explode the largest slice.
4. Draw a scatter plot of **phone hours** vs. **sleep hours** using your own numbers. What kind of correlation is it?
5. Generate 500 random numbers and compare `bins=10` and `bins=40` side by side with `subplots`.
6. **Real data:** graph the salary (`salary_year_avg`) by `job_title_short` as a horizontal bar chart, ordered from highest to lowest, with a title and axis labels.

<details>
<summary><b>Show the solution of exercise 6</b></summary>

<br>

**Step 1: load the data** (see [Loading the Jobs Dataset](#data)).

**Step 2: get the median salary per job title**

> **Median or mean?** The question says "average", but the solution uses the **median**. Salaries are usually skewed: a few very high earners pull the mean up, so the median describes most people better.

```python
# Median salary by job title
job_salary = df.groupby('job_title_short')['salary_year_avg'].median().sort_values()
job_salary
```

**Output:**

```text
job_title_short
Business Analyst              85000.0
Cloud Engineer                90000.0
Data Analyst                  90000.0
Software Engineer             99150.0
Machine Learning Engineer    106000.0
Senior Data Analyst          111175.0
Data Engineer                125000.0
Data Scientist               128000.0
Senior Data Engineer         147500.0
Senior Data Scientist        155000.0
Name: salary_year_avg, dtype: float64
```

**Step 3: plot the chart.** Sorting ascending puts the highest salary at the **top** of a horizontal bar chart.

```python
# Plot the chart 
job_salary.plot(kind='barh')

# Customize the chart 
plt.xlabel('Salary ($USD)')
plt.ylabel('')
plt.title('Median Salary by Job Title')

# Show the bar chart 
plt.show()
```

**Output:**

<p align="center"><img src="assets/31_exercise_salary.png" alt="exercise salary"></p>

**Conclusion:** Senior Data Scientist has the highest median salary ($155,000) and Business Analyst the lowest ($85,000).

</details>

## Final Review: 5 Questions

**1. Which chart is generally suitable for showing a trend over time?**

<details><summary>Show answer</summary>

A **line plot**.

</details>

**2. What is the difference between a Figure and an Axes?**

<details><summary>Show answer</summary>

The **figure** is the whole canvas; an **axes** is one plotting area inside it.

</details>

**3. When would you use a histogram instead of a bar chart?**

<details><summary>Show answer</summary>

A histogram shows the distribution of **numbers** in intervals; a bar chart compares **categories**.

</details>

**4. What is the purpose of `plt.tight_layout()`?**

<details><summary>Show answer</summary>

It adjusts spacing to reduce overlapping elements.

</details>

**5. How can you save a Matplotlib Figure as an image?**

<details><summary>Show answer</summary>

With `fig.savefig("name.png")`.

</details>

---

<div align="center">

**If this repo helped you, give it a star**

Made with `plt.show()`

</div>

