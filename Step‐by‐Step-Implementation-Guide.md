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
   )

## Step 2: Added the following calculated columns to the Calendar table:daxOrder Year       = YEAR(Calendar[Date])
Order Month      = FORMAT(Calendar[Date], "MMM")
Order Month-Year = FORMAT(Calendar[Date], "MMM YYYY")
Quarter          = "Q" & QUARTER(Calendar[Date])
Marked the table as a Date Table:
Go to Modeling → Mark as Date Table
Set Date column as the Date column.


Why a separate Calendar table?
It enables proper time intelligence functions (YoY, MoM, running totals, etc.) and keeps the model clean and performant.