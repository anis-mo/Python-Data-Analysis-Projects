# 🚗 Used Cars Analysis | Python

## 📌 Project Overview

This project focuses on analyzing used car listings across the United States using Python to explore pricing patterns, vehicle characteristics, mileage, geographical distribution, seller activity, and listing availability.

The analysis uses Exploratory Data Analysis (EDA), statistical methods, and data visualization to identify trends, relationships, and potential insights about the used car market.

The goal is to transform raw vehicle listing data into meaningful insights that help understand the used car market.

## 🎯 Objectives

- Analyze the distribution of used car prices.
- Understand how vehicle condition, fuel type, and transmission affect prices.
- Identify the most frequently listed manufacturers and car models.
- Explore vehicle mileage and manufacturing years.
- Identify states with the highest number of used car listings.
- Examine differences in average prices across geographical locations.
- Analyze seller types and listing activity over time.
- Investigate the relationship between price, mileage, and vehicle condition.
- Detect potential outliers in vehicle prices.
- Create visualizations to communicate findings clearly.

## 🗒️ Dataset

The dataset was obtained from Kaggle and contains used car listing information collected from Craigslist across the United States.

- Number of records: 295,451 listings (original dataset).
- Number of columns: 41 (original dataset).
- File format: CSV.
- Source: Craigslist vehicle listings.

### Dataset Columns

The dataset contains attributes such as:

- ID
- Region
- Price
- Year
- Manufacturer
- Model
- Condition
- Cylinders
- Fuel
- Odometer
- Title Status
- Transmission
- Drive
- Type
- Paint Color
- State
- Latitude
- Longitude
- Posting Date
- Seller Type
- Address City
- Address State
- Address Postal Code
- Address Country
- Image Count
- Delivery Available
- Odometer Broken
- Odometer Rolled Over

## 🧹 Data Cleaning & Preparation

Data cleaning and preparation were performed using Pandas to examine data quality and prepare the dataset for analysis.

The main steps included:

1. Dataset Inspection: Examined the dataset structure, dimensions, column names, and data types using Pandas.

2. Missing Values: Checked for missing values and calculated their percentages to evaluate data completeness.

3. Removing Unnecessary Columns: Removed columns with excessive missing values or limited analytical relevance, including `county`, `size`, `other_attributes`, `monthly_payment`, `VIN`, `updated_date`, and `address_street`.

4. Handling Missing Values: Replaced missing values in categorical columns such as `condition`, `manufacturer`, `model`, `cylinders`, `drive`, `type`, and `paint_color` with "Unknown" where appropriate.

5. Year Column: Replaced missing values in the `year` column with the median.

6. Missing Records: Removed rows with missing values in selected columns, including `title_status`, `transmission`, `lat`, and `long`.

7. Odometer Column: Examined missing values and mileage distribution without replacing missing mileage values.

8. Duplicate Records: Checked for duplicated records to assess data consistency.

9. Data Type Conversion: Converted the `price` column to a numeric format, the `year` column to an integer format, and the `posting_date` column into a datetime format.

10. Binary Columns: Converted `delivery_available`, `odometer_broken`, and `odometer_rolled_over` into Boolean data types.

11. Incorrect Values: Investigated unusually high prices and removed prices outside the selected range of $1 to $1,000,000.

## 🔎 Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset, explore patterns, and answer important business questions.

### 1. Pricing Analysis

- What is the distribution of used car prices?
- What is the average and median price of used cars?
- How does price vary by vehicle condition?
- How does price vary by fuel type?
- How does price vary by transmission type?
- Which manufacturers have the highest average car prices?
- Which vehicle types have the highest average prices?
- Are there unusually expensive or cheap car listings?

### 2. Vehicle Analysis

- Which manufacturers have the most listings?
- Which car models are the most frequently listed?
- What is the distribution of vehicle manufacturing years?
- Which vehicle conditions are most common?
- What are the most common fuel types?
- What are the most common transmission types?
- Which vehicle types are most frequently listed?

### 3. Mileage Analysis

- What is the distribution of vehicle mileage?
- What is the average mileage of listed vehicles?
- How does mileage vary by vehicle condition?
- Which manufacturers have the highest average mileage?
- How does vehicle age relate to mileage?

### 4. Geographical Analysis

- Which states have the most used car listings?
- Which states have the highest average car prices?
- How does price vary across different regions?
- Which manufacturers are most popular in different states?

### 5. Seller and Listing Analysis

- What is the distribution of listings by seller type?
- How does price vary between different seller types?
- How many listings are posted over time?
- During which months are the most listings posted?
- What is the distribution of vehicle delivery availability?

### 6. Statistical Analysis

 Correlation Analysis:

- Calculate the correlation between price and mileage using Pearson correlation.
- Calculate the correlation between price and mileage using Spearman correlation.
- Investigate the relationship between price and vehicle condition using an appropriate numerical encoding.
- Examine the relationship between vehicle age and mileage.
- Interpret the direction and strength of the relationships.

 Price Distribution and Skewness:

- Calculate mean, median, and standard deviation.
- Examine minimum and maximum prices.
- Calculate price skewness and interpret the distribution.

 Price Outlier Detection:

- Calculate the first and third quartiles (Q1 and Q3).
- Calculate the Interquartile Range (IQR).
- Identify potential outliers using the lower and upper boundaries.
- Calculate the number and percentage of potential outliers.

 Descriptive Statistics:

- Calculate descriptive statistics for vehicle prices.
- Calculate descriptive statistics for vehicle mileage.
- Examine the distribution of manufacturing years.

## 📊 Key Statistical Results

The following results were obtained during the analysis:

| Metric | Result |
|---|---:|
| Average car price | $18,185.33 |
| Median car price | $12,920 |
| Price standard deviation | $20,624.01 |
| Minimum car price | $1 |
| Maximum car price | $1,000,000 |
| Price skewness | 7.28 |
| Average vehicle mileage | 114,982.39 |
| Price–Mileage Pearson correlation | -0.1685 |
| Price–Mileage Spearman correlation | -0.5547 |
| Price–Condition Spearman correlation | 0.2934 |
| Vehicle Age–Mileage Pearson correlation | 0.1118 |
| Vehicle Age–Mileage Spearman correlation | 0.4438 |
| Number of potential price outliers | 17,056 |
| Percentage of potential price outliers | 6.17% |

## 📈 Data Visualization

Matplotlib and Seaborn were used to create visualizations that communicate the findings of the analysis.

The main visualizations include:

1. Price Distribution – Histogram

   Shows the distribution of used car prices and helps identify the skewness of prices.

2. Average Price by Condition – Bar Chart

   Compares average car prices across different vehicle conditions.

3. Average Price by Fuel Type – Bar Chart

   Compares average prices among different fuel types.

4. Average Price by Transmission – Bar Chart

   Compares average prices across transmission types.

5. Top 10 Manufacturers by Average Price – Bar Chart

   Identifies the manufacturers with the highest average car prices.

6. Price Outliers – Boxplot

   Shows the spread of used car prices and highlights potential outliers.

7. Listings by Manufacturer – Bar Chart

   Displays the manufacturers with the highest number of listings.

8. Top 10 Car Models – Bar Chart

   Identifies the most frequently listed car models.

9. Manufacturing Year Distribution – Histogram

   Shows the distribution of vehicles according to their manufacturing years.

10. Mileage Distribution – Histogram

    Displays the distribution of vehicle mileage.

11. Average Mileage by Condition – Bar Chart

    Compares average mileage across different vehicle conditions.

12. Average Mileage by Manufacturer – Bar Chart

    Identifies manufacturers with the highest average vehicle mileage.

13. Price vs Mileage – Scatter Plot

    Visualizes the relationship between vehicle prices and mileage.

14. Vehicle Age vs Mileage – Scatter Plot

    Intended to visualize the relationship between vehicle age and mileage.

15. Listings by State – Bar Chart

    Identifies the states with the highest number of used car listings.

16. Average Price by State – Bar Chart

    Compares average car prices across different states.

17. Listings by Region – Bar Chart

    Displays the regions with the highest number of used car listings.

18. Listings by Seller Type – Pie Chart

    Displays the proportion of listings by seller type.

19. Average Price by Seller Type – Bar Chart

    Compares average prices between different seller types.

20. Listings Over Time – Line Chart

    Intended to show changes in listing activity over time.

21. Monthly Listings Distribution – Bar Chart

    Displays the distribution of listings across different months.

22. Delivery Availability – Pie Chart

    Shows the proportion of vehicles with and without delivery availability.

## 💡 Key Insights

The analysis revealed several important findings:

- Pricing: The average used car price is approximately $18,185, while the median is $12,920, indicating that relatively expensive listings increase the average price.

- Price Distribution: The price distribution is highly positively skewed, with a skewness value of approximately 7.28.

- Fuel Type: Diesel vehicles have the highest average price among the fuel types, at approximately $37,083.

- Transmission: Vehicles with the "other" transmission category have the highest average price, followed by manual and automatic vehicles.

- Manufacturers: Ford has the highest number of listings, followed by Chevrolet and Toyota.

- Car Models: The Ford F-150 is the most frequently listed model, with 4,305 listings.

- Vehicle Types: SUVs have the highest number of listings, followed by sedans and pickups.

- Mileage: The average vehicle mileage is approximately 114,982 miles.

- Geographical Distribution: California has the highest number of used car listings, with 58,325 listings.

- Seller Type: Dealers represent approximately 73.11% of listings, while individual owners represent approximately 26.89%.

- Price and Mileage: The Pearson correlation is approximately -0.1685, while the Spearman correlation is approximately -0.5547, indicating a negative monotonic relationship.

- Price and Condition: The Spearman correlation is approximately 0.2934, indicating a positive relationship between vehicle condition and price.

- Vehicle Age and Mileage: The Spearman correlation is approximately 0.4438, indicating that older vehicles generally tend to have higher mileage.

- **Price Outliers:** The IQR method identified 17,056 potential price outliers, representing approximately 6.17% of the listings.

## 🛠️ Tools & Technologies

- Python: Main programming language used for data analysis.
- Jupyter Notebook: Environment for executing code and documenting the analysis.
- Pandas: Data manipulation, cleaning, grouping, and aggregation.
- NumPy: Numerical calculations and statistical operations.
- Matplotlib: Creating and customizing visualizations.
- Seaborn: Statistical data visualization.

## 🚀 Conclusion

This project demonstrates the use of Python for a complete data analysis workflow, from data inspection and preparation to exploratory analysis, statistical calculations, and visualization.

By analyzing used car prices, vehicle characteristics, mileage, geographical distribution, seller activity, and delivery availability, the project provides a better understanding of the used car market.

It also demonstrates how statistical methods and visualizations can transform raw vehicle listing data into meaningful insights and support data-driven decision-making.

## 📚 Dataset Source & License

- Dataset: Used Cars Dataset
- Author: Austin Reese
- Source: [Kaggle](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- Dataset File: `vehicles.csv`
- License: CC0: Public Domain

The dataset is released under the CC0 Public Domain license.

## 👨‍💻 Author

anis-mo
