# Amazon Delivery Performance: Sentiment Analysis of TrustPilot Reviews

A text analytics project that uses public TrustPilot reviews to measure how customers feel about Amazon's delivery service and to find the most common delivery problems.

**Tools:** Python · NLP · VADER sentiment analysis · n-gram analysis · Web scraping (Apify) · Tableau

## Research questions

1. What are the most frequent delivery issues and positive points in customer reviews?
2. How does sentiment change across 1–5 star ratings?
3. What is the overall sentiment toward Amazon's delivery?

## Data

- **2,000** Amazon reviews scraped from TrustPilot using **Apify**
- **826** reviews were delivery-related (keyword filter)
- **784** English delivery reviews were kept for the final analysis
- No usernames or personal data were collected.

## Method

1. **Collection:** web scraping with Apify (review text, star rating, date, language).
2. **Pre-processing in Python:** tokenisation, noise removal and text normalisation.
3. **Sentiment analysis:** rule-based **VADER** compound scores labelled as positive, neutral or negative.
4. **Topic extraction:** n-gram frequency analysis to surface recurring delivery issues.
5. **Visualisation:** dashboards built in **Tableau**.

## Key findings

- **Negative sentiment dominates**, making up more than half of delivery reviews.
- The most common problems are **delivery delays**, **lost packages (~17%)**, **missing items (~16%)**, courier behaviour, damaged packages and tracking issues.
- 1–2 star reviews are mostly negative, 3 stars carry most neutral reviews and 4–5 stars are mostly positive. Neutral reviews are rare overall (~3%).

## Files

- `Amazon_Delivery_Sentiment_Report.docx`: full research report

