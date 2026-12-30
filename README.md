# Retail Sales Analysis SQL Project

## Project Overview

**Project Title**: Retail Sales Analysis
**Level**: Beginner
**Database**: 'cool_database'

I did this project to learn SQL skills and techniques typically used by data analysts to explore, clean, and analyse retail sales data. The project involved setting up a retail sales database, performing exploratory data analysis (EDA) and answering specific business questions through SQL queries.

## Objectives

1. **Setting up a retail sales database**: Creating and populating a retail sales database with the provided sales data.
2. **Data Cleaning**: Identifying and removing any records with missing or null values. 
3. **Exploratory Data Analysis (EDA)**: Performing basic exploratory data analysis to understand the dataset.
4. **Business Analysis**: Using SQL to answer specific business questions and derive insights from the sales data.

## Project structure

### 1. Database Setup

- **Database Creation**: The project starts by creating a database names 'cool_database'.
- **Table Creation**: A table named 'retail_sales' us created to store the sales data. The table structure includes columns for transaction ID, sale date, sale time, customer ID, gender, age, product category, quantity sold, price per unit, cost of goods sold (COGS), and total sale amount.

```sql
CREATE DATABASE cool_database;

CREATE TABLE retail_sales
(
    transactions_id	INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id	INT,
    gender VARCHAR(15),
    age	INT,
    category VARCHAR(15),	
    quantiy	INT,
    price_per_unit FLOAT,	
    cogs FLOAT,
    total_sale FLOAT
 );
```

### 2. Data Exploration and Cleaning
- **Record Count**: Determine the total number of records in the dataset.   
- **Customer Count**: Find out how many unique customers are in the dataset.
- **Category Count**: Identify all unique product categories in the dataset.
- **Null Value Check**: Check for any null values in the dataset and delete records with missing data.

```sql
SELECT COUNT(*) FROM retail_sales;
SELECT COUNT(DISTINCT customer_id) FROM retail_sales;
SELECT DISTINCT category FROM retail_sales;

SELECT * FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;

DELETE FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;
```

### 3. Data Analysis & Findings
The following SQL queries answer specific business questions;

Q1. **Write a SQL query to retrieve all columns for sales made on '2022-11-05'**:
```
SELECT * FROM retail_sales
    WHERE sale_date = '2022-11-05';
```

Q2. **Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold is more than 3 in the month of Nov-2022**:
```
SELECT *
FROM retail_sales 
WHERE 
    category = 'Clothing' 
    AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
    AND quantiy > 3;
```

Q3. **Write a SQL query to calculate the total sales (total_sale) for each category**:
```
SELECT  
    category, 
    SUM(total_sale) as t_sale_per_category,
    COUNT(*) as total_orders
FROM retail_sales
GROUP BY category;
```

Q4. **Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category**:
```
SELECT category,
    ROUND(AVG(age), 2) as avg_age
FROM retail_sales
WHERE category = 'Beauty'; 
```

Q5. **Write a SQL query to find all transactions where the total_sale is greater than 1000**:
```
SELECT *
FROM retail_sales
WHERE total_sale > 1000; 
```

Q6. **Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category**:
```
SELECT COUNT(transactions_id),
    gender,
    category
FROM retail_sales
GROUP BY gender, category;
```

Q7. **Write a SQL query to calculate the average sale for month. Find out the best selling month in each year**:
```
SELECT
    YEAR(sale_date) as year,
    MONTH(sale_date) as month,
    AVG(total_sale) AS avg_sale_per_month
FROM retail_sales
GROUP BY year, month
ORDER BY year, month;
```

Q8. **Write a SQL query to find the top 5 customers based on the highest total sales**:
```
SELECT customer_id, 
    SUM(total_sale) as sum_sale
FROM retail_sales
GROUP BY customer_id
ORDER BY sum_sale DESC
LIMIT 5;
```

Q9. **Write a SQL query to find the number of unique customers who purchased items from each category**:
```
SELECT 
    category,
    COUNT(DISTINCT(customer_id)) as number_of_unique_customers
FROM retail_sales
GROUP BY category
```

Q10. **Write a SQL query to create each shift and number of orders (Example Morning < 12, Afternoon between 12 and 17 (both included), Evening > 17)**:
```
SELECT
    CASE
        WHEN HOUR(sale_time) < 12 THEN 'Morning'
        WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
        ELSE 'Evening'
    END as shift,
    COUNT(*) as orders
FROM retail_sales
GROUP BY shift
```
