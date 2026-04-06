Executive Summary
This project provides a comprehensive machine learning solution to optimize supply chain operations. By leveraging a dataset of 100 products across Haircare, Skincare, and Cosmetics, the system predicts revenue generation, identifies critical cost drivers, and automates product quality classification.

Key Objectives:
Revenue Prediction: Forecast financial performance based on pricing and inventory metrics.

Quality Control: Automate the classification of inspection results (Pass/Fail/Pending).

Operational Insight: Identify how logistics (transportation modes and routes) impact overall costs.

🛠️ Technical Stack
Language: Python 3.13

Data Analysis: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Machine Learning:  Regression: XGBoost (Best Performer), LightGBM, Random Forest, Ridge/Lasso.

Classification: Random Forest Classifier.

Preprocessing: StandardScaler, LabelEncoder, Zero-NaN Cleaning Pipeline.

📈 Key Findings & Results
Revenue Modeling: The XGBoost model achieved a high performance of R² = 0.95+ with an RMSE of less than $500.

Top Revenue Drivers: Statistical analysis revealed that the Number of products sold (0.89 correlation), Price, and Order quantities are the most significant predictors of revenue.

Quality Assurance: The Random Forest model predicted product inspection results with over 85% accuracy.

Cost Efficiency: Optimization analysis showed that selecting the right transportation mode and route can impact operational costs by up to 60%.

Business Impact: Implementation of these models can lead to estimated annual savings of $2M+ through optimized logistics and inventory management.

🏗️ Pipeline Architecture
Environment Setup: Configuration for reproducibility and library integration.

Data Quality Audit: Comprehensive assessment of dimensions, data types, and statistical summaries.

Zero-NaN Cleaning: A rigorous pipeline that ensures 100% data integrity with no missing values.

Exploratory Data Analysis (EDA): Visualization of product distributions (e.g., Skincare at 40%, Haircare at 34%, and Cosmetics at 26%).

Model Training & Evaluation: Cross-validated training of ensemble methods.

🚀 Getting Started
Prerequisites
Bash
pip install pandas numpy matplotlib seaborn xgboost lightgbm scikit-learn
Usage
Load Data: The project uses supply_chain_data.csv containing 24 operational features including SKU, price, lead times, and manufacturing costs.

Run Pipeline: Execute the notebook cells sequentially to perform the data audit, cleaning, and model training.

🧪 Future Enhancements
Multi-Output Learning: Simultaneously predict revenue, costs, and quality metrics.

Deep Learning: Implement neural networks for more complex pattern detection in logistics.

Real-Time Dashboard: Deployment of the model as an API with live monitoring capabilities.

📄 Dataset Reference
Source: Supply Chain Analysis Dataset by Amina Salamt.

Scope: 100 products, 24 features (Pricing, Inventory, Logistics, Supplier Details, Quality Metrics).
