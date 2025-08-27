# 🌺 Iris Dataset EDA

This repository contains an **Exploratory Data Analysis (EDA)** on the classic **Iris dataset**, one of the most well-known datasets in machine learning and statistics.  
The Iris dataset consists of measurements of iris flowers (sepal length, sepal width, petal length, petal width) from three different species.

---

## 📊 Dataset
- **Source**: Built-in dataset available in **Seaborn** (`sns.load_dataset("iris")`)
- **Features**:
  - `sepal_length` — Length of the sepal (cm)
  - `sepal_width` — Width of the sepal (cm)
  - `petal_length` — Length of the petal (cm)
  - `petal_width` — Width of the petal (cm)
  - `species` — Species of iris (`setosa`, `versicolor`, `virginica`)

---

## 🔍 Analysis Performed
- Dataset overview & summary statistics
- Distribution of each feature (histograms, KDE plots)
- Pairwise feature comparison (pairplots, scatterplots)
- Correlation analysis (heatmap)
- Class separation between iris species
- Boxplots and violin plots for comparing species characteristics

---

## 📈 Key Insights
- **Setosa** species is clearly separable from the other two based on petal length and width.  
- **Versicolor** and **Virginica** overlap more, making them harder to distinguish using simple plots.  
- Strong correlation exists between `petal_length` and `petal_width`.  

---

## 🛠️ Tech Stack
- **Python**
- **Pandas** → Data manipulation  
- **NumPy** → Numerical operations  
- **Seaborn / Matplotlib** → Data visualization  
- **Jupyter Notebook** → Interactive analysis  

---
