# Gurgaon-Real-Estate-Market-Analysis

## Project Overview

This project explores the real estate market in Gurgaon, Haryana, using Python and exploratory data analysis (EDA).

The objective is to analyze property listings, understand pricing patterns, compare different property characteristics, and identify factors associated with variations in property prices.

The analysis focuses on property prices, locality-wise pricing, BHK configurations, property types, construction status, RERA approval, and builder-wise pricing patterns.

## Business Questions

The project investigates the following questions:

1. Which is the most expensive flat in the dataset?
2. Which locality has the highest average property price?
3. Which locality has the highest average rate per square foot?
4. Do ready-to-move properties cost more than under-construction properties?
5. Do RERA-approved properties command a price premium?
6. How does property area relate to price?
7. Which BHK configuration has the highest average rate per square foot?
8. Which property type is the most expensive based on average rate per square foot?
9. Do certain builders charge higher rates?
10. Are larger homes more expensive per square foot?

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and cleaning
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## Dataset Overview

The dataset contains real estate property listings from Gurgaon.

It includes the following attributes:

| Column | Description |
|---|---|
| Price | Total property price |
| Status | Property construction status |
| Area | Property area |
| Rate per sqft | Price per square foot |
| Property Type | Property category |
| Locality | Property location |
| Builder Name | Builder information |
| RERA Approval | RERA approval status |
| BHK_Count | Number of bedrooms |
| Society | Residential society |
| Company Name | Company associated with the property |
| Flat Type | Apartment, plot, floor, villa, etc. |

**Dataset size:** 19,515 records before cleaning.

## Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Standardized column names by converting them to lowercase and replacing spaces with underscores.
- Removed duplicate records.
- Converted price and rate-per-square-foot columns into numeric formats by removing commas.
- Cleaned and standardized categorical columns.
- Converted RERA approval information into Boolean values.
- Removed duplicate records again after preprocessing.

After removing duplicates, the dataset contained **14,223 records**.

## Exploratory Data Analysis

The analysis explores different aspects of the Gurgaon real estate market:

- Property price comparisons.
- Locality-wise average property prices.
- Locality-wise average price per square foot.
- Price comparison between ready-to-move and under-construction properties.
- Price comparison between RERA-approved and non-RERA-approved properties.
- BHK-wise average price per square foot.
- Property-type-wise pricing.
- Builder-wise pricing comparisons.
- Relationship between property area and price per square foot.

## Key Findings

The analysis produced the following findings:

1. **Most Expensive Property:** A 6 BHK property in Sector 42, located in DLF Camellias, has the highest listed price of approximately ₹122.63 crore.

2. **Highest Average Property Price:** Baliawas has the highest average property price in the dataset. However, this locality has only three records, so the result should be interpreted cautiously.

3. **Highest Average Rate per Square Foot:** Sector 42 has the highest average rate, approximately ₹55,989 per square foot.

4. **Construction Status:** Ready-to-move properties have a higher average price (approximately ₹4.15 crore) than under-construction properties (approximately ₹3.96 crore).

5. **RERA Approval:** RERA-approved properties do not show a higher average price in this dataset. Their average price is approximately ₹3.86 crore, compared with ₹4.08 crore for non-RERA-approved properties.

6. **Property Types:** Villas have the highest average rate per square foot among the property types analyzed.

7. **Builder Pricing:** The analysis compares average rates per square foot across companies to identify those with higher average pricing.

## Data Visualization

Seaborn is used to visualize the relationship between property area and rate per square foot through a scatter plot.

The project also includes code for exploring the relationship between property area and total price.

## Project Structure

```text
Gurgaon-Real-Estate-Market-Analysis/
│
├── data.csv
├── main.py
└── README.md
```

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/shubham-kale-0/Gurgaon-Real-Estate-Market-Analysis.git
```

**2. Navigate to the project directory**

```bash
cd Gurgaon-Real-Estate-Market-Analysis
```

**3. Install the required libraries**

```bash
pip install pandas matplotlib seaborn
```

**4. Run the Python script**

```bash
python main.py
```

Make sure the dataset (`data.csv`) is present in the project directory.

## Conclusion

This project demonstrates the use of Python for data cleaning, exploratory data analysis, and visualization.

By examining different property characteristics and pricing patterns, the analysis provides insights into the Gurgaon real estate market and demonstrates how data analysis can help explore real estate trends and compare property segments.

---

**Author:** Shubham Kale

**GitHub:** [shubham-kale-0](https://github.com/shubham-kale-0)
