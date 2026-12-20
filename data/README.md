# Data Documentation

## Data Source

The datasets contain historical digital product listings and Chinese-language customer reviews from JD.com, used in the original research project conducted from May to June 2020.

## Dataset Overview

| Original File Name | Description | Purpose |
|---|---|---|
| 京东数码数据.xlsx | 10,922 original product records | Data cleaning and exploratory analysis |
| 京东评论数据.xlsx | Approximately 19,000 customer review records | Sentiment analysis and topic modeling |
| 京东数码数据（已处理）.xlsx | Historical cleaned product dataset | Multiple linear regression and PCA |
| 京东数码数据（含自营）.xlsx | Product dataset including JD-operated retailers | Market and retailer benchmarking |
| 京东数码数据（品牌处理）.xlsx | Dataset with standardized brand names | Brand performance analysis |
| stopwords.txt | Chinese stopword dictionary | Text preprocessing and LDA topic modeling |

## Data Dictionary

| Field | Description |
|---|---|
| Product ID | Product identifier |
| Product Name | Listed product name |
| Category | Digital product category |
| Brand | Product brand |
| Current Price | Listed price in CNY |
| Store Name | Retailer name |
| JD-operated | Whether the retailer is operated by JD.com |
| Review Count | Reported product review volume |
| Product Rating | Product evaluation score |
| Logistics Rating | Logistics fulfillment score |
| After-sales Rating | After-sales service score |
| Positive Review Rate | Proportion of positive reviews |
| Neutral Review Rate | Proportion of neutral reviews |
| Negative Review Rate | Proportion of negative reviews |
| Review Text | Chinese-language customer feedback |

## Data Availability

The original datasets are not publicly distributed in this repository because redistribution permissions have not been verified. The notebooks, aggregate analytical results, visualizations, and research report document the original project workflow.

## Reproducing the Analysis

To reproduce the analysis using authorized copies of the original datasets, place the Excel files and stopword dictionary in `data/raw/`, retaining their original filenames. Alternatively, set the `JD_DATA_DIR` environment variable to the local data directory.

The notebooks retain the original analytical methods and historical results. Some outputs may differ across package versions or due to random sampling in the original NLP workflow.

## Data Limitations

- The datasets represent a historical snapshot of the JD.com marketplace in 2020.
- Review volume is used as a proxy for product popularity rather than verified sales volume.
- The original customer reviews are in Chinese.
- Historical findings should not be interpreted as current market conditions.
