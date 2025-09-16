# Supply Chain & Financial Analysis: A Case Study in SAP ERP, Excel Modeling, and SQL

### **Executive Summary**
In this project, I walk through a simulated business scenario where I applied my technical skills to drive a company's success. Using SAP ERP to extract critical data, Excel modeling to uncover key insights, and SQL to demonstrate a scalable approach, I untangled complex financial and supply chain challenges. This case study details how I identified a clear path to profitability and showcases my ability to connect technical skills directly to business outcomes.
### **SAP ERP: Business Process Management and Data Extraction**
In a simulated business environment, I used the SAP ERP system as the central platform for managing and monitoring key business processes. My primary focus was on using specific transaction codes to extract raw data, which I then used for detailed financial and supply chain analysis.

ZCOOIS (Production Schedule Report): This transaction code was my primary tool for production monitoring. It provided real-time data on all manufacturing orders. By tracking key metrics, such as target and confirmed quantities for each material description, I was able to assess and improve our production efficiency.

ZVA05 (Sales Order Report): I used this report to pull a record of all sales orders. It included columns like Material, Quantity, Price, and Cost, and served as the foundation for my financial analysis. I exported this data to Excel to calculate profitability and identify sales trends.

ZCK11 (Product Costing): To determine the profitability of each product, I utilized product costing data. This information provided the unit cost for each material. By pairing the cost data with the sales prices from the ZVA05 report, I was able to determine which is the cash cow through margin analysis in Excel.

A screenshot of an SAP report, showing a production schedule. 
<img width="673" height="702" alt="image" src="https://github.com/user-attachments/assets/93589778-acb6-4a3c-96ff-d4bfc642aecc" />

### **Excel Modeling: Data-Driven Analysis and Strategic Recommendations**### **Excel Modeling: Data-Driven Analysis and Strategic Recommendations**
My primary tool was the PivotTable, which I used to summarize and analyze the extensive sales order data. The process involved:

Margin Analysis: I first calculated the margin per unit for each product by subtracting the unit cost from the price in the sales order data. I then used a pivot table to aggregate these values, providing a clear overview of product profitability.

Sales Volume vs. Margin: A table that shows total Sales Volume (Qty) and the average Margin per Unit for each product, which allows me to determine our most successful products.

Through this analysis, I made several key findings that directly influenced our strategy:

The data shows that EE-F14 (1 kg Raisin Muesli) and EE-F16 (1 kg Mixed Fruit Muesli) were our "cash cows." They consistently delivered both high sales volumes and strong profit margins.
Although EE-F15 had the highest margin, its low sales volume limited its overall impact.

An Excel pivot table summarizing sales data.
<img width="394" height="248" alt="image" src="https://github.com/user-attachments/assets/8687c155-cf0e-448d-bcf4-bf101c4c985b" />

### **SQL: Connecting to the Database**

In a real-world scenario, I would use SQL to query the database directly. Here is an example of the query I would write to get total sales volume and average price for each product:

```sql
SELECT
    "Material Description",
    SUM(Qty) AS "Total Sales Volume",
    AVG(Price) AS "Average Price"
FROM
    "Sales Order Data"
GROUP BY
    "Material Description"
ORDER BY
    "Total Sales Volume" DESC;
