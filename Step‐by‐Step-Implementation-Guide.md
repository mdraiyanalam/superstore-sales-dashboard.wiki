# Step-by-Step Implementation Guide

This page provides a detailed, sequential walkthrough of how the **Superstore Sales Performance Dashboard** was built from scratch in Power BI.

---

## Step 1: Data Import & Cleaning using Power Query

1. Opened **Power BI Desktop** → **Get Data** → **Excel** and imported the Superstore Sales file.
2. Loaded the **Orders** sheet into **Power Query Editor**.
3. Performed thorough data cleaning and transformation:
   - Promoted the first row as headers.
   - Changed data types with correct locale handling:
     - `Order Date` and `Ship Date` → **Date** (using **English (United States)** locale to correctly interpret MM/DD/YYYY format).
     - `Sales`, `Profit`, `Discount` → **Decimal Number**
     - `Quantity` → **Whole Number**
     - All text columns → **Text**
   - Removed duplicates based on **Order ID + Product ID** combination.
   - Applied **Trim** and **Clean** transformations to all text columns to remove extra spaces and non-printable characters.
   - Removed unnecessary columns (e.g., `Row ID`, `Postal Code`).
   - Added custom columns for better analysis:
     - `Order Year`
     - `Order Month`
4. **Challenge:** Persistent date parsing errors due to Bangladesh regional settings (DD/MM/YYYY) conflicting with the dataset’s US MM/DD/YYYY format.  
   **Solution:** Used **Change Type → Using Locale → English (United States)** on the date columns.
5. Clicked **Close & Apply** to load the cleaned table (named **`Sample - Superstore`**) into the data model.

---

## Step 2: Created Calendar (Date) Table for Time Intelligence

1. Switched to the **Modeling** tab → **New Table**.
2. Created a dynamic Calendar table using DAX:

   ```dax
   Calendar = 
   CALENDAR(
       MIN('Sample - Superstore'[Order Date]),
       MAX('Sample - Superstore'[Order Date])
   )```

3. Added the following calculated columns to the Calendar table:daxOrder Year       = YEAR(Calendar[Date])
``` Order Month      = FORMAT(Calendar[Date], "MMM")
Order Month-Year = FORMAT(Calendar[Date], "MMM YYYY")
Quarter          = "Q" & QUARTER(Calendar[Date])```

4. Marked the table as a Date Table:
Go to Modeling → Mark as Date Table
Set Date column as the Date column.

5. Why a separate Calendar table?
It enables proper time intelligence functions (YoY, MoM, running totals, etc.) and keeps the model clean and performant.

# Step 3: Created Relationship in Data Model
Switched to Model view.

Created an active relationship between:
```Calendar[Date] (One side)
Sample - Superstore[Order Date] (Many side)```

This relationship allows all time-based visuals and measures to work correctly.

# Step 4: Created Core DAX Measures
All measures were created in the Sample - Superstore table:
```daxTotal Revenue     = SUM('Sample - Superstore'[Sales])
Total Profit      = SUM('Sample - Superstore'[Profit])
Total Units Sold  = SUM('Sample - Superstore'[Quantity])
Profit Margin     = DIVIDE([Total Profit], [Total Revenue], 0)
Total Orders      = DISTINCTCOUNT('Sample - Superstore'[Order ID])```

These measures power all the KPI cards and charts in the dashboard.

# Step 5: Built the Interactive Dashboard
Layout Design
* Top Section: 5 KPI Cards
* Left Sidebar: Interactive Slicers
* Main Area: Line Chart + Top 10 Products Bar Chart

i) Visuals Created
* KPI Cards (with proper formatting):
* Total Orders
* Total Units Sold
* Total Revenue (Currency)
* Total Profit (Currency)
* Profit Margin (Percentage)

ii) Slicers:
* Segment
* Region
* Category
* Ship Mode
* Order Month-Year (Dropdown style recommended)

* Line Chart: Monthly Revenue & Profit trend (X-axis: Calendar[Order Month-Year])
* Bar Chart: Top 10 Products by Revenue (using Top N filter)

All visuals are fully cross-filtered for seamless interactivity.

# Step 6: Final Polish & Testing
* Added a professional title: “Superstore Sales Performance Dashboard”
* Applied consistent color scheme (Blue for Revenue, Green for Profit)
* Enabled data labels, tooltips, and conditional formatting where needed
* Tested full interactivity — every slicer updates all visuals instantly
* Ensured the dashboard looks clean on different screen sizes


Previous Page: [text](url)
Next Page: DAX Measures Explained[text](url)
Back to Wiki Home: Home[text](url)