# Ecommerce-Customer-Segmentation
Customer segmentation using RFM Analysis and K-Means Clustering with Python.


Project Overview
This project focuses on analyzing customer purchasing behaviour and segmenting customers based on their transaction history using RFM Analysis and the K-Means Clustering algorithm.
The goal is to identify different customer groups and help businesses develop better marketing strategies, improve customer retention, and understand customer purchasing patterns.

Objectives
- Analyze customer purchasing behaviour.
- Perform data cleaning and exploratory data analysis.
- Calculate Recency, Frequency, and Monetary values.
- Segment customers based on their purchasing behaviour.
- Apply K-Means clustering to identify customer groups.
- Evaluate clustering performance using the Silhouette Score.

Dataset
The dataset contains retail transaction records with information such as:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Project Workflow
1. Data Collection and Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. RFM Analysis
7. Data Transformation and Standardization
8. K-Means Clustering
9. Model Evaluation
10. Customer Segment Interpretation

RFM Analysis
RFM stands for:

- **Recency:** How recently a customer purchased.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much money a customer spent.

These three features were used to understand customer purchasing behaviour.

Machine Learning Algorithm
K-Means Clustering

K-Means is an unsupervised machine learning algorithm used to group customers based on similarities in their purchasing behaviour.

The final model uses four clusters.
Final Results

- Total customers analyzed: 4,338
- Number of clusters: 4
- Silhouette Score: 0.3375

Customer Segments

| Customer Segment          | Number of Customers |
| Best Customers            | 713 |
| At Risk Customers         | 1,622 |
| Recent Low Engagement     | 837 |
| Potential Loyal Customers | 1,166 |

Business Insights
- Best Customers can be targeted with loyalty rewards and exclusive offers.
- At Risk Customers can be targeted with re-engagement campaigns.
- Recent Low Engagement Customers can be encouraged to purchase more frequently.
- Potential Loyal Customers can be encouraged through personalized offers and loyalty programs.

Conclusion

This project demonstrates how RFM Analysis and K-Means Clustering can be used to understand customer purchasing behaviour and identify meaningful customer segments.
The insights can support data-driven marketing decisions, customer retention strategies, and improved customer relationship management.
