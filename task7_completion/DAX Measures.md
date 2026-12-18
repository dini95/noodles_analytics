**DAX Measures** 



&#x20;**1. Core Engagement Metrics**





Total Engagements =

SUM(vw\_ExecutiveDashboard\[TotalEngagements])







Total Likes =

SUM(vw\_ExecutiveDashboard\[TotalLikes])







Total Comments =

SUM(vw\_ExecutiveDashboard\[TotalComments])







Total Retweets =

SUM(vw\_ExecutiveDashboard\[TotalRetweets])





Avg Engagement Score =

AVERAGE(vw\_ExecutiveDashboard\[AvgEngagementScore])







Engagement per Post =

DIVIDE(

&#x20;   \[Total Engagements],

&#x20;   SUM(vw\_TimeSeries\[TotalPosts]),

&#x20;   0

)





**2. Time Intelligence**



Engagement Today =

CALCULATE(

&#x20;   \[Total Engagements],

&#x20;   LASTDATE(DimDate\[FullDate])

)







Engagement Yesterday =

CALCULATE(

&#x20;   \[Total Engagements],

&#x20;   DATEADD(DimDate\[FullDate], -1, DAY)

)







Engagement Change % =

DIVIDE(

&#x20;   \[Engagement Today] - \[Engagement Yesterday],

&#x20;   \[Engagement Yesterday],

&#x20;   0

)





Engagement 7D Avg =

CALCULATE(

&#x20;   \[Total Engagements],

&#x20;   DATESINPERIOD(

&#x20;       DimDate\[FullDate],

&#x20;       MAX(DimDate\[FullDate]),

&#x20;       -7,

&#x20;       DAY

&#x20;   )

)







Engagement 30D Avg =

CALCULATE(

&#x20;   \[Total Engagements],

&#x20;   DATESINPERIOD(

&#x20;       DimDate\[FullDate],

&#x20;       MAX(DimDate\[FullDate]),

&#x20;       -30,

&#x20;       DAY

&#x20;   )

)





**3. Ranking and Trends**



Engagement Rank =

RANKX(

&#x20;   ALL(DimCurrency\[Symbol]),

&#x20;   \[Total Engagements],

&#x20;   ,

&#x20;   DESC,

&#x20;   Dense

)







Engagement Trend =

IF(

&#x20;   \[Engagement 7D Avg] > \[Engagement 30D Avg],

&#x20;   "Up ▲",

&#x20;   "Down ▼"

)







Engagement Trend Indicator =

IF(

&#x20;   \[Engagement Today] > \[Engagement Yesterday],

&#x20;   "Up ▲",

&#x20;   IF(

&#x20;       \[Engagement Today] < \[Engagement Yesterday],

&#x20;       "Down ▼",

&#x20;       "Flat →"

&#x20;   )

)





&#x20;**4. Platform Analysis**





Engagement by Platform =

SUM(vw\_SocialAnalytics\[TotalEngagements])







Platform Engagement Share % =

DIVIDE(

&#x20;   \[Engagement by Platform],

&#x20;   CALCULATE(

&#x20;       \[Engagement by Platform],

&#x20;       ALL(vw\_SocialAnalytics\[PlatformName])

&#x20;   ),

&#x20;   0

)





&#x20;**5. KPI Flags**





High Engagement Flag =

IF(\[Total Engagements] >= 10000, 1, 0)



