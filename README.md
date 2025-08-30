# Online Customer Behavior & Funnel Analysis

This project analyzes a large e-commerce dataset to understand the customer conversion funnel, identify key drop-off points, and provide data-driven recommendations for business growth.

## Business Problem
For our digital e-commerce product, we need to understand the customer journey from viewing a product to making a purchase. The key business questions are:
1.  What is our overall conversion rate?
2.  At which step are we losing the most customers?
3.  What recommendations can we make to improve performance?

## Methodology
1.  **Data Sourcing:** A sample of 2 million records from a large e-commerce behavior dataset was used.
2.  **ETL (Extract, Transform, Load):** A Python script using the Pandas library was developed to ingest the raw CSV data, clean it by handling missing values and ensuring correct data types, and transform it into an analysis-ready format.
3.  **Funnel Analysis:** The user journey was defined in three key steps: `view`, `cart`, and `purchase`. The number of unique users completing each step was calculated to measure conversion rates.
4.  **Visualization:** The results were visualized using a Plotly funnel chart to clearly communicate the findings.

## Key Findings & Insights
- **Significant Drop-off from 'Cart' to 'Purchase':** The analysis revealed a major drop-off between users adding an item to their cart and completing the purchase.
- **Overall Conversion Rate:** The overall conversion rate from viewing a product to purchasing it is approximately X%. (You will fill this in from your analysis).

## Business Recommendations
Based on the analysis, the following actions are recommended to the product and marketing teams:
- **Optimize the Checkout Process:** Investigate the checkout flow for friction points. Are there too many steps? Are shipping costs a surprise? Simplifying this process could significantly improve the 'cart-to-purchase' conversion rate.
- **Implement Cart Abandonment Campaigns:** Since many users add items to their cart but don't purchase, a targeted email or CRM campaign reminding them of their cart could be highly effective at recovering lost sales.

## Technologies Used
- **Python** (for the analysis workflow)
- **Pandas** (for data manipulation and cleaning)
- **Plotly** (for data visualization)
- **Jupyter Notebook** (as the development environment)
