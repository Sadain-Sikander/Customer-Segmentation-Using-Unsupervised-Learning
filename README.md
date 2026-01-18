# Customer Segmentation Using Unsupervised Learning (K-Means)

##  Objective
The objective of this project is to segment mall customers based on their spending behavior using unsupervised learning techniques. By identifying distinct customer groups, the project aims to provide actionable insights and targeted marketing strategies for each segment.

---

##  Dataset
**Mall Customers Dataset**

The dataset contains customer demographic and behavioral information, including:
- CustomerID
- Gender (labeled as `Genre` in the dataset)
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

##  Approach
The project follows a structured data analysis and machine learning workflow:

1. **Data Loading & Cleaning**
   - Loaded the dataset using pandas
   - Checked for missing values and data consistency
   - Renamed the column `Genre` to `Gender` for clarity

2. **Exploratory Data Analysis (EDA)**
   - Analyzed age distribution
   - Visualized relationships between annual income and spending score
   - Examined feature correlations

3. **Feature Selection & Scaling**
   - Selected `Annual Income (k$)` and `Spending Score (1–100)` for clustering
   - Applied standard scaling to normalize the data

4. **K-Means Clustering**
   - Used the Elbow Method to determine the optimal number of clusters
   - Applied K-Means clustering to segment customers

5. **Dimensionality Reduction & Visualization**
   - Used PCA to visualize clusters in 2D space
   - Applied t-SNE for enhanced cluster visualization

6. **Cluster Interpretation**
   - Analyzed customer behavior in each cluster
   - Proposed marketing strategies tailored to each segment

---

##  Results & Findings
The analysis identified **5 distinct customer segments**, each with unique spending patterns and income levels. These segments can be leveraged to design targeted marketing campaigns, improve customer engagement, and optimize business strategies.

### Example Insights:
- High-income, high-spending customers are ideal for premium and loyalty programs
- Low-income, low-spending customers respond better to budget-friendly promotions
- Moderate customers benefit from personalized offers and recommendations

---

##  Tools & Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Conclusion
K-Means clustering effectively grouped customers based on their purchasing behavior. Dimensionality reduction techniques helped visualize and interpret clusters, enabling data-driven marketing strategy development.

---

##  Repository Structure
customer-segmentation-kmeans/
├── Mall_Customers.csv
├── customer_segmentation.ipynb
└── README.md

---

## 🔗 Author
**Sadain Sikandar**  
BS IT Undergraduate | Data Analytics & Machine Learning Enthusiast
