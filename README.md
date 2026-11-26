# Real Estate Data Preparation and Data Modeling – Power BI

## 1. Project Overview
This project focuses on preparing and transforming real estate sales data using Power BI Desktop and Power Query. The objective is to clean the dataset, create calculated columns, and build a structured Star Schema data model.

## 2. Dataset Details
- **Dataset:** `kc_house_data.csv`
- **Original Rows:** 21,613
- **Original Columns:** 21

## 3. Tools Used
- Power BI Desktop
- Power Query
- DAX

## 4. Data Preparation

### Data Import and Cleaning
- Imported the CSV dataset into Power BI.
- Checked column names and data types.
- Converted ZIP code to Text.
- Corrected numeric column data types.

### Date Transformation
Created a new `SaleDate` column by converting the original date text into Date format.

Created the following date attributes:
- SaleYear
- SaleMonth
- SaleMonthName
- SaleQuarter
- SaleDay

### Calculated Columns

**PropertyAge**

Calculated the property age at the time of sale.

`PropertyAge = Date.Year([SaleDate]) - [yr_built]`

**PricePerSqFt**

Calculated the sale price per square foot.

`PricePerSqFt = [price] / [sqft_living]`

### Data Filtering
- Filtered out records where bedrooms = 0.
- Filtered out records where bathrooms = 0.
- Retained records with bedrooms and bathrooms greater than zero.

## 5. Data Validation

The following are the expected validation results from the supplied procedure guide.

| Validation Check | Expected Result |
|---|---:|
| Original dataset rows | 21,613 |
| Original dataset columns | 21 |
| Zero-bedroom records | 13 |
| Zero-bathroom records | 10 |
| Records with either value equal to zero | 16 |
| Rows remaining after filtering | 21,597 |
| Distinct property IDs before filtering | 21,436 |
| Distinct property IDs after filtering | 21,420 |

### Data Type Validation

| Column | Expected Data Type |
|---|---|
| SaleDate | Date |
| PropertyAge | Whole Number |
| PricePerSqFt | Decimal Number |
| zipcode | Text |
| price | Decimal Number |

## 6. Data Modeling – Star Schema

Created three tables:

### FactPropertySales
The central fact table containing sale-related information:
- id
- SaleDate
- price
- PropertyAge
- PricePerSqFt

### DimProperty
Contains property-related information:
- id
- bedrooms
- bathrooms
- sqft_living
- sqft_lot
- floors
- waterfront
- view
- condition
- grade
- yr_built
- yr_renovated
- sqft_above
- sqft_basement
- zipcode
- lat
- long
- sqft_living15
- sqft_lot15
- PropertyAge

Duplicate property IDs were removed from this dimension table.

### DimDate
Created using DAX with the following columns:
- Date
- Year
- Month Number
- Month Name
- Quarter
- Day

## 7. Relationships

Created two active One-to-Many relationships:

| Dimension Table | Fact Table | Relationship |
|---|---|---|
| DimProperty[id] | FactPropertySales[id] | 1:* |
| DimDate[Date] | FactPropertySales[SaleDate] | 1:* |

- Cross-filter direction: Single.
- Marked DimDate as the date table.
- Sorted Month Name by Month Number.

## 8. Project Outcome
- Completed data import and cleaning.
- Created date attributes and calculated columns.
- Filtered invalid records.
- Created FactPropertySales, DimProperty and DimDate.
- Established the Star Schema data model.
- Configured the required relationships.

## 9. Project File
`Real_Estate_Data_Analysis.pbix`

## 10. Conclusion
This project demonstrates data cleaning, transformation, calculated column creation, data validation and Star Schema modeling using Power BI Desktop, Power Query and DAX.
