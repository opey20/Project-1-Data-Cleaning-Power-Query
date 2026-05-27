# Project 1: Data Cleaning and Preparation Using Power Query

## Project Overview
This project focuses on cleaning and preparing a raw transactional sales dataset using Microsoft Excel Power Query. The aim was to handle missing values, remove inconsistencies, validate calculations, and prepare the dataset for analysis.

## Tools Used
- Microsoft Excel
- Power Query

## Dataset
The dataset contains sales transaction records, including order details, products, payment methods, coupon codes, referral sources, and total prices.

## Key Cleaning Steps
- Imported the raw dataset into Power Query
- Replaced missing values in the CouponCode column with `No Coupon`
- Cleaned text fields such as ReferralSource using Trim and Clean
- Checked OrderID for duplicate records
- Corrected data types for dates, numbers, and text
- Created a calculated total price column
- Added a validation status column
- Extracted Month Name and Month Number from the Date column
- Created a query dependency workflow

## Query Workflow
Raw_Data → Cleaned_Data → Validated_Data → Final_Report_Table

## Files Included
- `Cleaned Data.xlsx`
- `Project_1_Documentation.txt`
- `Query Dependencies.png`
- `Screenshot Power Query.png`

## Project Outcome
The raw dataset was successfully transformed into a clean, validated, and analysis-ready dataset suitable for reporting, dashboards, and further analysis.

## Skills Demonstrated
- Data cleaning
- Power Query transformation
- Missing value handling
- Data validation
- Query referencing
- Data preparation
