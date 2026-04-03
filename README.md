# IBM-HR-Analytics-Clustering
Can machine learning predict who quits next? IBM HR data says yes — with 5 clusters and a $11M business case.
# 🏢 IBM HR Analytics: Who's About to Quit — and Why?
### Employee Attrition & Workforce Clustering using K-Means (k=5) & Hierarchical Clustering

> *16.1% of employees are walking out the door. This project finds out exactly who, why, and how to stop it.*

**Author:** Tariro Kureva | BAN 628-17

---

## 💡 The Business Problem
Every employee who quits costs a company between **$25,000 and $50,000** in recruitment, training and lost productivity. With 1,470 employees and a 16.1% attrition rate, that's potentially **$5.9M–$11.9M walking out the door**.

Traditional HR can't see it coming. This project can.

---

## 💥 The Numbers That Matter

| Stat | Value |
|------|-------|
| 👥 Employees analyzed | 1,470 |
| 📊 Attributes per employee | 35 |
| 🚪 Overall attrition rate | 16.1% (~237 exits) |
| 💸 Est. cost per turnover | $25,000–$50,000 |
| 🔴 Highest risk cluster | C2 — Young At-Risk (28.4%) |
| 🟢 Lowest risk cluster | C5 — Tenured Mgmt (9.3%) |
| 📉 Income spread across clusters | 3.6× ($2,900 → $10,500/month) |
| 🎯 Clusters driving 60% of exits | C2 + C4 combined |

---

## 🗂️ The 5 Employee Segments

| Cluster | Profile | Attrition | Avg Income | Risk Level |
|---------|---------|-----------|------------|------------|
| C1 | Senior High-Earner | 7.2% | ~$8,500/mo | 🟢 Low |
| C2 | Young At-Risk (age 22–30) | 28.4% | ~$3,200/mo | 🔴 Critical |
| C3 | Mid-Career Stable | 12.6% | ~$6,100/mo | 🟡 Moderate |
| C4 | New Hire | 21.8% | ~$2,900/mo | 🔴 High |
| C5 | Tenured Management | 9.3% | ~$10,500/mo | 🟢 Lowest |

> C2 and C4 alone drive ~60% of all voluntary exits. These are your highest priority intervention targets.

---

## 🔑 Key Findings

### 1. Five distinct workforce personalities emerge
PCA of 18 numeric HR variables projects 1,470 employees onto 2 dimensions. Five K-Means clusters are clearly separated — C2 (At-Risk) and C4 (New Hire) cluster near the origin, signalling similar vulnerability profiles despite different career stages.

### 2. The elbow doesn't lie — k=5 is optimal
WCSS (inertia) falls sharply from k=2 to k=5 then plateaus. k=5 delivers the best balance between cluster cohesion and model simplicity. Beyond 5 clusters, you're splitting hairs.

### 3. Young employees are 3× more likely to quit than management
Cluster 2 (Young/At-Risk, age 22–30) peaks at 28.4% attrition — nearly 3× the 9.3% of Cluster 5 (Tenured Management). The talent pipeline is leaking at the entry point.

### 4. Compensation is the single strongest predictor of who stays
Monthly income ranges from ~$2,900 (New Hire) to ~$10,500 (Management) — a 3.6× spread. Low-income clusters consistently show the highest attrition. Pay is not the only factor, but it's the loudest signal.

### 5. Hierarchical clustering independently confirms the story
Ward linkage dendrogram cut at 3 tiers validates the K-Means groupings as 3 broad workforce tiers — cross-method confirmation that these segments are real, not artifacts of the algorithm.

---

## 🛠️ Methods & Pipeline

```
1,470 employees × 35 attributes
        ↓
Select 18 numeric variables
        ↓
StandardScaler → normalize features
        ↓
PCA → reduce to 2 principal components (42.2% variance)
        ↓
Elbow Method → confirm k=5
        ↓
K-Means (k=5) → assign cluster labels
        ↓
Hierarchical Clustering (Ward linkage) → validate segments
        ↓
Profile clusters on income, tenure & attrition
```

**Techniques used:**
- PCA (Principal Component Analysis) — 18 variables → 2 dimensions
- K-Means Clustering (k=5) — Elbow method for optimal k
- Hierarchical Clustering (Ward Linkage) — Dendrogram cut at 3 tiers
- Cross-method validation — K-Means confirmed by Hierarchical

---

## 📦 Dataset
- **Source:** IBM HR Analytics Employee Attrition Dataset (fictional, via Kaggle)
- **Size:** 1,470 employees, 35 attributes
- **Key variables:** Age, MonthlyIncome, YearsAtCompany, Department, JobRole, Attrition
- **Target:** Attrition (Yes/No) + Cluster membership

---

## 💡 Business Recommendations

**1. 🚨 Immediate — Target C2 & C4 with salary reviews + onboarding**
Structured 90-day onboarding programs and immediate compensation reviews for New Hires and Young At-Risk employees. Estimated 30–40% attrition reduction in these segments.

**2. 🗺️ Short-term — Career pathing for C3 Mid-Career employees**
Launch career-pathing and stay-interview programs before pipeline leakage becomes voluntary exit. Mid-career employees are stable now but vulnerable without clear progression paths.

**3. 📊 Long-term — Embed clusters into HR dashboards as early-warning KPIs**
Auto-flag employees drifting toward at-risk cluster profiles. Proactive intervention beats reactive rehiring every time.

---

## ⚠️ Limitations
- Fictional dataset — findings may not generalize to all industries or company sizes
- PCA retains only 42.2% of variance — clustering on reduced dimensions may obscure subtle patterns
- Static cross-section — no time-series data to observe cluster transitions over time
- No causal inference — clustering identifies correlation, not causation

---

## 🔧 Tools & Libraries
- Python
- Pandas / NumPy
- Scikit-learn (KMeans, PCA, StandardScaler)
- SciPy (hierarchical clustering, dendrogram)
- Matplotlib / Seaborn

---

## 📁 Files
| File | Description |
|------|-------------|
| `M5_Lab_Project_IBM_HR_Analytics_Poster.pdf` | Full research poster with all findings and visualizations |

---

## 🔗 Related Projects
👉 [IMDB Sentiment Analysis — NLP & Machine Learning](https://github.com/Tariro-Kureva/IMDB-Sentiment-Analysis-NLP)
👉 [MovieLens Rating Analysis — Collaborative Filtering](https://github.com/Tariro-Kureva/MovieLens-Rating-Analysis)
👉 [Extreme Disaster Events in Southern Africa — Power BI](https://github.com/Tariro-Kureva/Extreme-disaster-events-Southern-Africa)
👉 [IBM HR Analytics — K-Means Clustering & Attrition](https://github.com/Tariro-Kureva/IBM-HR-Analytics-Clustering)
---

*Last updated: April 2026*

