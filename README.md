# Customer Segmentation with RFM and K-means

## Business problem
A UK online gift retailer wants to know which customers to reward,
retain or win back. I grouped customers by buying behaviour so that
marketing can send each group a different message.

## Data
Online Retail II (UCI Machine Learning Repository): 1,067,371 order
lines, Dec 2009 to Dec 2011, 43 countries.

## Method
1. Cleaned the data: removed rows with no customer ID, cancellations,
   zero or negative quantities and prices, and duplicates.
   This removed about 27% of rows (1,067,371 to 779,425).
2. Built RFM features for 5,878 customers: Recency (days since last
   order), Frequency (number of orders), Monetary (total spend).
3. Log-transformed and standardised the features because spend is
   highly skewed (median £868, maximum £580,987).
4. Chose k = 4 for K-means using the elbow method and the silhouette
   score, balancing statistical fit with business usability.

## Results

| Segment | Customers | Revenue share |
|---|---|---|
| Champions | 20% | 74% |
| At Risk | 25% | 16% |
| New & Developing | 21% | 6% |
| Lost / One-time | 34% | 4% |

![Segments](segments_chart.png)

## Recommendations
- **Champions:** protect and reward (loyalty perks, early access).
  They are 20% of customers but 74% of revenue.
- **At Risk:** best growth opportunity. They averaged about £1,949
  but have not bought for around 7 to 8 months, so run a win-back
  campaign now.
- **New & Developing:** encourage a second and third order
  (welcome series, product suggestions).
- **Lost / One-time:** low-cost reactivation only.

## Limitations
Wholesale customers are mixed with retail ones, and the data covers
one retailer. Next steps: add a revenue-by-month analysis and test
whether segments differ in average basket size.

## Tools
Python (pandas, scikit-learn, matplotlib), SQLite
