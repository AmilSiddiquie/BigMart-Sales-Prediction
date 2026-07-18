# BigMart Sales Prediction

This project focuses on building a predictive machine learning framework to forecast product sales across various BigMart retail outlets. By leveraging historical sales data, the model identifies key product and store attributes that drive revenue, allowing retailers to optimize inventory levels and streamline supply chain management.

## Project Structure
* `BigMart_Sales_Prediction.ipynb`: The primary Jupyter notebook containing data cleaning, exploratory analysis, feature engineering, and model training.
* `README.md`: Project documentation and summary.

## Tech Stack & Core Libraries
* **Environment:** Python (Google Colab)
* **Data Manipulation:** pandas, NumPy
* **Data Visualization:** matplotlib, seaborn
* **Machine Learning:** scikit-learn

## Workflow Details

### 1. Data Preprocessing & Cleaning
* **Missing Value Imputation:** Addressed missing values in critical columns like `Item_Weight` (imputed using the mean weight of that specific item identifier) and `Outlet_Size` (imputed using the mode based on the outlet type).
* **Categorical Encoding:** Converted text-based categories (like `Outlet_Type` and `Item_Fat_Content`) into numerical formats using label encoding and one-hot encoding to make the data compatible with machine learning algorithms.

### 2. Exploratory Data Analysis (EDA)
* Visualized the target variable (`Item_Outlet_Sales`) to discover a right-skewed distribution, indicating that a minority of high-performing products heavily drive overall store revenue.
* Analyzed correlations to discover that the Maximum Retail Price (MRP) of an item is the strongest single predictor of its sales volume.

### 3. Machine Learning Modeling
Trained and evaluated multiple regression algorithms to find the best fit for forecasting:
* **Linear Regression:** Established a baseline model performance.
* **Decision Tree Regressor:** Captured non-linear relationships but showed signs of overfitting on default settings.
* **Random Forest Regressor:** Provided the most stable and accurate predictions by aggregating multiple decision trees, significantly minimizing error variance.

## Key Insights
* **Item MRP:** Products with higher maximum retail prices consistently generate higher sales volumes, making price positioning crucial.
* **Outlet Location & Type:** Tier 3 cities and Supermarket Type 3 outlets yield substantially higher average sales compared to smaller grocery stores, suggesting expansion focus areas.
