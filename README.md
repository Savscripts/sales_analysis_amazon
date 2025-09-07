# Amazon Sales Analysis

## Project Overview

This project analyzes an **Amazon e-commerce sales dataset** to uncover
meaningful business insights. With over **128,000 records**, the dataset
captures details about orders, fulfillment channels, categories,
quantities, revenues, and shipping locations.

The primary aim is to **apply business analytics techniques** to explore
sales performance, operational bottlenecks, and customer behavior, while
demonstrating hands-on use of Python for real-world data analysis.

------------------------------------------------------------------------

## Methodology

1.  **Data Cleaning & Preparation**
    -   Removed or handled missing values (e.g., postal codes,
        amounts).\
    -   Converted data types such as `Date` into proper datetime
        format.\
    -   Standardized categories and fulfillment values for consistency.\
    -   Filtered out records with no revenue (`NaN` in Amount).
2.  **Exploratory Data Analysis (EDA)**
    -   **Descriptive Statistics**: Summary of orders, revenue, and
        quantities.\
    -   **Temporal Analysis**: Monthly/weekly sales performance and
        seasonality.\
    -   **Categorical Analysis**: Sales distribution by product
        category, size, and fulfillment type.\
    -   **Geographic Analysis**: Sales concentration by city and state.\
    -   **Operational Metrics**: Courier status, cancellations, and
        returns.
3.  **Visualization & Insights**
    -   Used **Matplotlib and Seaborn** for charts like bar plots, line
        plots, and heatmaps.\
    -   Highlighted trends in **top categories**, **customer regions**,
        and **fulfillment efficiency**.

------------------------------------------------------------------------

## Key Insights

-   **Top Categories & Products**
    -   Shirts, T-shirts, and Trousers dominate sales volume and
        revenue.\
    -   Larger sizes (XL, 3XL) have high demand, showing inclusivity
        opportunities.
-   **Sales Channels & Fulfillment**
    -   The majority of sales were via **Amazon.in Standard Shipping**.\
    -   Orders fulfilled directly by Amazon showed higher delivery
        success than merchant-fulfilled orders.
-   **Revenue Trends**
    -   Revenue shows **month-end spikes**, possibly driven by sales
        campaigns or promotions.\
    -   Seasonality plays a role in demand --- apparel sales peak in
        festive months.
-   **Geographic Trends**
    -   **Maharashtra, Karnataka, and Tamil Nadu** were top contributors
        to overall sales.\
    -   Tier-1 cities like Mumbai, Bengaluru, and Chennai drive most of
        the orders.
-   **Operational Observations**
    -   A considerable portion of cancellations occurred in categories
        like Blazers and Shoes.\
    -   Courier delays were concentrated in specific regions, hinting at
        supply chain challenges.\
    -   **B2B sales** form a smaller but notable share, indicating
        potential for wholesale expansion.

------------------------------------------------------------------------

## Tools & Technologies

-   **Python** (Pandas, NumPy for data manipulation)\
-   **Matplotlib & Seaborn** (data visualization)\
-   **Jupyter Notebook** (exploration and documentation)\
-   **CSV dataset** from Amazon sales exports

------------------------------------------------------------------------

## How to Run the Project

1.  Clone this repository.\

2.  Install dependencies:

    ``` bash
    pip install pandas numpy matplotlib seaborn
    ```

3.  Launch the notebook:

    ``` bash
    jupyter notebook "Amazon Sales Analysis.ipynb"
    ```

4.  Load `Amazon Sale Report.csv` and run through the analysis cells.

------------------------------------------------------------------------

## Business Impact

By analyzing raw transactional data, the project demonstrates how
**data-driven decisions** can help:\
- Improve **inventory planning** by aligning stock with high-demand
categories.\
- Optimize **supply chain** by addressing courier delays in certain
regions.\
- Design targeted **marketing strategies** for high-value cities and
states.\
- Reduce **returns and cancellations** through better fulfillment
monitoring.

------------------------------------------------------------------------

This project represents a **practical application of 
analytics** in e-commerce, showing how structured analysis can uncover
opportunities for efficiency and growth.
