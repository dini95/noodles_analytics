Task 8 –  DAX Measures



**1. Executive KPI Measures**

Total Engagements =

SUM(vw\_ExecutiveDashboard\[TotalEngagements])





Total Likes =

SUM(vw\_ExecutiveDashboard\[TotalLikes])





Total Comments =

SUM(vw\_ExecutiveDashboard\[TotalComments])





Total Retweets =

SUM(vw\_ExecutiveDashboard\[TotalRetweets])





Average Engagement Score =

AVERAGE(vw\_ExecutiveDashboard\[AvgEngagementScore])





Active Tokens =

DISTINCTCOUNT(vw\_ExecutiveDashboard\[CurrencySymbol])





**2. Time Intelligence Measures**



Total Engagements (Time) =

SUM(vw\_TimeSeries\[TotalEngagements])





Engagements Previous Day =

CALCULATE(

&#x20;   \[Total Engagements (Time)],

&#x20;   DATEADD(DimDate\[FullDate], -1, DAY)

)





Engagement Growth % =

DIVIDE(

&#x20;   \[Total Engagements (Time)] - \[Engagements Previous Day],

&#x20;   \[Engagements Previous Day],

&#x20;   0

) \* 100





Engagements 7D Avg =

CALCULATE(

&#x20;   \[Total Engagements (Time)],

&#x20;   DATESINPERIOD(

&#x20;       DimDate\[FullDate],

&#x20;       MAX(DimDate\[FullDate]),

&#x20;       -7,

&#x20;       DAY

&#x20;   )

) / 7





**3. Platform Analytics Measures**



Platform Total Engagements =

SUM(vw\_SocialAnalytics\[TotalEngagements])





Platform Total Comments =

SUM(vw\_SocialAnalytics\[TotalComments])





Platform Avg Engagement Score =

AVERAGE(vw\_SocialAnalytics\[AvgEngagementScore])





Last Engagement Date =

MAX(vw\_SocialAnalytics\[LastEngagement])





**4. Ranking \& Top N Measures**



Token Engagement Rank =

RANKX(

&#x20;   ALL(vw\_ExecutiveDashboard\[CurrencySymbol]),

&#x20;   \[Total Engagements],

&#x20;   ,

&#x20;   DESC,

&#x20;   Dense

)





**5. Drill-through Support Measure**



Engagement Share % =

DIVIDE(

&#x20;   \[Total Engagements],

&#x20;   CALCULATE(

&#x20;       \[Total Engagements],

&#x20;       ALL(vw\_ExecutiveDashboard)

&#x20;   ),

&#x20;   0

) \* 100





**6. Tooltip Measures**



Likes Share % =

DIVIDE(

&#x20;   SUM(vw\_SocialAnalytics\[TotalLikes]),

&#x20;   \[Platform Total Engagements],

&#x20;   0

) \* 100





Comments Share % =

DIVIDE(

&#x20;   SUM(vw\_SocialAnalytics\[TotalComments]),

&#x20;   \[Platform Total Engagements],

&#x20;   0

) \* 100





**7. Engagement Quality Measure**



Engagement Quality =

SWITCH(

&#x20;   TRUE(),

&#x20;   \[Average Engagement Score] >= 0.8, "Excellent",

&#x20;   \[Average Engagement Score] >= 0.6, "Good",

&#x20;   \[Average Engagement Score] >= 0.4, "Average",

&#x20;   "Low"

)

