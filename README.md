# 🛍️ Customer Segmentation with K-Means & PCA

An end-to-end unsupervised machine learning and business analytics project to segment retail customers based on demographics, annual income, and spending behavior—translating algorithmic clusters into actionable marketing strategies.

---

## 📌 Project Overview
Treating all customers the same leads to wasteful marketing budgets and missed conversion opportunities. By combining **Principal Component Analysis (PCA)** for dimensionality reduction and **K-Means Clustering**, this project groups 200 customers into **6 distinct behavioral personas** and builds tailored marketing campaigns for each segment.

---

## 📂 Project Structure

```text
Customer Segmentation/
│
├── data/
│   ├── raw/
│   │   └── Mall_Customers.csv          # Original untouched dataset (200 customers, 5 features)
│   └── processed/
│       └── segmented_customers.csv     # Final dataset with cluster IDs & named personas
│
├── notebooks/
│   └── 01data.ipynb                    # Full analysis: Cleaning, Scaling, PCA, K-Means & Profiling
│
├── outputs/
│   └── reports/
│       └── business_insights.md        # Executive summary & segment-by-segment marketing strategy
│
├── .gitignore                          # Git ignore file for Python & Jupyter
├── requirements.txt                    # Environment dependencies
└── README.md                           # Project documentation
```

---

## 📊 Key Results & Customer Personas (`k = 6`)

| Cluster | Persona Name | Customers | Avg Age | Avg Income | Avg Spending Score | Strategic Focus |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **4** | 🌟 **VIP High-Rollers** | 23 | 32.1 | \$90.0k | **81.4** | VIP exclusivity & retention |
| **5** | 💎 **Frugal Wealthy** | 29 | 36.5 | \$89.5k | **18.0** | High-value conversion opportunity |
| **1** | 🔥 **Young Trendsetters** | 38 | 28.1 | \$58.3k | **71.3** | Social media & impulse drops |
| **2** | 🛍️ **Young Budget Shoppers** | 34 | 26.0 | \$39.5k | **59.5** | Student deals & loyalty points |
| **0** | ⚖️ **Mature Moderates** | 41 | 50.6 | \$49.7k | **40.1** | Cross-selling & family promos |
| **3** | 🛡️ **Conservative Seniors** | 35 | 55.6 | \$52.8k | **36.2** | Trust, comfort & in-store service |

👉 Read the full strategic breakdown in **[outputs/reports/business_insights.md](outputs/reports/business_insights.md)**.

---

## 🚀 Completed Workflow
- [x] **Project Architecture & Setup**: Structured repository with raw/processed data, notebooks, and reports.
- [x] **Data Ingestion & Integrity Checks**: Confirmed 0 null values, 0 duplicates, and validated column types.
- [x] **Data Preprocessing & Scaling**: Encoded `gender` (`Female: 0`, `Male: 1`) and standardized features using `StandardScaler` ($\mu = 0, \sigma = 1$).
- [x] **PCA Dimensionality Reduction**: Analyzed explained variance (`PC1: 33.7%`, `PC2: 26.2%`, `PC3: 23.3%`, `PC4: 16.8%`) and built Scree Plot + 2D projection.
- [x] **Optimal Cluster Evaluation**: Evaluated $k = 1..10$ via Elbow Method (Inertia) and Silhouette Score, selecting `k = 6` for actionable business granularity.
- [x] **K-Means Modeling & 2D Visualization**: Clustered standardized 4D data and visualized named personas in 2D PCA space.
- [x] **Customer Profiling & Business Storytelling**: Built segment profiles, exported `segmented_customers.csv`, and documented marketing strategies.

---

## 🛠️ Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/preethi6379/Customer-Segmentation.git
   cd "Customer-Segmentation"
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```
