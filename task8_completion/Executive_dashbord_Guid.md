### **Task 8 Power BI Dashboard: Executive Overview with Advanced Features**





**Step 1 – Load data**

1\. Open your Task 7 .pbix file.

2\. Go to Home → Refresh.

3\. Check that all 7 tables are loaded:

&#x20;  - vw\_ExecutiveDashboard

&#x20;  - vw\_TimeSeries

&#x20;  - vw\_SocialAnalytics

&#x20;  - vw\_PlatformDaily

&#x20;  - DimDate

&#x20;  - DimCurrency

&#x20;  - DimPlatform

**Step 2 – Verify data**

Before creating visuals, check in MySQL Workbench:

\- Twitter Total Likes must be greater than 0.

\- Twitter Average Engagement Score must be greater than 0.

\- Each platform should have multiple dates in vw\_PlatformDaily.

If these checks fail, fix the Task 5 and Task 6 data pipeline first.

**Step 3 – Create relationships**

Go to Model View and create the 6 relationships listed in your project instructions.



All relationships must have:

\- Cardinality: One-to-Many

\- Cross-filter direction: Single

\- Active: Yes

Step 4 – Mark Date Table

1\. Select DimDate.

2\. Go to Table tools.

3\. Select Mark as date table.

4\. Choose FullDate.

5\. Click OK.

**Step 5 – Create measures**

Create a Measures table.



Then create the measures listed in your Task 8 document, in the specified order. These are needed for the dashboard visuals, ranking, engagement quality and tooltips.

**Step 6 – Page 1: Executive Overview**

Create a page named Executive Overview.



Create these visuals:

Visual	Type

Total Engagements	Card

Average Engagement Score	Card

Active Tokens	Card

Engagement Trend	Line Chart

Top Tokens by Engagement	Table

Platform Engagement Share	Donut Chart

Engagement Quality by Platform	Clustered Column Chart



Apply conditional formatting to the engagement score in the table.

**Step 7 – Page 2: Platform Performance Analysis**

Create a page named Platform Performance Analysis.



Visual 1 – Platform Engagement Trend

\- Visual: Line Chart

\- X-axis: vw\_PlatformDaily → FullDate

\- Legend: PlatformName

\- Y-axis: TotalEngagementScore

Important: Use FullDate, not Day.



Visual 2 – Platform Metrics Table



Use:

\- Symbol

\- PlatformName

\- TotalEngagements

\- TotalLikes

\- TotalRetweets

\- AvgEngagementScore

\- LastEngagement

Add a date slicer using DimDate → FullDate.

**Step 8 – Page 3: Token Drill-through**

Create a page named Token Drill-through.

1\. Find Drill-through in the Visualizations pane.

2\. Drag CurrencySymbol into the Drill-through field area.

3\. Create three visuals:

Visual	Type

Token Engagement Trend	Line Chart

Token Platform Split	Donut Chart

Token Engagement Breakdown	Table



Test by right-clicking a token in Page 1 → Drill through → Token Drill-through.

**Step 9 – Page 4: Executive Storytelling (Optional)**

Create four bookmarks:

1\. Overview View

2\. Top Engagement Tokens

3\. Platform Comparison

4\. Quality Focus View

Steps:

1\. Open View → Bookmarks.

2\. Open View → Selection.

3\. Arrange your visuals for each view.

4\. Click Add in Bookmarks.

5\. Rename each bookmark.

6\. Right-click → Update.

7\. Add buttons.

8\. Format button → Action → On.

9\. Select Bookmark and assign the correct bookmark.

Test all buttons.

**Step 10 – Documentation (Required)**

Prepare a document containing:

1\. Project overview.

2\. Database connection details.

3\. Tables and relationships.

4\. DAX measures reference.

5\. Dashboard page descriptions.

6\. Drill-through explanation.

7\. Bookmark explanation.

8\. Dashboard screenshots.

**Step 11 – Publish (Optional)**

Only if you have Power BI Pro or an eligible trial and can configure the gateway if needed.

\- Publish to Power BI Service.

\- Configure data source credentials.

\- Set up the gateway if using localhost MySQL.

\- Test refresh.

