# Nashville Housing Data Cleaning

A SQL data-cleaning project using Microsoft SQL Server to standardise and prepare the Nashville Housing dataset.

**Tools:** SQL · Microsoft SQL Server · SQL Server Management Studio (SSMS)

## Project Overview

This project focuses on cleaning and transforming the Nashville Housing dataset to improve data consistency and structure.

Using SQL queries, the project addresses missing values, inconsistent formats, combined address fields, duplicate records, and columns that are no longer required.

## Data Cleaning Process

### 1. Standardising Date Formats
- Converted the original `SaleDate` field into a standard SQL `DATE` format.
- Stored the converted values in a separate `SaleDateConverted` column.

### 2. Populating Missing Property Addresses
- Used a self-join on `ParcelID` to identify matching records.
- Used `ISNULL()` to populate missing `PropertyAddress` values from corresponding records.

### 3. Splitting Address Fields

Separated combined address fields into individual columns.

**Property Address**
- Property address
- City

**Owner Address**
- Owner address
- City
- State

Used `SUBSTRING()`, `CHARINDEX()`, `LEN()`, `PARSENAME()`, and `REPLACE()` for the transformations.

### 4. Standardising Categorical Values
- Converted `Y` to `Yes` and `N` to `No` in the `SoldAsVacant` field.
- Stored the standardised values in a separate column.

### 5. Removing Duplicate Records
- Used `ROW_NUMBER()` with a Common Table Expression (CTE).
- Identified duplicate records using `ParcelID`, `PropertyAddress`, `SalePrice`, `SaleDate`, and `LegalReference`.
- Removed records with a row number greater than one.

### 6. Removing Unused Columns

Removed the following columns from the cleaned table:

- `OwnerAddress`
- `TaxDistrict`
- `PropertyAddress`
- `SoldAsVacant`
- `SaleDate`

## SQL Techniques

| SQL Feature | Application |
|---|---|
| `ALTER TABLE` | Adding and removing columns |
| `UPDATE` | Updating transformed values |
| `CONVERT()` | Date standardisation |
| `ISNULL()` | Populating missing values |
| `JOIN` | Matching property records |
| `SUBSTRING()` | Extracting address components |
| `PARSENAME()` | Splitting owner address fields |
| `CASE` | Standardising categorical values |
| `ROW_NUMBER()` | Identifying duplicate records |
| CTE | Organising duplicate-removal logic |

## Repository Contents

| File | Description |
|---|---|
| `NashvilleHousingDataCleaning.sql` | SQL queries for data cleaning and transformation |
| `Nashville Housing Data for Data Cleaning.xlsx` | Source housing dataset |

## Running the Project

1. Open Microsoft SQL Server Management Studio.
2. Create or select the `PortfolioProject` database.
3. Import the Excel dataset into a table named `NashvilleHousing$`.
4. Open `NashvilleHousingDataCleaning.sql` in SSMS.
5. Execute the queries sequentially to perform the cleaning and transformations.

## Outcome

The project demonstrates SQL-based data cleaning and transformation, including handling missing values, standardising formats, splitting fields, identifying duplicates, and removing unused columns.

---

**Author:** Devroop Banerjee

**Repository:** [Nashville Housing Data Cleaning](https://github.com/devroopb/Nashville-Housing-Data-Cleaning)
