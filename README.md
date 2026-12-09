<div align="center">

# 🛒 Zepto Inventory — SQL Data Analysis

**Exploring, cleaning and analysing 3,732 product listings from Zepto, India’s quick-commerce app, using MySQL.**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-EDA%20%26%20Analysis-6D35D9?style=for-the-badge)
![MySQL Workbench](https://img.shields.io/badge/MySQL%20Workbench-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)

[📑 Presentation (PDF)](Zepto%20E-commerce%20SQL%20Data%20Analysis.pdf) &nbsp;·&nbsp;
[🧾 SQL script](Zepto_SQL_data_analysis.sql) &nbsp;·&nbsp;
[📊 Dataset](zepto_v2.csv)

</div>

---

## 📌 Contents

- [Project overview](#-project-overview)
- [Results at a glance](#-results-at-a-glance)
- [Data-quality finding](#-data-quality-finding)
- [Dataset](#-dataset)
- [Workflow](#-workflow)
- [Business questions and insights](#-business-questions-and-insights)
- [Key takeaways](#-key-takeaways)
- [How to run it](#%EF%B8%8F-how-to-run-it)
- [Repository structure](#%EF%B8%8F-repository-structure)
- [Credits](#-credits)

---

## 🎯 Project overview

This project works the way an analyst at an e-commerce or retail company would: take a messy inventory export, make it trustworthy, and answer the questions a category team asks.

| Step | What happens |
| :--- | :--- |
| 🏗️ **Set up** | Create a typed MySQL table and import the CSV |
| 🔍 **Explore** | Check row counts, nulls, categories, stock status and repeated products |
| 🧹 **Clean** | Remove zero-price listings and convert prices from paise to rupees |
| 📊 **Analyse** | Answer 8 business questions on discounts, stock, revenue, value and weight |

---

## 📈 Results at a glance

<table>
<tr>
<td align="center"><h3>3,732</h3>SKU rows</td>
<td align="center"><h3>14</h3>categories</td>
<td align="center"><h3>0</h3>missing values</td>
<td align="center"><h3>453</h3>out of stock (12.1%)</td>
<td align="center"><h3>7.62%</h3>average discount</td>
</tr>
</table>

---

## 🔍 Data-quality finding

> [!IMPORTANT]
> **52% of the rows are copies.** Nine of the 14 category labels come in groups whose rows are identical, so the 3,732 rows hold only **1,801 unique listings**.
> Any total by category counts the same stock two or three times: estimated revenue is **₹22.4 lakh** as queried, but **₹10.6 lakh** once the copies are removed.

| Identical category groups | Rows in each |
| :--- | :---: |
| Munchies = Cooking Essentials | 514 |
| Packaged Food = Chocolates & Candies = Ice Cream & Desserts | 388 |
| Personal Care = Paan Corner | 344 |
| Beverages = Dairy, Bread & Batter | 129 |

Only Fruits & Vegetables, Meats, Fish & Eggs, Biscuits, Health & Hygiene, and Home & Cleaning have products of their own.

> [!NOTE]
> Some weights are also wrong. Vicks Cough Drops (₹20) and a 20-stick dhoop pack (₹28) are both listed at 1,160 g, which puts them near the top of the price-per-gram “best value” list.

---

## 📁 Dataset

- **Source:** [Zepto Inventory Dataset on Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset/data?select=zepto_v2.csv), scraped from Zepto’s product listings
- **Grain:** one row per SKU (stock-keeping unit). The same product can appear in several pack sizes, discounts or categories, just like a real catalogue.

| Column | Type | Description |
| :--- | :--- | :--- |
| `sku_id` | `SERIAL PRIMARY KEY` | Unique ID for each listing (added key) |
| `category` | `VARCHAR(120)` | Product category, e.g. Fruits & Vegetables |
| `name` | `VARCHAR(150) NOT NULL` | Product name as shown in the app |
| `mrp` | `NUMERIC(8,2)` | Maximum retail price (paise, converted to ₹) |
| `discountPercent` | `NUMERIC(5,2)` | Discount on MRP, in % |
| `availableQuantity` | `INTEGER` | Units in stock |
| `discountedSellingPrice` | `NUMERIC(8,2)` | Price after discount (paise, converted to ₹) |
| `weightInGms` | `INTEGER` | Pack weight in grams |
| `outOfStock` | `BOOLEAN` | `TRUE` when the SKU can’t be ordered |
| `quantity` | `INTEGER` | Units per pack (grams for loose produce) |

---

## 🔧 Workflow

```mermaid
flowchart LR
    A["🏗️ Create table<br/>and import CSV"] --> B["🔍 Explore<br/>the data"]
    B --> C["🧹 Clean<br/>prices"]
    C --> D["📊 Answer 8<br/>business questions"]
```

### 1. Create the table

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

### 2. Import the data

Run this in MySQL Workbench or in the `mysql` client, started from the project folder with `mysql --local-infile=1 -u root -p`:

```sql
LOAD DATA LOCAL INFILE 'zepto_v2.csv'
INTO TABLE zepto
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(category, name, mrp, discountPercent, availableQuantity,
 discountedSellingPrice, weightInGms, @outOfStock, quantity)
SET outOfStock = (@outOfStock = 'TRUE');
```

> [!TIP]
> The CSV stores `outOfStock` as the text `TRUE` / `FALSE`, so the last line turns it into MySQL’s `BOOLEAN` (1 or 0).
> In MySQL Workbench, use the full path to the CSV and add `OPT_LOCAL_INFILE=1` under the connection’s **Advanced → Others**. If the server refuses `LOCAL INFILE`, run `SET GLOBAL local_infile = 1;` once as an admin user.

### 3. Explore

- ✅ Counted the rows (3,732) and checked every column for nulls (none found)
- ✅ Listed the 14 distinct categories
- ✅ Compared in-stock (3,279) and out-of-stock (453) products
- ✅ Found 1,212 product names listed more than once, up to 10 times each

### 4. Clean

```sql
-- Remove listings with an impossible price (1 row: a shoe polish with MRP 0)
DELETE FROM zepto WHERE mrp = 0;

-- Convert paise to rupees (2500 becomes ₹25.00)
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;
```

After cleaning: **3,731 rows**, MRP from **₹10 to ₹2,600**, average MRP **₹156.84**, average selling price **₹141.97**.

---

## 📊 Business questions and insights

| # | Question | Insight |
| :---: | :--- | :--- |
| **Q1** | Top 10 best-value products by discount | The highest discount is **51%**, on 3 Dukes Waffy wafer packs. Another 22 products tie at 50%. |
| **Q2** | High-MRP products that are out of stock | 4 products over ₹300: **Patanjali Cow’s Ghee (₹565)**, MamyPoko Pants XL (₹399), Aashirvaad Multigrain Atta (₹315), Everest Kashmiri Lal Chilli Powder (₹310). |
| **Q3** | Estimated revenue per category | Cooking Essentials and Munchies lead with **₹3.37 lakh each**. Fruits & Vegetables is last at ₹10,846. |
| **Q4** | MRP above ₹500 with under 10% discount | **39 products**, mostly cooking-oil jars, ghee, detergents and hair colour. 20 of them have no discount at all. |
| **Q5** | Top 5 categories by average discount | **Fruits & Vegetables 15.46%**, Meats, Fish & Eggs 11.03%, then three categories tied at 8.32%. |
| **Q6** | Price per gram for packs of 100 g or more | From **₹0.02/g** (salt, onions) to **₹3.67/g** (Indulekha Bhringa Hair Oil). |
| **Q7** | Group products into Low, Medium and Bulk by weight | **1,613 Low** (under 1 kg), 147 Medium (1–5 kg), 22 Bulk (5 kg and over). |
| **Q8** | Total inventory weight per category | Cooking Essentials and Munchies hold **≈1,405 kg each**. Meats, Fish & Eggs hold only 48 kg. |

<details>
<summary><b>🧾 Show the SQL for all 8 questions</b></summary>

```sql
-- Q1. Top 10 best-value products by discount percentage
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;

-- Q2. Products with high MRP but out of stock
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;

-- Q3. Estimated revenue for each category
SELECT category,
       SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue;

-- Q4. Products with MRP above ₹500 and discount below 10%
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 500 AND discountPercent < 10
ORDER BY mrp DESC, discountPercent DESC;

-- Q5. Top 5 categories by average discount percentage
SELECT category,
       ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;

-- Q6. Price per gram for products of 100 g or more
SELECT DISTINCT name, weightInGms, discountedSellingPrice,
       ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;

-- Q7. Group products into Low, Medium and Bulk by weight
SELECT DISTINCT name, weightInGms,
       CASE WHEN weightInGms < 1000 THEN 'Low'
            WHEN weightInGms < 5000 THEN 'Medium'
            ELSE 'Bulk'
       END AS weight_category
FROM zepto;

-- Q8. Total inventory weight per category
SELECT category,
       SUM(weightInGms * availableQuantity) AS total_weight
FROM zepto
GROUP BY category
ORDER BY total_weight;
```

</details>

---

## 💡 Key takeaways

1. **Check the data before trusting totals.** Copied categories double the revenue figure, from ₹10.6 lakh to ₹22.4 lakh.
2. **Restock the staples first.** Ghee, atta, diapers and chilli powder are the high-value products out of stock.
3. **Fresh food carries the deepest discounts.** Fruits & Vegetables average 15.5% off, twice the 7.6% catalogue average.
4. **Premium staples hold their price.** 20 products over ₹500 sell at no discount, which protects margin.

---

## 🛠️ How to run it

1. **Clone the repository**

   ```bash
   git clone https://github.com/Rahul-yaan/zepto-inventory-sql-eda-project.git
   cd zepto-inventory-sql-eda-project
   ```

2. **Create a database** in MySQL (MySQL Workbench or the `mysql` client), for example `CREATE DATABASE zepto_db; USE zepto_db;`.
3. **Run** [`Zepto_SQL_data_analysis.sql`](Zepto_SQL_data_analysis.sql) up to the `CREATE TABLE` statement.
4. **Import** `zepto_v2.csv` as shown in [step 2](#2-import-the-data).
5. **Run the rest of the script** to explore, clean and analyse the data.

---

## 🗂️ Repository structure

```text
zepto-inventory-sql-eda-project/
├── Zepto_SQL_data_analysis.sql              # Table, exploration, cleaning and analysis queries
├── zepto_v2.csv                             # Raw dataset (3,732 rows)
├── Zepto E-commerce SQL Data Analysis.pdf   # Project presentation (18 slides)
├── README.md
└── LICENSE
```

---

## 🙏 Credits

- Based on the [Zepto SQL Data Analyst portfolio project](https://github.com/amlanmohanty/zepto-SQL-data-analysis-project) by **Amlan Mohanty**. [Watch his video walkthrough on YouTube](https://www.youtube.com/watch?v=x8dfQkKTyP0&list=PLAx-M6Di0SisFJ1rv5M_FRHUlGA5rtUf_&index=2).
- Dataset by **palvinder2006** on [Kaggle](https://www.kaggle.com/datasets/palvinder2006/zepto-inventory-dataset).

## 📜 License

Released under the [MIT License](LICENSE). The original copyright belongs to Amlan Mohanty.

---

<div align="center">

Made by [Rahul-yaan](https://github.com/Rahul-yaan) · ⭐ Star this repo if it helped you

</div>
