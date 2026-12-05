Dubai Property Price Insights & AI Prediction
📌 Project Overview
This project analyses Dubai property sales transactions and combines Business Intelligence with Machine Learning to uncover real estate market trends and predict property values.

The solution integrates Python, Machine Learning, and Power BI to help understand:

Which areas have the highest transaction activity
Which areas command premium prices
What property characteristics influence prices
How accurately property values can be predicted
🎯 Business Problem
Dubai's real estate market generates large volumes of transaction data. Investors, analysts, and decision makers often require insights into:

High-demand locations
Property price trends
Premium areas based on price per square metre
Key price-driving factors
Future property price estimation
This project addresses these challenges using analytics and machine learning.

📊 Dataset
Source
Dubai Property Sales Transactions Dataset

Records
144,496 property sales transactions
Key Columns
Area
Property Type
Bedrooms
Off-Plan Status
Transaction Value
Property Size
Price Per Square Metre
🧹 Data Preparation
The dataset was cleaned and transformed using Python.

Data Cleaning Tasks
Removed duplicate records
Handled missing values
Converted date fields
Created business-friendly features
Generated Price Per SQM metric
Prepared modelling dataset
📈 Exploratory Data Analysis
Key questions answered:

Which areas have the highest transaction volume?
Which property types are most popular?
What bedroom configurations are in highest demand?
Which areas have the highest price per square metre?
How do property characteristics influence transaction prices?
🤖 Machine Learning Model
Objective
Predict property transaction values using historical property sales data.

Features Used
Property Area
Property Type
Bedrooms
Area Location
Off-Plan Status
Model
Random Forest Regressor

Model Performance
Metric	Value
R² Score	90.5%
MAE	AED 276,618
RMSE	AED 846,515
🔍 Key Drivers of Property Value
The model identified the following factors as the most influential:

Actual Property Area
Area Location
Property Type
Number of Rooms
Off-Plan Status
📊 Power BI Dashboard
Dashboard Components
KPI Cards
Transactions
Total Sales Value
Median Property Price
Median Price Per SQM
Model Accuracy
Market Analysis
Most Active Areas
Property Type Distribution
Most Demanded Unit Sizes
Top Areas by Price Per SQM
Machine Learning Insights
Key Drivers of Property Value
AI Prediction Performance
🖼 Dashboard Preview
Image/dashboard_final.png

🛠 Tools & Technologies
Analytics
Python
Pandas
NumPy
Machine Learning
Scikit-Learn
Random Forest Regressor
Business Intelligence
Power BI
DAX
Version Control
GitHub
📂 Project Structure
Dubai Real Estate Project
│
├── Dashboard
│   └── Dubai_Property_Price_Insights.pbix
│
├── Data
│   ├── Dubai_Property_Sales_Final_Checked.csv
│   └── Property_Predictions.csv
│
├── Image
│   └── dashboard_final.png
│
├── Model
│   └── Feature_Importance.csv
│
├── Notebook
│   └── Dubai_Property_ML.ipynb
│
└── README.md
🚀 Project Outcome
This project demonstrates the complete analytics workflow:

Data Cleaning
Data Analysis
Business Intelligence
Machine Learning
Data Storytelling
The dashboard provides actionable real-estate insights while the machine learning model predicts property values with 90.5% accuracy.

Author
Geethu

Aspiring Data Analyst | Power BI | Python | Machine Learning