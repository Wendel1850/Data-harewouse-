# Data-harewouse-
CREATE TABLE fact_sales (
    sales_id INT,
    product_id INT,
    customer_id INT,
    sales_date DATE,
    sales_amount DECIMAL(10, 2)
);

CREATE TABLE dim_product (
    product_id INT,
    product_name VARCHAR(50),
    product_category VARCHAR(50)
);

CREATE TABLE dim_customer (
    customer_id INT,
    customer_name VARCHAR(50),
    customer_address VARCHAR(100)
);
import pandas as pd
import pyodbc

# Conectar ao data warehouse
conn = pyodbc.connect('DRIVER={ODBC Driver 17 for SQL Server};SERVER=my_server;DATABASE=my_database;UID=my_username;PWD=my_password')

# Carregar dados em um dataframe
df = pd.read_csv('sales_data.csv')

# Carregar dados no data warehouse
df.to_sql('fact_sales', conn, if_exists='replace', index=False)
SELECT 
    p.product_name,
    c.customer_name,
    SUM(s.sales_amount) AS total_sales
FROM 
    fact_sales s
JOIN 
    dim_product p ON s.product_id = p.product_id
JOIN 
    dim_customer c ON s.customer_id = c.customer_id
GROUP BY 
    p.product_name,
    c.customer_name
ORDER BY 
    total_sales DESC;
    
