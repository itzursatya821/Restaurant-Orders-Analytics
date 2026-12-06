\# 🍽️ Restaurant Orders \& Revenue Analytics Dashboard



\## 📌 Project Overview



This project focuses on analyzing restaurant orders, revenue, customer behavior, and delivery performance using Microsoft Power BI.



The main objective is to transform raw restaurant data into meaningful business insights through data cleaning, data modeling, DAX calculations, and interactive visualizations.



\## 🛠️ Tools \& Technologies



\- Microsoft Power BI

\- Power Query

\- DAX (Data Analysis Expressions)

\- Microsoft Excel

\- Data Cleaning

\- Data Modeling

\- Data Visualization



\## 📂 Project Structure



```text

Restaurant-Orders-Analytics/

│

├── Dataset/

│   └── Restaurant\_Data.xlsx

│

├── PowerBI/

│   └── Restaurant\_Orders\_Analytics.pbix

│

├── screenshot/

│   └── Dashboard.png

│

└── README.md

```



\## 📊 Dataset Description



The project includes the following tables:



1\. \*\*Customers:\*\* Customer-related information.

2\. \*\*Orders:\*\* Order details, order value, quantity, delivery time, and order status.

3\. \*\*Restaurants:\*\* Restaurant-related information.

4\. \*\*DateTable:\*\* Date dimension for time-based analysis.



\## 🔄 Project Workflow



\### 1. Data Collection

\- Imported restaurant datasets from Microsoft Excel.

\- Loaded data into Power BI.



\### 2. Data Cleaning \& Transformation

\- Used Power Query Editor.

\- Cleaned text values.

\- Checked missing values.

\- Corrected column data types.

\- Converted numerical columns into appropriate data types.



\### 3. Data Modeling

\- Created relationships between different tables.

\- Connected Orders with Customers and Restaurants.

\- Used DateTable for date-wise analysis.



\### 4. DAX Measures



Created the following measures:



\*\*Total Revenue\*\*

```DAX

Total Revenue = SUM(Orders\[OrderValue])

```



\*\*Total Orders\*\*

```DAX

Total Orders = COUNTROWS(Orders)

```



\*\*Average Order Value\*\*

```DAX

Avg Order Value =

DIVIDE(\[Total Revenue], \[Total Orders])

```



\*\*Average Delivery Time\*\*

```DAX

Avg Delivery Time =

AVERAGE(Orders\[DeliveryTimeMins])

```



\## 📈 Dashboard Features



\- Total Revenue Analysis

\- Total Orders Analysis

\- Average Order Value

\- Average Delivery Time

\- Date-wise Revenue Analysis

\- Interactive Data Visualization



\## 💡 Business Objectives



\- Understand overall restaurant revenue.

\- Analyze order performance.

\- Monitor average delivery time.

\- Identify revenue trends over time.

\- Support data-driven business decisions.



\## 📷 Dashboard Preview



Add your Power BI dashboard screenshot here.



!\[Restaurant Dashboard](screenshot/Dashboard.png)



\## 🚀 Project Status



Project development is in progress. More visualizations and business insights will be added as the dashboard evolves.



\## 👨‍💻 Author



\*\*Satyam Tiwari\*\*



Aspiring Data Analyst | Data Science Student



Skills: Python, SQL, Power BI, Excel, Machine Learning

