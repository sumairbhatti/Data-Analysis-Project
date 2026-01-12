5. Data Analysis Project

Skills shown: pandas, visualization
Example Ideas:

Analyze Netflix / Spotify / Kaggle datasets

Sales trend analysis
Features:

Clean messy data

Charts using matplotlib/seaborn
Extensions:

Interactive dashboard with Streamlit
Date,Product,Quantity,Price
2024-01-01,Pen,10,1.5
2024-01-02,Notebook,5,3.0
2024-01-03,Pen,7,1.5
2024-01-04,Pencil,20,0.5
2024-01-05,Notebook,3,3.0
import matplotlib.pyplot as plt

# Bar chart
sales_by_product.plot(kind="bar", title="Sales by Product")
plt.xlabel("Product")
plt.ylabel("Total Sales")
plt.show()
# Total sales
total_sales = df["Total"].sum()
print("Total Sales:", total_sales)

# Sales by product
sales_by_product = df.groupby("Product")["Total"].sum()
print("\nSales by Product:")
print(sales_by_product)
import matplotlib.pyplot as plt

# Bar chart
sales_by_product.plot(kind="bar", title="Sales by Product")
plt.xlabel("Product")
plt.ylabel("Total Sales")
plt.show()
pandas
matplotlib
