🏡 House Sales Data Cleaning & Exploratory Data Analysis

📌 Project Overview
This project focuses on Data Cleaning, Feature Engineering, and Exploratory Data Analysis (EDA) using Python.

The main objective is to clean and analyze a house-sales dataset, handle missing values, remove duplicate records, create new features, and visualize important patterns in house prices.

The project is implemented using a Jupyter Notebook.
🎯 Objectives
- Understand and explore the house-sales dataset.
- Identify and handle missing values.
- Detect and replace invalid zero values.
- Remove duplicate records.
- Convert date columns into datetime format.
- Perform feature engineering.
- Analyze house prices and numerical relationships.
- Create meaningful data visualizations.
- Export the cleaned dataset into a CSV file.
🧰 Tools & Technologies
Technology	Purpose
Python	Programming Language
Pandas	Data Cleaning and Manipulation
NumPy	Numerical Operations
Matplotlib	Data Visualization
Seaborn	Statistical Visualization
Jupyter Notebook	Development Environment

📂 Project Structure
House-Sales-EDA/
│
├── EDA_Task9.ipynb
├── kc_house_data - kc_house_data.csv
│
└── House_Sales_Cleaned.csv


🔍 Project Workflow
1. Data Loading and Exploration
- Import the required Python libraries.
- Load the house-sales dataset.
- Display the first few records.
- Understand dataset structure and dimensions.
- Generate descriptive statistics.
2. Data Cleaning
- Identify missing values.
- Calculate missing-value percentages.
- Handle missing values using dropna().
- Identify zero values in bedrooms and bathrooms.
- Replace invalid zero values with missing values.
- Fill missing values using median values.
- Detect and remove duplicate records.
3. Feature Engineering
Create new columns to improve data analysis.
Feature	Description
sale_year	Extracts the year from the sale date.
house_age	Calculates the age of the house.
renovation_age	Calculates the time since renovation.
price_per_sqft_living	Calculates price per square foot of living area.
price_per_sqft_lot	Calculates price per square foot of lot area.

4. Exploratory Data Analysis (EDA)
Perform data analysis using different visualizations.

Visualizations included:
- House Price Distribution – Understand the distribution of house prices.
- Bedroom Distribution – Analyze the number of bedrooms.
- Price vs Living Area – Identify the relationship between house prices and living area.
- Correlation Heatmap – Understand relationships between numerical variables.
📊 Data Visualization
The project uses the following visualization libraries:
- Matplotlib
- Seaborn
These visualizations help identify patterns, trends, and relationships in the house-sales dataset.
📁 Expected Output
After completing the data-cleaning process, the cleaned dataset is exported as:
House_Sales_Cleaned.csv
<img width="338" height="252" alt="Screenshot 2026-12-02 110440" src="https://github.com/user-attachments/assets/5eff8edc-d0cc-4fd1-8d18-f15274c50f6a" />
<img width="339" height="272" alt="Screenshot 2026-12-02 110425" src="https://github.com/user-attachments/assets/e0ff7047-0094-43e2-9b0d-e804ccf1e5e9" />
<img width="328" height="276" alt="Screenshot 2026-12-02 110409" src="https://github.com/user-attachments/assets/f7f340d0-8b56-4499-be3b-a6e99e27af86" />
<img width="346" height="273" alt="Screenshot 2026-12-02 110353" src="https://github.com/user-attachments/assets/af0d1bdb-01e4-49a8-bcdc-67c900effbdc" />


▶️ How to Run the Project
Step 1: Download the project files.

Step 2: Install the required libraries.
pip install pandas numpy matplotlib seaborn jupyter


Step 3: Open Jupyter Notebook.
jupyter notebook


Step 4: Open EDA_Task9.ipynb.

Step 5: Run all cells sequentially.

Step 6: View the generated visualizations and cleaned CSV file.
💡 Key Learning Outcomes
- Understanding real-world datasets.
- Performing data cleaning and preprocessing.
- Handling missing and duplicate values.
- Applying feature engineering techniques.
- Performing exploratory data analysis.
- Creating visualizations using Python.
- Extracting meaningful insights from data.
