# Analyzing Customer Satisfaction Towards Apple Products Using Social Media Analytics

A multi-layer **big data** social media analysis of Apple products using **YouTube, X (Twitter) and Google Trends**, built with **PySpark, VADER and NetworkX**.

> CCDS-431 Social Web Analytics – University of Jeddah
> Team: Ghala Alghamdi, Layan Almalki, Raha Alsarwani

---

## Business Question

How satisfied are customers with Apple products (iPhone, iPad, MacBook, Apple Watch, AirPods), and how do **interest, discussion and sentiment** change around product launches?

## Key Findings

| # | Finding | Layers |
|---|---|---|
| 1 | Most opinions are positive: **45.4% positive** vs **19.1% negative**. | Text |
| 2 | **Popularity is not satisfaction**: iPhone leads search (69.6%) and views, but MacBook has the highest satisfaction and iPad the lowest. | Search + Action + Text |
| 3 | **Launches multiply discussion ~4× but do not change satisfaction.** | Search + Action + Text |
| 4 | Accounts with **100K+ followers wrote 3.1% of tweets but received 52.2% of likes**. | Network + Action |
| 5 | On YouTube, **negative comments receive the most likes**, so complaints spread. | Action + Text |
| 6 | Every product has its own search season: iPhone in September, MacBook in March, Apple Watch and AirPods in Nov–Dec. | Search |

<p align="center">
  <img src="figures/Figure9_Product_Scorecard.png" width="80%">
</p>

---

## Data

| Platform | Layers | Collection method | Period | Records | Size |
|---|---|---|---|---|---|
| YouTube comments | Text, Action | Collected by the team (YouTube Data API v3) | 2015 – 2026 | 355,541 | 77.0 MB |
| YouTube videos | Action | Collected by the team (YouTube Data API v3) | 2026 | 454 | 0.06 MB |
| X (Twitter) | Text, Action, Network | Public dataset – [Kkoustubh/iPhone14Tweets](https://huggingface.co/datasets/Kkoustubh/iPhone14Tweets) | Jul – Sep 2022 | 144,245 | 48.4 MB |
| Google Trends | Search Engine | Weekly export from [Google Trends](https://trends.google.com/) | 2021 – 2026 | 262 weeks | 0.01 MB |
| **Total** | 4 layers | | | **500,048** | **≈ 0.12 GB** |

The full datasets are not included because of their size. Small samples are in [`data_samples/`](data_samples/).

---

## Big Data Pipeline

```
Collect  ──►  Clean  ──►  Store  ──►  Integrate  ──►  Analyse
 API +        PySpark     Parquet      PySpark        VADER · NetworkX
 Hugging Face             (partitioned               · Cross-layer
                          by platform)
```

| Step | How it handles large volume |
|---|---|
| **Collect** | Batching (100 comments per request), pagination (`pageToken`), quota handling with resume-from-file |
| **Clean** | PySpark: duplicates, missing and empty text removed (500,048 → 499,933) |
| **Store** | Parquet – compressed, columnar, partitioned by platform |
| **Integrate** | All platforms combined into one Spark DataFrame with shared columns |
| **Analyse** | Sentiment scored with a Spark UDF on 499,671 texts |

---

## Analysis

| Layer | Technique | Output |
|---|---|---|
| **Text** | VADER sentiment (positive / neutral / negative), word cloud | Customer satisfaction and main topics |
| **Action** | Views, likes, comments, retweets, replies | Engagement per product |
| **Network** | Mention graph & hashtag graph – PageRank, betweenness, Louvain communities (modularity 0.83) | Influential accounts and communities |
| **Search Engine** | Weekly trends, peak detection (mean + 2 SD), seasonality, growth | Interest per product and launch peaks |
| **Cross-Layer** | Layers linked by **week** and **product**; Pearson correlation; launch vs normal weeks | Insights not visible in a single layer |

<p align="center">
  <img src="figures/Figure5_Mention_Network.png" width="48%">
  <img src="figures/Figure7_Search_Trends.png" width="48%">
</p>
<p align="center">
  <img src="figures/Figure10_iPhone14_Launch.png" width="80%">
</p>

---

## Business Recommendations

1. Analyse the negative comments about **iPad and AirPods** and fix the top complaints.
2. Add **customer-support capacity in September**, when discussion grows about 4×.
3. **Time campaigns by product season**: iPhone (Sep), MacBook (Mar), Apple Watch & AirPods (Nov–Dec).
4. **Partner with trusted reviewers** and Apple news sites, who drive most of the reach.
5. **Reply quickly to highly liked complaints** on YouTube.
6. **Promote MacBook**, which has the highest satisfaction and fastest search growth (+66%).
7. **Filter bots and spam** from brand monitoring.

---

## Repository Structure

```
├── Apple_Social_Web_Analytics.ipynb   # Full code (commented)
├── data_samples/                       # 1,000-row samples + small files
├── figures/                            # Charts used in the report
├── report/Apple_Report.pdf             # Final report
└── README.md
```

## How to Run

1. Open `Apple_Social_Web_Analytics.ipynb` in **Google Colab**.
2. Run the first cell to install the libraries:
   ```bash
   pip install pyspark google-api-python-client vaderSentiment networkx wordcloud datasets
   ```
3. Either **re-collect the data** (the YouTube cells ask for a YouTube Data API key) or **upload the CSV files** and skip the collection cells.
4. Run the remaining cells in order. The files in `data_samples/` can be used for a quick test (results will differ from the report).

## Tools

Python · PySpark · Parquet · YouTube Data API v3 · Hugging Face Datasets · pandas · VADER · NetworkX · Matplotlib · Seaborn · WordCloud · SciPy · Google Colab

## Limitations

- X data covers only Jul–Sep 2022, while YouTube covers 2015–2026.
- VADER works best on English and may miss sarcasm.
- Some tweets come from bots and giveaway accounts.
- Google Trends values are relative (0–100), not search counts.
