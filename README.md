# Customer Analytics for Credit Risk Profiling & Behavioral Segmentation

## 📌 Project Overview

This project applies **K-Means Clustering** to segment credit card customers based on their financial behaviors — spending habits, cash advance usage, and repayment capacity. The goal is to translate raw transactional data into **actionable business recommendations** for risk mitigation, debt management, and revenue growth.

**Dataset:** 8,950 credit card customer records (spending, credit utilization, cash advance, and payment behavior metrics)

**Tools & Technologies:**
- Python (Pandas, NumPy)
- Scikit-learn (K-Means Clustering, StandardScaler)
- Data Visualization (Matplotlib, Seaborn)

**Workflow:** Data preprocessing → Feature engineering → Optimal cluster selection (Elbow Method) → K-Means clustering → Cluster profiling → Business recommendation mapping

---

## Executive Summary & Actionable Recommendations

### 1. High-Risk Revolvers (Cluster 2)

Customers with near-maxed credit utilization, high cash advance usage, and below-average repayment ratios — signaling liquidity stress.

**Recommendation:** Implement early-warning alerts, freeze credit limit increases, and proactively offer debt restructuring or conversion of credit card balances into fixed monthly installment loans to prevent non-performing loans (NPLs).

### 2. Credit-Dependent Customers (Cluster 0)

Customers with high outstanding balances and credit limits who still meet minimum payments, generating steady interest income for the bank.

**Recommendation:** Monitor cash advance behavior closely; if payment delays emerge, offer debt consolidation campaigns to ease interest burden while keeping customers current on payments.

### 3. Responsible Customers (Cluster 1)

The largest customer segment — low credit utilization, minimal cash advances, and disciplined repayment (full or above minimum).

**Recommendation:** Launch targeted promotions (cash back, bonus points) tied to spending thresholds to drive active usage and strengthen retention.

### 4. Premium Active Customers (Cluster 3)

Customers with the highest purchase volumes and very low outstanding balances, typically paying in full — a key source of interchange fee revenue.

**Recommendation:** Prioritize long-term relationship retention through VIP privileges, card tier upgrades, and cross-selling other financial products (mutual funds, home loans) to expand revenue opportunities.

---

## 📈 Strategic Summary

| Segment | Priority | Business Goal |
|---|---|---|
| High-Risk Revolvers | High | Risk Mitigation |
| Credit-Dependent Customers | Medium-High | Debt Management |
| Responsible Customers | Medium | Retention & Usage |
| Premium Active Customers | High | Revenue Growth & Cross-sell |

---

## How to Run

1. Clone this repository
2. Install dependencies: `pip install pandas numpy scikit-learn matplotlib seaborn`
3. Open `Customer_Risk_Profiling.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells to reproduce the clustering analysis and visualizations

## Repository Contents

- `Customer_Risk_Profiling.ipynb` — full analysis notebook (preprocessing, clustering, profiling)
- `elbow_method.png` — optimal cluster selection visualization
- `cluster_distribution.png` — customer distribution across segments
- `cluster_profile.png` — behavioral profile comparison across clusters
