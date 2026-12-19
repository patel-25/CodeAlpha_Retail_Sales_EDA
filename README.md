# CodeAlpha Data Analytics Internship Tasks

Complete implementation of all **4 Data Analytics tasks** (plus a bonus Retail Sales EDA notebook) for the **CodeAlpha Data Analytics Internship**.

## Repository Structure

```text
CodeAlpha_Data_Analytics/
├── Task1_Web_Scraping/
│   ├── web_scraping.py                  # BeautifulSoup + Requests multi-page scraper (books.toscrape.com)
│   └── books_dataset.csv                # 100 scraped book records (Title, Price, Rating, Availability, URL)
├── Task2_EDA/
│   ├── eda_books.py                     # Questions, schema profiling, IQR outliers, hypothesis tests & data issues
│   ├── eda_summary.txt                  # Full EDA report (n=100)
│   └── eda_overview.png                 # 2x2 diagnostic EDA visualization
├── Task3_Data_Visualization/
│   ├── data_visualization.py            # Matplotlib & Seaborn chart + dashboard generator
│   ├── data_story.md                    # Executive data story and pricing/merchandising recommendations
│   └── charts/
│       ├── books_dashboard.png          # Combined executive KPI & visual dashboard
│       ├── price_distribution.png       # Price histogram & KDE with mean/median markers
│       ├── rating_distribution.png      # Star rating counts
│       ├── price_by_rating.png          # Boxplot + stripplot of price across ratings
│       ├── price_tier_by_rating.png     # Price Tier x Star Rating heatmap
│       └── top_10_expensive_books.png   # Top 10 highest-priced titles
├── Task4_Sentiment_Analysis/
│   ├── product_reviews.csv              # 80 e-commerce customer reviews across 4 categories & 6 months
│   ├── sentiment_analysis.py            # Lexicon polarity, emotion detection, TF-IDF baseline & charts
│   ├── sentiment_results.csv            # Enriched dataset with Sentiment_Score, Sentiment_Label, Emotion
│   ├── sentiment_report.txt             # Sentiment, emotion, category/monthly trends & business insights
│   └── charts/
│       ├── sentiment_distribution.png
│       ├── emotion_breakdown.png
│       ├── sentiment_by_category_and_month.png
│       └── sentiment_wordclouds.png
├── Retail_Sales_EDA/
│   ├── retail_sales_data.csv            # 60 retail transactions across regions, categories & months
│   └── CodeAlpha_Retail_Sales_EDA.ipynb # Executed Jupyter Notebook with full retail sales analysis
├── requirements.txt
└── .gitignore
```

## Setup & Usage

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. **Task 1 — Web Scraping** (requires internet access to scrape live pages; pre-scraped `books_dataset.csv` is included):
   ```bash
   python Task1_Web_Scraping/web_scraping.py
   ```
3. **Task 2 — Exploratory Data Analysis (EDA)**:
   ```bash
   python Task2_EDA/eda_books.py
   ```
4. **Task 3 — Data Visualization**:
   ```bash
   python Task3_Data_Visualization/data_visualization.py
   ```
5. **Task 4 — Sentiment Analysis**:
   ```bash
   python Task4_Sentiment_Analysis/sentiment_analysis.py
   ```
6. **Bonus — Retail Sales EDA Notebook**:
   ```bash
   jupyter notebook Retail_Sales_EDA/CodeAlpha_Retail_Sales_EDA.ipynb
   ```

## Key Insights Snapshot

- **Books Dataset (Tasks 1–3, n = 100):** Mean price **£34.56** (median **£34.78**), zero missing values or duplicates, no IQR outliers, and no statistically significant difference in price across star ratings (Pearson `r = -0.1217, p = 0.2276`; ANOVA `F = 0.6535, p = 0.6258`).
- **Product Reviews Sentiment (Task 4, n = 80):** **62.5%** Positive, **11.2%** Neutral, **26.2%** Negative (**93.8%** agreement with star ratings). Top emotions: *Trust / Satisfaction* (24) and *Joy / Delight* (16); *Books* leads in positive share (68.4%) while *Accessories* shows the highest negative share (33.3%).
