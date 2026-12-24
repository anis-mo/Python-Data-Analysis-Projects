# 🏠 NYC Airbnb Analysis | Python

## 📌 Project Overview

This project focuses on analyzing Airbnb listing data in New York City using Python to explore pricing patterns, geographical distribution, room types, host activity, and listing availability.

The analysis uses Exploratory Data Analysis (EDA), statistical methods, and data visualization to identify trends, relationships, and potential insights about the Airbnb market.

The goal is to transform raw listing data into meaningful insights that help understand the Airbnb market in NYC.

## 🎯 Objectives

- Analyze Airbnb listing prices across different boroughs and neighborhoods.
- Identify the most expensive neighborhoods.
- Understand the distribution of room types.
- Explore the geographical distribution of Airbnb listings.
- Identify hosts with the highest number of listings.
- Examine the relationship between prices, reviews, and availability.
- Detect potential outliers in listing prices.
- Analyze listing availability throughout the year.
- Create visualizations to communicate findings clearly.

## 🗒️ Dataset

The dataset was obtained from Kaggle and contains Airbnb listing information from New York City.

- Number of records: 48,895 listings.
- Number of columns: 16.
- Period covered: 2019 dataset.
- File format: CSV.

### Dataset Columns

The dataset contains the following attributes:

- ID
- Name
- Host ID
- Host Name
- Neighbourhood Group
- Neighbourhood
- Latitude
- Longitude
- Room Type
- Price
- Minimum Nights
- Number of Reviews
- Last Review
- Reviews Per Month
- Calculated Host Listings Count
- Availability 365

## 🧹 Data Cleaning & Preparation

Data cleaning and preparation were performed using Pandas to examine data quality and prepare the dataset for analysis.

The main steps included:

1. Dataset Inspection: Examined the dataset structure, dimensions, column names, and data types using Pandas.

2. Missing Values: Checked for missing values to evaluate data completeness.

3. Handling Missing Values: Replaced missing values in the `name` and `host_name` columns with "Unknown".

4. Reviews Per Month: Replaced missing values in `reviews_per_month` with 0 for listings without reviews.

5. Last Review: Kept missing values in `last_review` because listings without reviews do not have a review date.

6. Duplicate Records: Checked for duplicated records to assess data consistency.

7. Data Type Conversion: Converted the `last_review` column into a datetime format.

8. Inconsistent Values: Examined categorical columns such as `neighbourhood_group`, `neighbourhood`, and `room_type` to identify unexpected values.

## 🔎 Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset, explore patterns, and answer important business questions.

### 1. Pricing Analysis

- What is the average, median, and maximum rental price?
- Which borough has the highest average rental price?
- How does price vary by room type?
- Which neighborhoods have the most expensive listings?

### 2. Location Analysis

- Which borough has the highest number of listings?
- Which neighborhoods have the most listings?

### 3. Room Type Analysis

- What is the most popular room type?
- Which room type has the highest average price?
- What is the distribution of room types across boroughs?

### 4. Host Analysis

- Which hosts have the highest number of listings?
- How many hosts have multiple listings?
- Do hosts with more listings charge higher prices?

### 5. Reviews and Availability Analysis

- Which listings receive the most reviews?
- How does availability differ between room types?

### 6. Statistical Analysis

 Correlation Analysis:

- Calculate the correlation between price and minimum nights.
- Calculate the correlation between price and number of reviews.
- Interpret the direction and strength of the relationships.

 Price Distribution and Skewness:

- Calculate mean, median, and standard deviation.
- Examine minimum and maximum prices.
- Calculate price skewness and interpret the distribution.

 Price Outlier Detection:

- Calculate the first and third quartiles (Q1 and Q3).
- Calculate the Interquartile Range (IQR).
- Identify potential outliers using the lower and upper boundaries.

 Descriptive Statistics:

- Calculate descriptive statistics for prices.
- Calculate descriptive statistics for availability.

## 📊 Key Statistical Results

The following results were obtained during the analysis:

| Metric | Result |
|---|---:|
| Average listing price | $152.72 |
| Median listing price | $106 |
| Price standard deviation | $240.15 |
| Maximum listing price | $10,000 |
| Price skewness | 19.12 |
| Price–Minimum Nights correlation | 0.0428 |
| Price–Number of Reviews correlation | -0.0480 |
| Number of potential price outliers | 2,972 |
| Average availability | 112.78 days |
| Median availability | 45 days |
| Availability standard deviation | 131.62 days |
| Maximum availability | 365 days |

## 📈 Data Visualization

Matplotlib and Seaborn were used to create visualizations that communicate the findings of the analysis.

The main visualizations include:

1. Price Distribution – Histogram

   Shows the distribution of Airbnb listing prices and helps identify the skewness of prices.

2. Average Price by Borough – Bar Chart

   Compares the average listing prices across different NYC boroughs.

3. Average Price by Room Type – Bar Chart

   Compares average prices among different room types.

4. Listings by Borough – Bar Chart

   Displays the number of Airbnb listings in each borough.

5. Listings by Neighborhood – Bar Chart

   Identifies the top 10 neighborhoods with the highest number of Airbnb listings.

6. Geographical Distribution – Scatter Plot

   Shows the geographical distribution of Airbnb listings across NYC using latitude and longitude.

7. Room Type Distribution – Pie Chart

   Displays the proportion of different room types among Airbnb listings.

8. Room Types Across Boroughs – Stacked Bar Chart

   Compares the distribution of room types across different boroughs.

9. Top 10 Hosts – Bar Chart

   Identifies the hosts with the highest number of Airbnb listings.

10. Price vs Number of Reviews – Scatter Plot

    Visualizes the relationship between listing prices and the number of reviews.

11. Availability by Room Type – Bar Chart

    Compares average listing availability across different room types.

12. Price vs Availability – Scatter Plot

    Visualizes the relationship between listing prices and availability.

13. Price Outliers – Boxplot

    Shows the spread of Airbnb listing prices and highlights potential outliers.

## 💡 Key Insights

The analysis revealed several important findings:

- Pricing: The average Airbnb listing price is $152.72, while the median is $106, indicating that expensive listings increase the average price.

- Borough Performance: Manhattan has the highest average listing price, approximately $196.88.

- Room Types: Entire homes/apartments have the highest average price, approximately $211.79, compared with private and shared rooms.

- Listing Distribution: Manhattan has the highest number of listings, with 21,661 listings.

- Popular Neighborhoods: Williamsburg has the highest number of listings, with 3,920, followed by Bedford-Stuyvesant with 3,714.

- Room Type Popularity: Entire homes/apartments are the most common room type, with 25,409 listings.

- Price and Minimum Nights: The correlation is approximately 0.0428, indicating a very weak positive relationship.

- Price and Reviews: The correlation is approximately -0.0480, indicating a very weak negative relationship.

- Price Distribution: The price distribution is highly positively skewed, indicating that most listings have relatively lower prices while a small number have extremely high prices.

- Price Outliers: The IQR method identified 2,972 potential price outliers.

- Availability: Listings have an average availability of approximately 113 days per year, while the median availability is 45 days.

## 🛠️ Tools & Technologies

- Python: Main programming language used for data analysis.
- Jupyter Notebook: Environment for executing code and documenting the analysis.
- Pandas: Data manipulation, cleaning, grouping, and aggregation.
- NumPy: Numerical calculations and statistical operations.
- Matplotlib: Creating and customizing visualizations.
- Seaborn: Statistical data visualization.

## 🚀 Conclusion

This project demonstrates the use of Python for a complete data analysis workflow, from data inspection and preparation to exploratory analysis, statistical calculations, and visualization.

By analyzing Airbnb prices, geographical distribution, room types, host activity, reviews, and availability, the project provides a better understanding of the NYC Airbnb market.

It also demonstrates how statistical methods and visualizations can transform raw listing data into meaningful insights and support data-driven decision-making.

## 📚 Dataset Source & License

- Dataset: New York City Airbnb Open Data
- Source: Kaggle
- Dataset File: `AB_NYC_2019.csv`
- License: CC0: Public Domain

The dataset is released under the CC0 Public Domain license.

## 👨‍💻 Author

anis-mo
