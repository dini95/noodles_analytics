&#x20;**Power BI Report Guide** 



&#x20;**1. Overview**

The Noodles Crypto Analytics report was developed using Power BI Desktop and MySQL (`noodles\_dw`).



The report provides insights into cryptocurrency engagement, social media activity, platform performance, and engagement trends.



&#x20;**2. Report Pages**



\### Page 1 – Executive Dashboard

Provides an overview of cryptocurrency engagement.



\- Displays top-performing cryptocurrencies.

\- Compares total engagements and average engagement scores.

\- Highlights the most popular cryptocurrencies.

\- Uses a Top N filter to display the top 10 currencies.



&#x20;**Page 2 – Time Series Analysis**

Shows how cryptocurrency engagement changes over time.



\- Displays daily total engagements.

\- Tracks social media post activity.

\- Compares likes, comments, and retweets over time.

\- Includes date filtering.



&#x20;**Page 3 – Platform Analysis**

Compares social media performance across platforms.



\- Displays engagement by platform (Twitter and Reddit).

\- Compares total engagements, likes, and retweets.

\- Shows average engagement scores for each platform.



**Page 4 – Currency Deep Dive**

Provides detailed insights into individual cryptocurrencies.



\- Allows users to select a cryptocurrency using a slicer.

\- Displays engagement trends over time.

\- Shows engagement distribution across social media platforms.

\- Supports drill-through from the Executive Dashboard.



&#x20;**3. Interactive Features**



The report includes the following interactive features:



\- \*\*Date Slicer:\*\* Filters report data by date across all pages.

\- \*\*Currency Slicer:\*\* Filters data for a selected cryptocurrency.

\- \*\*Top N Filter:\*\* Displays the highest-performing cryptocurrencies.

\- \*\*Drill-through:\*\* Allows users to explore detailed information about a selected cryptocurrency.

\- \*\*Cross-filtering:\*\* Selecting data in one visual updates related visuals.

\- \*\*Tooltips:\*\* Provides additional information when hovering over visuals.



&#x20;**4. Data Sources**



The report connects to the MySQL database `noodles\_dw`.



The following eight tables and views are used:



\- `vw\_ExecutiveDashboard`

\- `vw\_TimeSeries`

\- `vw\_SocialAnalytics`

\- `vw\_PlatformDaily`

\- `FactSocialEngagement`

\- `DimDate`

\- `DimCurrency`

\- `DimPlatform`



Relationships were created between fact, dimension, and reporting tables to support filtering and analysis.



&#x20;**5. DAX Measures**



DAX measures were created to calculate key engagement metrics, including:



\- Total Engagements

\- Total Likes

\- Total Comments

\- Total Retweets

\- Average Engagement Score

\- Engagement by Platform

\- Platform Engagement Share

\- Engagement Rank

\- Engagement Today

\- Engagement Yesterday

\- Engagement Change %



These measures support calculations, comparisons, and report visualisations.



**6. Report Deliverables**



The completed Power BI report is saved as:



`reports/NoodlesCrypto\_TopPerformers.pbix`



Screenshots of the report pages are saved in:



`reports/screenshots/`



The DAX measures are documented in:



`docs/dax-measures-list.md`





**Conclusion**



The Power BI dashboard provides an interactive overview of cryptocurrency social media performance. It helps users identify top-performing currencies, analyse engagement trends, and compare platform performance using interactive visualisations.

