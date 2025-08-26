# 📊 Tech Layoffs Data Cleaning with MySQL

This project demonstrates **data cleaning and preprocessing** using **MySQL** on a real-world dataset of company layoffs. The dataset contains information about layoffs across different industries, countries, and company stages.

The main goal of this project is to transform a raw dataset into a clean, analysis-ready table that can be used for further exploration or visualization.

---

## 🔹 Dataset Overview

* **Rows:** 2,361
* **Columns:** 9
* **Features:**
  * `company` – Name of the company
  * `location` – City/region of the company
  * `industry` – Industry sector
  * `total_laid_off` – Number of employees laid off
  * `percentage_laid_off` – Proportion of workforce laid off
  * `date` – Layoff date
  * `stage` – Company stage (e.g., Post-IPO, Series B, Acquired, etc.)
  * `country` – Country of operation
  * `funds_raised_millions` – Funds raised in millions

---

## 🔹 Cleaning Steps in MySQL

The cleaning process focused on ensuring  **data quality and consistency** :

1. **Handling Missing Values** – Identified and treated missing values in `industry`, `total_laid_off`, `percentage_laid_off`, `stage`, and `funds_raised_millions`.
2. **Removing Duplicates** – Dropped duplicate rows to ensure uniqueness.
3. **Standardizing Data Formats** – Converted `date` into proper SQL `DATE` format.
4. **Data Normalization** – Standardized industry names and country fields to ensure consistency.
5. **Outlier Checks** – Reviewed extreme values in `funds_raised_millions` and `percentage_laid_off`.

---

## 🔹 Tools & Skills Demonstrated

* **MySQL** – Data wrangling and transformation
* **SQL Queries** – Cleaning, filtering, type conversion, handling NULLs
* **Data Quality Checks** – Ensuring reliable and analysis-ready datasets

---

## 🔹 Key Learnings

* Importance of cleaning raw data before analysis.
* Practical experience in SQL-based preprocessing.
* Exposure to a real-world dataset covering global layoffs in tech and related industries.

---

## 🔹 How to Use

1. Clone this repository:
   <pre class="overflow-visible!" data-start="2428" data-end="2512"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span>clone</span><span> https://github.com/your-username/mysql-data-cleaning.git
   </span></span></code></div></div></pre>
2. Import the dataset (`layoffs.csv`) into MySQL.
3. Run the SQL scripts provided in the `scripts/` folder.
4. Query the cleaned table for insights and analysis.

---

## 🔹 Future Work

* Perform exploratory data analysis (EDA) on cleaned data.
* Build dashboards (Tableau/Power BI) to visualize global layoffs trends.
* Use Python for further preprocessing and predictive modeling.

---

✨ *This project highlights practical  **data cleaning with MySQL** , a crucial skill in any data science or analytics workflow.*
