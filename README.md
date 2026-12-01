# SWYNEX-Data-Cleaning-Preparation
Hotel Booking Data Cleaning and Quality Assessment using Python
# SWYNEX – Hotel Booking Data Cleaning and Quality Assessment

## Project Overview

This project focuses on cleaning and preparing the Hotel Booking Demand dataset using Python. The main objective is to identify and correct data quality issues such as missing values, duplicate records, invalid values, and incorrect data types.

This project was completed as part of the **SWYNEX Technologies Data Cleaning & Preparation Internship – Task 1**.

## Objectives

- Identify missing values in the dataset.
- Detect and remove duplicate records.
- Handle invalid and inconsistent values.
- Correct incorrect data types.
- Validate the cleaned dataset.
- Generate a data quality report.

## Dataset Information

- **Dataset Name:** Hotel Booking Demand
- **Original Records:** 119,390
- **Original Columns:** 32
- **Domain:** Hospitality and Hotel Management

The dataset contains hotel booking information, including customer details, booking dates, room types, market segments, and reservation status.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process

The following operations were performed:

1. **Missing Value Handling**
   - Filled missing values in the `children` column using the median.
   - Replaced missing `country` values with "Unknown".
   - Replaced missing `agent` values with 0.
   - Removed the `company` column because it contained a very high percentage of missing values.

2. **Duplicate Removal**
   - Identified and removed duplicate records.

3. **Invalid Value Handling**
   - Identified and removed records containing negative ADR values.
   - Removed bookings where the number of adults, children, and babies was zero.

4. **Data Type Correction**
   - Converted `children` and `agent` columns into integer data types.
   - Converted `reservation_status_date` into datetime format.

5. **Final Validation**
   - Checked missing values.
   - Verified duplicate records.
   - Checked invalid values.
   - Validated the final dataset.

## Final Results

| Metric | Final Result |
|---|---:|
| Original Records | 119,390 |
| Original Columns | 32 |
| Cleaned Records | 87,222 |
| Cleaned Columns | 31 |
| Remaining Missing Values | 0 |
| Remaining Duplicate Records | 0 |
| Negative ADR Values | 0 |
| Zero-Guest Bookings | 0 |

## Project Files

- `Hotel_Booking_Data_Cleaning.ipynb` – Jupyter Notebook containing the Python code and cleaning process.
- `hotel_booking_cleaned.csv` – Final cleaned dataset.
- `data_quality_report.csv` – Before-and-after data quality report.

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install pandas numpy matplotlib`

3. Open Jupyter Notebook.
4. Open `Hotel_Booking_Data_Cleaning.ipynb`.
5. Run the notebook cells to explore the data cleaning process.

## Conclusion

This project demonstrates practical data cleaning and preparation skills using Python. By handling missing values, removing duplicates, correcting invalid records, and validating the dataset, the original hotel booking data was transformed into a clean and structured dataset suitable for further analysis.

## Internship

**Organization:** SWYNEX Technologies  
**Task:** Task 1 – Data Cleaning & Preparation  
**Project:** Hotel Booking Data Cleaning and Quality Assessment
