# 🚗 Uber Ride Data Analysis

This project focuses on analyzing Uber rides data to understand ride patterns, distances traveled, ride purposes, and category preferences. The goal is to clean, explore, and visualize ride data to extract meaningful insights about ride behavior over time.

---

## 🧠 Objectives

* Load and clean Uber rides dataset.
* Convert and manipulate date-time information.
* Analyze ride patterns by category, purpose, and time of day.
* Visualize monthly and daily ride trends.
* Explore ride distance distributions.
* Extract insights and correlations from the data.

---

## 📂 Dataset Information

The dataset (`UberDataset.csv`) contains the following key information:

* **START_DATE**: Timestamp of when the ride started.
* **END_DATE**: Timestamp of when the ride ended.
* **MILES**: Distance traveled in miles.
* **CATEGORY**: Type of Uber ride (e.g., UberX, UberPool).
* **PURPOSE**: Purpose of the ride (Business, Personal, etc.).

> Missing values in the **PURPOSE** column are handled, and duplicate or null entries are removed during preprocessing.

---

## 🛠️ Tools & Libraries Used

* **Python** – Main programming language
* **Pandas** – Data cleaning, manipulation, and analysis
* **NumPy** – Numerical operations
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-learn** – Encoding categorical variables
* **Jupyter Notebook / VS Code** – Code execution environment

---

## ⚙️ Steps in Analysis

1. **Data Cleaning**: Handling missing values, removing duplicates, and converting date-time columns.
2. **Feature Engineering**: Extracting date, hour, day of week, month, and categorizing rides into Morning, Afternoon, Evening, or Night.
3. **Exploratory Data Analysis (EDA)**:

   * Count of rides by category and purpose.
   * Analysis of rides by time of day.
   * Monthly trends and maximum distance analysis.
   * Distribution of ride distances using boxplots and histograms.
   * Correlation analysis of numeric features.
4. **Insights Extraction**: Identifying popular ride categories, peak times, and ride distance patterns.

---

## 📊 Results & Observations

* Most rides occur in specific categories and during particular times of the day.
* Monthly analysis reveals peaks in ride distances.
* Short-distance rides are more common, as seen in distance distribution.
* Correlation analysis helps identify relationships between ride distance, time, and other features.

---

## 📈 Future Enhancements

* Integrate real-time Uber data using APIs.
* Add predictive modeling for ride demand or distance.
* Build interactive dashboards using Plotly or Streamlit.

---

## 🧑‍💻 Author

**Kushal Kumar** – Data Science Enthusiast

* Passionate about data analysis, visualization, and extracting insights.
* [LinkedIn](https://www.linkedin.com/in/kushal-kumar/) | [Email](mailto:your.email@example.com)
