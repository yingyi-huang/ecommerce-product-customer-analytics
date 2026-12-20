# E-commerce Product & Customer Analytics (JD.com)

**Author:** Yingyi Huang  
**Original Project:** May – June 2020  
**Portfolio Edition:** December 2026  
**Project Type:** Undergraduate Analytics Project

> This project was originally completed in Chinese in 2020.
> The English portfolio edition was prepared in 2026 with
> AI-assisted translation, code documentation, formatting, and chart recreation.
> The original research objectives, analytical methods,
> and historical findings have been retained.

## Project Overview

This project analyzes historical digital product listings
and customer reviews from JD.com to understand market
performance, competitive positioning, product popularity,
and customer satisfaction.

## Dataset

- 10,922 product records
- 19,000+ customer review records
- 10 digital product categories

## Business Questions

- Which product categories attract the highest customer engagement?
- How do leading brands and retailers differ in market performance?
- Which product attributes are associated with product popularity?
- What factors matter most to customers?

## Tools & Methodologies

| Area | Tools and Methods |
|---|---|
| Data Preparation | Python, Pandas, NumPy |
| Exploratory Analysis | Tableau, Matplotlib, Seaborn |
| Competitive Benchmarking | Product, brand and retailer comparisons |
| Statistical Modeling | Multiple Linear Regression, PCA |
| Customer Analytics | Sentiment Analysis, LDA Topic Modeling |
| NLP | Jieba, SnowNLP |

## Analytical Workflow

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Brand and retailer benchmarking
4. Regression and principal component analysis
5. Customer sentiment and topic analysis
6. Business insights and research reporting

## Key Findings

### Market Performance

- Tablets and headphones accounted for approximately 60%
  of total recorded reviews.
- DSLR cameras achieved the highest positive-review rate
  among the analyzed product categories, at approximately 91%.
- JD-operated retailers recorded higher average review
  volumes and positive-review rates than third-party
  retailers in the sample.

### Statistical Modeling

- Applied multiple linear regression to investigate
  factors associated with product popularity.
- Reduced 13 explanatory variables to four principal
  components using PCA.
- The PCA-based regression explained approximately 74%
  of the observed variation in the target variable
  within the modeling sample.

### Customer Insights

Sentiment analysis indicated that approximately 89%
of customer reviews were positive.

Topic modeling and review analysis revealed four
recurring customer satisfaction themes:

- Product quality and performance
- Value for money
- Delivery and fulfillment
- Product functionality and user experience

## Business Implications

- Identify competitive product categories and positioning
  opportunities through market benchmarking.
- Evaluate retailer performance using customer engagement
  and satisfaction indicators.
- Prioritize product features and service attributes
  that customers frequently discuss.

## Selected Visualizations

### Market Structure

![Review Share by Category](visualizations/01_review_share_by_category.png)

### Customer Satisfaction

![Positive Review Rate](visualizations/02_positive_review_rate.png)

### Retailer Performance

![Retailer Comparison](visualizations/03_retailer_comparison.png)

### Competitive Benchmarking

![Tablet Brand Benchmarking](visualizations/04_tablet_brand_benchmark.png)

### Statistical Analysis

![Correlation Heatmap](visualizations/05_correlation_heatmap.png)


## Repository Structure

| Directory | Contents |
|---|---|
| [data](./data) | Dataset documentation and data dictionary |
| [notebooks](./notebooks) | Python data cleaning, statistical modeling and NLP |
| [visualizations](./visualizations) | Tableau visualizations and benchmarking |
| [reports](./reports) | Full English research report |
| [requirements.txt](./requirements.txt) | Python dependencies |

## Data Availability & Limitations

The original datasets are not publicly distributed because
redistribution permissions have not been verified.

Review volume is used as a proxy for product popularity,
rather than verified sales.

This project represents a historical snapshot of the
JD.com marketplace in 2020. The portfolio edition
preserves the original research methods and findings,
with English documentation for accessibility.

## Author

Yingyi Huang

[LinkedIn](https://www.linkedin.com/in/yingyi-huang-878955425/)
