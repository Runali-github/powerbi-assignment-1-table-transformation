**Title**

Assignment 1 – Table Transformation (Power BI)

**Description**

Power BI Assignment 1 – Table Transformation 
1. Connect two CSV files Company Product Category Lookup & Company Product Subcategory Lookup
2. Rename queries as Product Category Lookup & Product Subcategory Lookup
3. Confirm that all headers are promoted & that all data types are correct
4. Add a column "SKU Type" to extract all character before second dash
5. Replaces zeros (0) in Product Style with NA
6. Close & loads into the model
7. Includes visuals in report view to demonstrate functionality.

**Steps Performed**

1. Connect CSV files
   
  •	Imported Company Product Category Lookup and Company Product Subcategory Lookup.

3. Rename Queries
   
  •	Renamed queries to Product Category Lookup and Product Subcategory Lookup.

5. Promote Headers & Set Data Types
   
  •	Ensured all headers were promoted.

  •	Verified correct data types (Date, Text, Number).

7. Add SKU Type Column
   
  •	Used Power Query formula:

    powerquery

    Text.BeforeDelimiter([SKU], "-", 2)

  •	Extracted all characters before the second dash.

9. Replace Values in Product Style
    
  •	Replaced 0 with "NA" in the Product Style column.

11. Close & Load
    
  •	Applied transformations and loaded data into the Power BI model.

13. Create Visuals in Report View
    
  •	Table visual showing Date, Month Name, Month Number, Year, SKU Type, and Product Style.

  •	Matrix visual demonstrating Calendar table functionality.

  •	Optional line/bar chart showing trends by date.


Matrix visual demonstrating Calendar table functionality.

Optional line/bar chart showing trends by date.
