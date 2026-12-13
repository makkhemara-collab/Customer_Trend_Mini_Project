# Customer Shopping Behavior Analysis

End-to-end data analytics mini project analyzing **3,900 customer purchases (18 attributes)** across **Python (`pandas`)**, **PostgreSQL**, **Power BI**, and a stakeholder presentation.

> *Note: This guided hands-on portfolio project was built to practice connecting every stage of a real data analytics workflow—from raw CSV cleaning and relational database ingestion to SQL business querying, interactive BI dashboarding, and executive storytelling.*

---

## Workflow Architecture

![Workflow Architecture](workflow_architecture.png)

---

## Interactive Power BI Dashboard

![Customer Behavior Dashboard](customer_behavior_dashboard.png)

---

## Tech Stack

| Stage | Tools & Technologies |
| :--- | :--- |
| **Data Cleaning & EDA** | Python (`pandas`, `SQLAlchemy`, `psycopg2-binary`), Jupyter Notebook |
| **Database & SQL Analysis** | PostgreSQL (`CTEs`, `CASE`, `FILTER`, `RANK()` window functions) |
| **Visualization & BI** | Power BI Desktop (`customer_behavior_dashboard.pbix`) |
| **Reporting & Presentation** | Microsoft PowerPoint (`Customer-Shopping-Behavior-What-3900-Purchases-Tell-Us.pptx`) |

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `customer_shopping_behavior.csv` | Raw retail dataset (3,900 customer purchase records, 18 columns) |
| `data_cleaning.ipynb` | Python notebook for missing-value imputation, standardization, feature engineering, and PostgreSQL load |
| `10_business_questions.sql` | 10 PostgreSQL analytical queries answering key retail business questions |
| `customer_behavior_dashboard.pbix` | Interactive Power BI dashboard with slicers, KPI cards, and demographic/category breakdowns |
| `customer_behavior_dashboard.png` | High-resolution preview of the Power BI dashboard |
| `workflow_architecture.png` | End-to-end pipeline architecture diagram |
| `Customer-Shopping-Behavior-What-3900-Purchases-Tell-Us.pptx` | 9-slide executive summary deck with insights and recommendations |

---

## End-to-End Pipeline Summary

### 1. Data Cleaning & Feature Engineering (`data_cleaning.ipynb`)
- **Missing Values:** Imputed 37 missing `Review Rating` values using the median rating per product `Category`.
- **Standardization:** Converted all column names to `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
- **Redundancy Check:** Verified `discount_applied` and `promo_code_used` were 100% identical across all 3,900 rows and dropped `promo_code_used`.
- **Feature Engineering:** Created `age_group` via quartile binning (`Young Adult`, `Adult`, `Middle-aged`, `Senior`) and `purchase_frequency_days` mapped from textual purchase frequencies (`Weekly` -> `7`, `Fortnightly` -> `14`, `Monthly` -> `30`, `Quarterly` -> `90`, `Annually` -> `365`).
- **Database Ingestion:** Loaded the cleaned DataFrame into a PostgreSQL `customer` table via `SQLAlchemy`.

### 2. SQL Business Analysis (`10_business_questions.sql`)
Answered 10 core business questions in PostgreSQL:
1. Total revenue by gender
2. Discount users who still spent above the overall average purchase amount
3. Top 5 highest-rated products
4. Average purchase amount comparison: `Standard` vs. `Express` shipping
5. Subscriber vs. non-subscriber customer count, average spend, and total revenue
6. Top 5 products with the highest discount usage percentage
7. Customer loyalty segmentation (`New`, `Returning`, `Loyal`) via CTE + `CASE`
8. Top 3 most-ordered products within each category via `RANK() OVER (PARTITION BY category ...)`
9. Subscription likelihood among repeat buyers (`previous_purchases > 5`)
10. Total revenue contribution by `age_group`

### 3. Power BI Dashboard & Stakeholder Presentation
- Built an interactive Power BI report with slicers for **Subscription Status**, **Gender**, **Category**, and **Shipping Type**.
- Summarized findings and actionable recommendations in a 9-slide presentation (`Customer-Shopping-Behavior-What-3900-Purchases-Tell-Us.pptx`).

---

## Key Findings & Recommendations

### Headline Numbers
- **Dataset Scope:** `3,900` purchases across `18` attributes · **$59.76** average purchase amount · **3.75** average review rating
- **Revenue by Gender:** Male customers generated **$157,890** vs. **$75,191** from female customers
- **Revenue by Age Group:** Young Adults lead at **$62,143**, followed by Middle-aged (**$59,197**), Adults (**$55,978**), and Seniors (**$55,763**)
- **Subscriptions:** Only **27%** (`1,053`) of customers are subscribers (**$59.49** avg spend, **$62,645** total revenue) vs. **73%** (`2,847`) non-subscribers (**$59.87** avg spend, **$170,436** total revenue)
- **Customer Loyalty:** **3,116** loyal customers (over 10 previous purchases); among repeat buyers (>5 previous purchases), **958** subscribe while **2,518** do not
- **Product Highlights:** Top-rated items (`Gloves 3.86`, `Sandals 3.84`, `Boots 3.82`, `Hat 3.80`, `Skirt 3.78`) differ from the most-ordered items (`Jewelry`, `Blouse`, `Pants` at `171` orders each)
- **Discounts & Shipping:** Highest discount rates appear on `Hat` (**50%**), `Sneakers` (**49.66%**), and `Coat` (**49.07%**); **839** discount users still spent above the average purchase. Express shipping averages **$60.48** vs. **$58.46** for Standard

### 5 Business Recommendations
1. **Boost subscriptions** with exclusive member perks to convert the 2,518 non-subscribed repeat buyers.
2. **Reward repeat buyers** through structured loyalty tiers and retention offers.
3. **Review discount policy** on high-discount items (~50% discount rate) to protect profit margins.
4. **Feature top-rated and best-selling products** strategically in marketing campaigns.
5. **Target high-revenue age groups and express-shipping users** with tailored promotions.

---

## How to Run Locally

1. Install Python dependencies:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
2. Create a PostgreSQL database named `customer_behavior`, set your password environment variable, and run `data_cleaning.ipynb`:
   ```bash
   export PGPASSWORD="your_postgres_password"
   jupyter notebook data_cleaning.ipynb
   ```
3. Run the queries in `10_business_questions.sql` against the `customer_behavior` database.
4. Open `customer_behavior_dashboard.pbix` in Power BI Desktop to explore the interactive dashboard.
