# Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project performs **Customer Segmentation** using the **K-Means Clustering** algorithm. The objective is to divide customers into different groups based on their purchasing behavior so businesses can better understand their customers and make data-driven marketing decisions.

The project includes data preprocessing, exploratory data analysis (EDA), feature scaling, finding the optimal number of clusters using the Elbow Method, training the K-Means model, and visualizing the customer segments.

---

## 📂 Project Structure

```
Customer-Segmentation/
│
├── Customer_segmentation.ipynb      # Jupyter Notebook
├── customer_dataset.csv             # Dataset
├── README.md                        # Project Documentation
└── requirements.txt                 # Python dependencies (optional)
```

---

## 📊 Dataset

The dataset contains customer information with the following attributes:

| Column | Description |
|----------|-------------|
| CustomerID | Unique customer ID |
| Gender | Male or Female |
| Age | Customer's Age |
| Annual Income (k$) | Annual Income in Thousand Dollars |
| Spending Score (1-100) | Spending Score assigned by the shopping mall |

**Dataset Size**
- Rows: 5000
- Columns: 5

> The dataset used in this project is **synthetic but statistically realistic** and created for educational and machine learning purposes.

---

## 🎯 Objective

- Analyze customer purchasing behavior.
- Group customers into meaningful clusters.
- Visualize customer segments.
- Help businesses identify different customer categories.

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📚 Libraries

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## ⚙️ Workflow

### 1. Import Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

### 2. Load Dataset

```python
df = pd.read_csv("customer_dataset.csv")
```

---

### 3. Exploratory Data Analysis

- View dataset
- Check shape
- Check columns
- Missing values
- Data types
- Summary statistics

---

### 4. Data Preprocessing

- Encode categorical features (Gender)
- Select important features
- Standardize numerical values using StandardScaler

---

### 5. Feature Scaling

```python
StandardScaler()
```

Scaling ensures all features contribute equally during clustering.

---

### 6. Find Optimal Number of Clusters

The **Elbow Method** is used to determine the optimal number of clusters.

```python
KMeans()
```

The Within Cluster Sum of Squares (WCSS) is calculated for different values of K.

---

### 7. Train K-Means Model

```python
kmeans = KMeans(
    n_clusters=3,
    random_state=42
)
```

The model assigns every customer to one of the clusters.

---

### 8. Visualization

The customer clusters are visualized to understand purchasing patterns and customer behavior.

---

## 📈 Output

The model groups customers into different segments based on:

- Age
- Annual Income
- Spending Score

These clusters help identify customer categories such as:

- High Income – High Spending
- High Income – Low Spending
- Medium Income Customers
- Budget Customers

---

## 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/customer-segmentation.git
```

Navigate to the project folder

```bash
cd customer-segmentation
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook

```bash
jupyter notebook
```

Run

```
Customer_segmentation.ipynb
```

---

## 📌 Applications

- Customer Segmentation
- Targeted Marketing
- Personalized Recommendations
- Business Intelligence
- Customer Relationship Management (CRM)
- Market Basket Analysis

---

## 📷 Sample Visualization

Typical outputs include:

- Elbow Method Graph
- Customer Cluster Plot
- Distribution Graphs
- Correlation Heatmap

---

## 🔮 Future Improvements

- Use DBSCAN clustering
- Use Hierarchical Clustering
- Build a Streamlit Web App
- Deploy on Render or Hugging Face
- Add real-time customer prediction
- Compare multiple clustering algorithms

---

## 👨‍💻 Author

**Kunj Godhasara**

B.Tech in Artificial Intelligence & Machine Learning

---

## ⭐ If you found this project useful, don't forget to star the repository!
