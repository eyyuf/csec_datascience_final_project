# Superstore Sales Data - Key Insights

Here are the key takeaways and insights derived from the dataset using 5 advanced analytical techniques. No code is included, focusing strictly on data observations.

## 1. Correlation Analysis (Relationships)
We evaluated the numerical relationships between raw sales figures, shipping times, customer purchasing frequencies, and relative metric ratios. 
* **Insight**: Order size and value (`Sales`) absolutely do not impact shipping durations (the correlation approaches exactly `0.0`). Massive, expensive orders are shipped with identical speeds as cheap single items.
* **Insight**: Frequent VIP customers do not spend more money per transaction than first-time customers. The correlation between the number of times a customer orders and their individual `Sales` values is roughly zero. This indicates that to increase revenue from loyal customers, the focus must be on maintaining sheer volume rather than trying to forcefully upsell their usual cart size.

## 2. Crosstab Analysis (Comparisons)
We analyzed how different product categories (Furniture, Office Supplies, Technology) impact the shipping services selected by customers.
* **Insight**: Shoppers maintain identical shipping priorities regardless of what they are buying. Over cross-tabulation, `Standard Class` evenly covers about 58-60% of cases for all three product categories. Even for potentially urgent technology items or cumbersome heavy furniture, fewer than 6% of customers elect for `Same Day` emergency shipping.

## 3. Percentile Analysis (Distribution Statistics)
By breaking overall sales and shipping durations into distinct percentiles instead of basic averages, we investigated the underlying skew of customer spending.
* **Insight**: The vast majority of standard transactions are low-value (the median or 50th percentile sale is just `$54.49`), even though the "average" order mathematically reads higher at `$230.77`. 
* **Insight**: A tiny fraction of transactions heavily bankroll the enterprise. The top 1% of transactions (above the 99th percentile at `$2,480.20`, peaking over `$22,000`) account for a vastly disproportionate amount of the overall revenue total. The dataset is heavily right-skewed.

## 4. Ratio / Derived Metrics (Standardized Indicators)
To better evaluate how orders objectively perform, we engineered new relative metric scores: `Ship_Duration` and `Sales_to_Category_Average_Ratio`.
* **Insight**: The cost variance between a small binder and a wooden office desk means "raw sales numbers" can be highly misleading. Combining them into relative ratio margins (dividing individual sale prices by the exact average of that isolated category) allowed us to identify truly "overperforming" checkout carts cleanly.  
* **Insight**: Overall company `Shipping Duration` averages almost precisely 4 full days, with 90% of absolutely all orders reaching the buyer inside of 6 full days. 

## 5. Cohort & Group-Based Analysis (Chronological Trends)
We grouped the data by the yearly cohorts from 2015 to 2018 to observe chronological macro-improvements.
* **Insight**: General raw activity is booming. Year-over-year platform traction jumped consistently, from 1,953 total orders placed in 2015 to roughly 3,258 in 2018. Total yearly revenue steadily follows suit.
* **Insight**: Crucially, despite vast overall growth, the **Average Order Value is actively dropping**, sliding safely from `$245.70` per average order in 2015 down to roughly `$221.62` in 2018. The company is generating its current financial scale heavily by pushing a higher volume of cheaper transactions rather than selling higher-quality, bulk items.
