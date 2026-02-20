📊 Customer Shopping Behavior Analysis
1. Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories.

The objective is to uncover insights into:

Customer spending patterns

Product performance

Subscription impact

Discount usage behavior

Customer segmentation

The project follows a complete data analytics workflow:
Python (EDA & Cleaning) → SQL (Business Analysis) → Power BI (Dashboard) → Report & Presentation (Gamma PPT)

This project demonstrates strong skills in data cleaning, SQL querying, visualization, and business storytelling.

2. Dataset

Dataset Name: Customer Shopping Behavior Dataset

Key Details:

Rows: 3,900

Columns: 18

Missing Values: 37 values in review_rating

Main Features:

Customer Info: age, gender, location, subscription_status

Purchase Details: item_purchased, category, purchase_amount, season, size, color

Behavior Data: discount_applied, promo_code_used, previous_purchases, frequency_of_purchases, review_rating, shipping_type

3. Tools & Technologies
Tool	Purpose
Python (Pandas, NumPy, Matplotlib, Seaborn)	Data cleaning & EDA
PostgreSQL / MySQL / SQL Server	Business query analysis
Power BI	Interactive dashboard
Gamma	Presentation (PPT creation)
Jupyter Notebook	Development environment
4. Project Steps
Step 1: Data Loading (Python)

Imported dataset using pandas

Checked structure using .info()

Generated summary statistics using .describe()

Step 2: Data Cleaning

Handled missing values in review_rating using median by category

Standardized column names to snake_case

Removed redundant column (promo_code_used)

Verified data consistency

Step 3: Feature Engineering

Created age_group column

Created customer segmentation:

New

Returning

Loyal

Generated additional analytical fields for deeper insights

Step 4: SQL Analysis (PostgreSQL/MySQL/SQL Server)

Key Business Queries:

Revenue by gender

Subscriber vs. non-subscriber comparison

Top 5 products by rating

Shipping type revenue comparison

High-spending discount users

Revenue by age group

Discount-dependent products

Top 3 products per category

Repeat buyers & subscription correlation

5. Dashboard (Power BI)

An interactive Power BI dashboard was built to visualize:

Total Revenue

Average Purchase Amount

Revenue by Gender

Revenue by Age Group

Subscription Impact

Top Products & Categories

Discount Usage Trends

Shipping Type Comparison

The dashboard allows filtering by:

Gender

Age Group

Category

Subscription Status

Shipping Type

6. Results & Insights
Key Findings:

Subscribers generate higher average revenue than non-subscribers

Loyal customers contribute a significant portion of total revenue

Certain products rely heavily on discounts

Express shipping users tend to spend more

Specific age groups drive the majority of revenue

Business Recommendations:

Promote subscription benefits

Implement customer loyalty programs

Optimize discount strategies

Focus marketing on high-value age groups

Highlight top-rated products in campaigns

7. How to Run the Project
1️⃣ Clone Repository
git clone <repository-link>
cd customer-shopping-analysis
2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Run Python EDA Script
python eda_cleaning.py
4️⃣ Load Data into SQL

Connect to PostgreSQL / MySQL / SQL Server

Run provided SQL scripts inside /sql_queries/

5️⃣ Open Power BI File

Open .pbix file in Power BI Desktop

Refresh data connection

📌 Project Deliverables

Cleaned Dataset

Python EDA Notebook

SQL Query Scripts

Power BI Dashboard

Business Report (PDF)

Gamma Presentation (PPT)

👨‍💻 Author

Sishir Kharel
Master’s in Computer Science
