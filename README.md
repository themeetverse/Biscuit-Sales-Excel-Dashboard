📊 Biscuit Sales Analytics Dashboard (Excel Project)**

This project showcases an end-to-end **Sales Performance Analysis** built entirely in **Microsoft Excel**, using raw transactional data, product master data, and advanced Excel features (Power Query, Pivot Tables, DAX-style measures, and interactive slicers).
The dashboard provides insights into customer demographics, product performance, revenue contribution, and profitability.

## **📁 Dataset Overview**

The project uses **two primary datasets**:


### **1️⃣ *Transactions Dataset***

Contains all customer purchase information.
**Columns include:**

| Column                    | Description                                                    |
| ------------------------- | -------------------------------------------------------------- |
| **Transaction Date**      | Date on which the purchase was made                            |
| **Buyer First/Last Name** | Customer name                                                  |
| **Buyer Location**        | City of purchase (e.g., San Jose, Chicago, Philadelphia, etc.) |
| **Buyer Date of Birth**   | Used to calculate customer age & age groups                    |
| **Payment Method**        | Cash, Credit Card, Debit Card, Mobile Payment                  |
| **Quantity Purchased**    | Total units bought                                             |
| **Product Code**          | Linked to master product table                                 |
| **Sales Representative**  | Employee who handled the sale                                  |
| **Gender**                | Male / Female / Other                                          |
| **Product**               | Biscuit brand name mapped through product code                 |
| **Cost & Unit Price**     | Cost per unit and selling price                                |

Additional calculated fields include:

* **Customer Age**
* **Age Group (15–29, 30–44, 45–59, 60–74, 75–89)**
* **Revenue** (Quantity × Unit Price)
* **COGS** (Quantity × Cost)
* **Profit** (Revenue − COGS)
* **Price Range Classification** (Expensive / Less Expensive)
* **Weekday & Week Type (Weekday / Weekend)**
* **Full Customer Name**

---

### **2️⃣ *Product Master Table***

Contains product-level attributes.

| Column            | Description                                     |
| ----------------- | ----------------------------------------------- |
| **Product Code**  | Unique identifier (Pro01–Pro10)                 |
| **Biscuit Brand** | e.g., Shortbread, Cinnamon Swirls, Lemon Crisps |
| **Cost**          | Cost price of each product                      |
| **Unit Price**    | Selling price                                   |

This table enables:
✔ Product lookup
✔ Profitability analysis
✔ Price segmentation
✔ High vs low priced category insights

---

## **📊 Dashboard Features**

The interactive Excel dashboard is designed for **clear storytelling and decision-making**. It provides:

---

### **⭐ Key KPIs**

* **Total Quantity Sold**
* **Total COGS**
* **Total Revenue**
* **Total Profit**
* **Profit Margin (%)**

---

### **🏆 Highlighted Insights**

* **Most Profitable Brand:** Shortbread
* **Top Performing Location:** Houston
* **Most Valuable Customer:** Robert Hernandez
* **Top Salesperson:** Travis Doyle
* **Highest Revenue Age Group:** 15–29

---

## **📈 Visualizations Included**

### **1. Revenue Distribution by Product Price Category**

Breakdown of **Expensive vs Less Expensive** product sales.
Shows revenue skew and customer buying power.

---

### **2. Customer Revenue by Age Group**

Visual representation of age segments and their revenue contribution:

* 15–29
* 30–44
* 45–59
* 60–74
* 75–89

---

### **3. Top 5 Customers by Revenue**

Identifies highest-value customers and their spending pattern.

---

### **4. Revenue Share by Geographic Region**

Side-by-side comparison of cities such as:

* San Antonio
* San Jose
* Philadelphia
* Houston
* Chicago
* Dallas
  … and more.

---

### **5. Revenue by Gender**

Overall revenue contribution split by:

* Male
* Female
* Other

---

### **6. Revenue Distribution by Payment Method**

Shows preference among:

* Cash
* Credit Card
* Debit Card
* Mobile Payment

---

## **🎛 Interactive Filters**

The dashboard includes slicers for dynamic exploration:

* **Payment Type** (Cash, Credit Card, Debit Card, Mobile Payment)
* **Buyer Location**
* **Age Group**
* **Price Category**
* **Weekday / Weekend**

Also includes:
✔ Clear Filters button
✔ Switch between **Value** and **Percentage View**

---

## **💡 Tools & Techniques Used**

* Excel Formulas (VLOOKUP/XLOOKUP, IF, TEXT, DATE functions)
* Power Query for Cleaning & Transformation
* Pivot Tables & Pivot Charts
* Slicers & Timelines
* Conditional Formatting
* KPI Cards
* Age Categorization Logic
* Weekday Classification
* Price Categorization

---

## **📌 Project Outcome**

This Excel dashboard provides a **complete 360° view of sales performance** across products, customers, locations, demographics, and payment trends.
It helps stakeholders answer:

* Which products generate maximum profit?
* Who are the most valuable customers?
* Which city performs best?
* What age groups contribute the most revenue?
* Which salesperson is top performer?
* How does price category affect sales?
* How do different payment modes impact revenue?
