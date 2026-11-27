[README (1).md](https://github.com/user-attachments/files/35523739/README.1.md)
# 📊 Superstore Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses Superstore sales performance across regions and product categories, with a drill-down transaction view for order-level detail.

> **File:** `Superstore_Sales_Dashboard.pbix`
> **Tool:** Microsoft Power BI Desktop

---

## 🎯 Objective

Give business users a quick, filterable view of:

- How much revenue the business is generating
- How many orders and customers drive that revenue
- Which **regions** and **product categories** perform best
- The underlying order-level records behind the numbers

---

## 🔗 Project Links

| Resource | Link |
|---|---|
| 🎥 Project walkthrough video | [Watch the video](https://drive.google.com/file/d/1ag63gzGO8_uJq--0bsvigsl08wUdF7ER/view?usp=drive_link) |

---

## 🖼️ Dashboard Preview

> _Add screenshots here, e.g. `images/page1_overview.png` and `images/page2_details.png`_

| Page 1 – Overview | Page 2 – Order Details |
|---|---|
| ![Overview](images/page1_overview.png) | ![Details](images/page2_details.png) |

---

## 📄 Report Pages

### Page 1 – Sales Overview (1280 × 720)

**KPI cards**

| KPI | Calculation |
|---|---|
| Total Sales | Sum of `Sales` |
| Total Orders | Distinct count of `Order ID` |
| Total Customers | Count of `Customer ID` |
| Average Sales | Average of `Sales` |

**Charts**

- **Total Revenue by Product Category** – clustered bar chart, sorted descending, with data labels.
- **Total Sales by Region** – clustered bar chart, sorted descending, with data labels.

**Slicers**

- **Region** (horizontal)
- **Category**

**Page-level filter:** `Ship Mode` is limited to *Second Class* and *Standard Class*.

### Page 2 – Order Details (1920 × 1080)

A full-page table for drilling into individual transactions:

`Order ID` · `Order Date` (Year → Quarter → Month → Day hierarchy) · `Customer Name` · `Product Name` · `Sum of Sales`

---

## 🗂️ Data Model

| Item | Detail |
|---|---|
| Table | `Superstore_Sales_Dataset` |
| Key fields used | `Order ID`, `Order Date`, `Ship Mode`, `Customer ID`, `Customer Name`, `Region`, `Category`, `Product Name`, `Sales` |
| Date handling | Auto date/time hierarchy on `Order Date` |

---

## 🎨 Design

- **Theme:** Frontier (built-in)
- **Page background:** light grey `#F5F5F5`
- **Accent colour:** red `#CC0000` for bar charts
- **KPI text:** bold, 28 pt, dark grey `#4A4A4A`

---

## 🚀 How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Download or clone this repository.
3. Open `Superstore_Sales_Dashboard.pbix`.
4. If prompted, refresh the data or update the data source path (**Home → Transform data → Data source settings**).
5. Use the **Region** and **Category** slicers to filter all visuals, and switch to **Page 2** for order-level detail.

---

## 🔍 Key Insights

> _Fill these in after reviewing your own numbers, for example:_

- Top-performing category: **\_\_\_**
- Top-performing region: **\_\_\_**
- Lowest-performing region: **\_\_\_**
- Average order value: **\_\_\_**

---

## 🛠️ Possible Improvements

- Add **Profit**, **Discount** and **Quantity** measures with profit-margin KPIs
- Add a **sales trend line chart** over time (monthly / quarterly)
- Add a **map visual** for state/city-level sales
- Add **Top 10 customers** and **Top 10 products** visuals
- Add **year-over-year** comparison using DAX time intelligence
- Create dedicated DAX measures instead of implicit aggregations

---

## 📁 Repository Structure

```
├── Superstore_Sales_Dashboard.pbix
├── images/
│   ├── page1_overview.png
│   └── page2_details.png
└── README.md
```

---

## 👤 Author

**Pankti Patel**

---

## 📜 License

This project is for learning and portfolio purposes. The Superstore dataset is a commonly used sample dataset.
