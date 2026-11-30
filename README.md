# 🧬 ShopperDNA: Customer Segmentation of a Shopping Centre

**Who are the customers, and who is worth targeting?** This project groups 200 shopping-centre customers into **6 behavioural segments** with unsupervised machine learning. It compares hierarchical clustering with K-means and turns the result into marketing actions. It then **stress-tests the clustering**: adding just 1–10 fake customers is enough to change the results.

![Customer segments](images/segments_scatter.png)

## Highlights

- **6 segments found:** K-means (k = 6) reached a silhouette score of **0.428**, and Ward hierarchical clustering with 6 clusters reached **0.420**. Two independent methods agree on the number of segments.
- **Income alone does not predict spending.** The two high-income segments behave in opposite ways: one spends heavily, the other hardly at all.
- **4 linkage methods compared** (single, average, complete, Ward) for k = 2–10.
- **Manipulation experiment:** 3 attacks that change cluster membership for every k from 2 to 10, using 1–10 crafted records.

## The six segments

| Segment | Customers | Avg age | Avg income (k$) | Avg spending score | Suggested action |
|---|---:|---:|---:|---:|---|
| 💎 Affluent Big Spenders | 39 | 33 | 87 | 82 | VIP and loyalty programme, premium brands |
| 🔥 Young Trendsetters | 23 | 25 | 25 | 78 | Student offers, social media, fashion and entertainment |
| 🌱 Young Mainstream | 39 | 27 | 57 | 48 | Personalised offers to grow spending |
| 🏡 Mature Mainstream | 45 | 56 | 54 | 49 | Convenience, services and comfort |
| 💰 Wealthy Savers | 33 | 42 | 89 | 17 | **Largest untapped potential:** premium stores, find out why they spend elsewhere |
| 🏷️ Budget Conscious | 21 | 46 | 26 | 19 | Discounts, bundles and value campaigns |

![Segment profiles](images/segment_profiles.png)

## Method

1. **Data cleaning:** merged an inconsistent gender label (`M` → `Male`) and checked for missing values.
2. **Exploratory analysis:** spending by age and income bands.
3. **Scaling:** compared min-max scaling and standardisation, and showed how one outlier distorts min-max scaling. Standardised features were used.
4. **Hierarchical clustering:** 4 linkages × k = 2–10, compared with the silhouette score, plus a Ward dendrogram.
5. **K-means:** elbow plot and silhouette scores, then compared with Ward.
6. **Segment profiling** and business interpretation.
7. **Robustness test** with crafted data points.

| Exploration | Model selection |
|---|---|
| ![EDA](images/eda_spending.png) | ![K-means vs Ward](images/kmeans_vs_ward.png) |

![Linkage comparison](images/linkage_comparison.png)

*With 5 clusters, single linkage puts 195 of the 200 customers into one cluster. Ward and complete linkage give balanced groups.*

## Can clustering be manipulated?

Rules: existing data and the method stay unchanged, at most 10 new customers can be added, and every value must stay within the real data range. The data is re-standardised and re-clustered for every k from 2 to 10.

| Attack | Linkage | Goal | Fake records needed | Result |
|---|---|---|---:|---|
| Give a lonely customer company | Single | Customer 0003 is always alone → not alone | **1** | ✅ for all k = 2–10 |
| Bring two customers together | Average | 0012 and 0021 are always apart → same cluster | **10** | ✅ for all k = 2–10 |
| Split two similar customers | Complete | 0127 and 0137 are always together → apart | **1** | ✅ for all k = 2–10 |

**Takeaway:** changing 0.5–5% of the data can quietly change "objective" unsupervised results. Data provenance checks, duplicate detection and stability testing should come before business decisions.

## Repository structure

```
├── customer_segmentation.ipynb   # full analysis with outputs
├── data/shopping_centre.csv      # 200 customers: gender, age, income, spending score
├── images/                       # charts used in this README
└── requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```

## Tech stack

Python · pandas · NumPy · scikit-learn (AgglomerativeClustering, KMeans, PCA, silhouette) · SciPy · Matplotlib · Seaborn

## Possible next steps

- Add behavioural features such as visit frequency, store categories and basket size.
- Try density-based clustering (DBSCAN or HDBSCAN) and Gaussian mixtures.
- Track how customers move between segments over time.

---
*The analysis is based on a university data-analysis exercise and has been extended into a standalone project.*
