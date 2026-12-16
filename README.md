# Retail RFM segmentation — personal project on the public UCI Online Retail dataset
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

A personal project on the public UCI Online Retail dataset. The figures below describe that dataset only and can be recalculated from the files in this repo. No revenue opportunity or business result is claimed.

## **Dashboard**
Interactive Tableau dashboard of the charts below (linked [here](https://public.tableau.com/views/RetailAnalyticsDashboard_17463450746120/RetailAnalyticsDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)).

![Retail Analytics Dashboard](Visualizations/Retail%20Analytics%20Dashboard.png)

## **What was done**
- **SQL**: data cleaning and preparation (MySQL)
- **R**: exploratory analysis, market-basket analysis (`arules` package) and RFM segmentation
- **Tableau**: dashboard and charts

## **Tools**
- **SQL (MySQL Workbench)**: data cleaning and preparation
- **R (RStudio)**: exploratory analysis, market-basket analysis and RFM segmentation
- **Tableau**: dashboard
- **GitHub**: documentation and version control

---

## **Data**
- Cleaned over **540K raw rows** of retail line items and kept December 2010 to November 2011
- Removed cancelled orders, rows with missing critical fields, outliers and duplicates
- Created additional fields: `InvoiceYearMonth`, `TotalSpent`, `RFM Group` and `ProductBundle`

## **Method**
1. Cleaned the data in SQL and exported it as a .csv file
2. Explored it in R, then ran the market-basket analysis and the RFM segmentation
3. Exported the results for Tableau and built the dashboard

---

## **Charts**

### **1. Monthly Revenue Trend**
November 2011 is the month with the highest revenue: **£1.05M**.

![Monthly Revenue Trend](Visualizations/Monthly%20Revenue%20Trend.png)

### **2. Product Bundles (Top 5)**
The five product rules seen in the most invoices (by count), all Regency teacup sets.

![Product Bundles](Visualizations/Product%20Bundles.png)

### **3. Regional Bundle Sales**
The *UK* has the highest bundle sales by far.

![Regional Bundle Sales](Visualizations/Regional%20Bundle%20Sales.png)

Bundle sales only, in the 10 countries with the highest revenue. Japan and Sweden, both in the top 10, bought no bundled products, so 8 countries show.

### **4. Volume vs. Revenue**
The ten products with the highest revenue, with their units sold; *Regency Cakestand* leads revenue.

![Volume vs. Revenue](Visualizations/Volume%20vs.%20Revenue.png)

### **5. RFM Segments**
Customers in 6 groups (for example Champions, At Risk) by **Recency, Frequency and Monetary** scores.

![RFM Segments](Visualizations/RFM%20Segments.png)

### **6. Top 3 Products in Peak Month**
The three products with the highest revenue in November 2011: *Rabbit Night Light*, *Paper Chain Kit* and *Regency Cakestand*.

![Top 3 Products in Peak Month](Visualizations/Sheet%20Top%203%20Peak%20Month%20Products.png)

---

## **Findings in this dataset**
- **63.8%** of customers made more than one purchase
- **Top month by revenue:** November 2011 (**£1.05M**)
- **Top product by volume:** World War 2 Gliders (**52,956 units**)
- **Top product by revenue:** Regency Cakestand (**£137,707**)
- **Champions** (910 customers) spent £5.4K each on average over the 12 months
- **Strongest product pair:** lift 41.5 for one product pair, in 248 of 17,440 invoices, confidence 0.80 (`arules`, section 9 of the .Rmd file)

## **What the method could be used for**
Ideas to test, not results: offers for product pairs that are often bought together, and different messages for different RFM groups.

---

## **How to repeat it**
#### SQL (MySQL Workbench)
- Run `01_import_data.sql` to set up the database, create the base table and load the raw .csv file
- Run `02_clean_data.sql` to clean and standardize the data
- Run `03_finalize_and_export.sql` to export the cleaned dataset
#### R (RStudio)
- Put the exported .csv next to `EDA & Advanced Analysis.Rmd` and run the .Rmd file
#### Tableau
- Open `Retail Analytics Dashboard.twbx`, or connect to `online_retail_viz_ready.csv`, `rfm_summary.csv` and `filtered_rules.csv`

---

## **References**
- UCI Machine Learning Repository: Online Retail dataset (linked [here](https://archive.ics.uci.edu/dataset/352/online+retail))
- `arules` R package for association rules
