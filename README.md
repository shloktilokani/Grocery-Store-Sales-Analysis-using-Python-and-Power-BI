
# Grocery Store Sales Analysis using Python and Power BI

![Dashboard Demo](Res/recording.gif)

## Introduction

This project explores transactional sales data from a grocery store using a combination of Python scripting and Power BI visualization. The primary goal is to identify the most frequently purchased items, visualize their distribution, and present key insights in an interactive dashboard.

As a beginner exploring Power BI and Python integration, this project showcases how Python can be used to perform basic analysis while Power BI brings the insights to life visually.

## Dataset Overview

The dataset contains the following columns:

- `Member_number`: Unique identifier for each customer
- `Date`: Transaction date
- `itemDescription`: Name of the item purchased

Sample Records:

```...
Member_number, Date, itemDescription  
1808, 21-07-2015, tropical fruit  
2552, 05-01-2015, whole milk  
2300, 19-09-2015, pip fruit  
```

## Python-Based Analysis

Python was used inside Power BI through the **“Run Python Script”** option in Power Query to analyze item popularity.

### 🔹 Key Visuals Created

#### 1. Horizontal Bar Chart – Top 10 Grocery Items

Displays the top 10 most frequently purchased items using Seaborn.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Count the top items
item_counts = dataset['itemDescription'].value_counts().reset_index()
item_counts.columns = ['item', 'count']
top_items = item_counts.head(10)

# Horizontal bar plot
plt.figure(figsize=(10, 6))
sns.barplot(data=top_items, x='count', y='item', palette='viridis')
plt.title("Top 10 Most Purchased Grocery Items")
plt.xlabel("Count")
plt.ylabel("Item")
plt.tight_layout()
plt.show()
```

#### 2. Pie Chart – Share of Top 5 Items

```python
import matplotlib.pyplot as plt

# Get top 5 items from previous count
top5 = item_counts.head(5)

# Pie chart
plt.figure(figsize=(6, 6))
plt.pie(top5['count'], labels=top5['item'], autopct='%1.1f%%', startangle=140)
plt.title("Top 5 Grocery Items – Share (%)")
plt.tight_layout()
plt.show()
```

#### 3. Word Cloud – Most Frequent Items

```python
from wordcloud import WordCloud
import matplotlib.pyplot as plt

# Combine item names into a single string
text = " ".join(dataset['itemDescription'])

# Generate the word cloud
wordcloud = WordCloud(width=800, height=400, background_color='white').generate(text)

# Display
plt.figure(figsize=(10, 5))
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis("off")
plt.title("Popular Grocery Items – Word Cloud")
plt.tight_layout()
plt.show()
```

## Tools Used

- **Python**: Data analysis and scripting  
- **pandas**: Basic transformation  
- **matplotlib** / **seaborn**: Visual generation  
- **wordcloud**: Word cloud rendering  
- **Power BI**: Dashboard and interactive visuals  

## How Python Was Used in Power BI

In Power BI:

1. Go to `Home → Transform Data`
2. In Power Query Editor, click `Home → Run Python Script`
3. Paste the following Python code:

```python
# 'dataset' is the input table from Power BI
import pandas as pd

item_counts = dataset['itemDescription'].value_counts().reset_index()
item_counts.columns = ['item', 'count']
top_items = item_counts.head(10)
top_items
```

This returns a new table containing the top items and their purchase frequency, which was used in visualizations.
"# Grocery-Store-Sales-Analysis-using-Python-and-Power-BI" 
