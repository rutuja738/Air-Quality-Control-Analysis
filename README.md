Air Quality and Pollution Control – Business Insights in Tableau
1.	Which cities have the highest air pollution?
2.	During which months is air quality poor?
3.	Which pollutants need further investigation?
Step 1: Connect Your Excel Dataset to Tableau
1.	Open Tableau Desktop or Tableau Public.
2.	Under Connect, click Microsoft Excel.
3.	Select air_quality_pollution_control_tableau_dataset.xlsx.
4.	Drag the Air_Quality_Data sheet onto the data canvas.
5.	Click Sheet 1.
Check that these fields are available:
•	Date
•	City
•	State
•	AQI
•	PM2.5
•	PM10
•	NO2
•	SO2
•	CO
•	O3
________________________________________
Step 2: Create Business Insight 1 — Which City Has the Highest AQI?
Chart: Bar chart
Instructions
1.	Create a new worksheet and rename it City AQI Analysis.
2.	Drag City to Columns.
3.	Drag AQI to Rows.
4.	Click the AQI pill and select Measure → Average.
5.	Click the Sort Descending icon.
6.	Drag AVG(AQI) to Color on the Marks card.
7.	Drag AVG(AQI) to Label.
8.	Select Show Mark Labels.
What your chart should show
A bar for each city, ranked by average AQI.
Business insight
Identify the city with the highest average AQI in the selected dataset.
Recommendation: Prioritize pollution monitoring in cities with consistently high average AQI.
Interview answer: "I compared average AQI across cities to identify pollution hotspots and determine where additional monitoring may be needed."
________________________________________
Step 3: Create Business Insight 2 — Which Month Has the Highest Pollution?
Chart: Line chart
Instructions
1.	Create a new worksheet called Monthly AQI Trend.
2.	Drag Date to Columns.
3.	Click the Date pill and select Month as a continuous date value if you want a chronological monthly trend.
4.	Drag AQI to Rows.
5.	Change the aggregation to Average.
6.	Select Line from the Marks card.
7.	Drag City to Filters if you want to analyze a specific city.
8.	Right-click the City filter and select Show Filter.
Business insight
Identify the months when average AQI is highest or lowest.
Recommendation: Use seasonal patterns to plan monitoring and public awareness activities during periods of poor air quality.
Interview answer: "I used a line chart to analyze monthly AQI trends and identify periods when air quality may require additional attention."
________________________________________
Step 4: Create Business Insight 3 — Which Pollutants Need Attention?
Chart: Bar chart
Your dataset stores pollutants in separate columns. First, pivot them into a common field.
Part A: Pivot the pollutant columns
1.	Click the Data Source tab at the bottom.
2.	Select the columns PM2.5, PM10, NO2, SO2, CO, and O3.
3.	Right-click the selected columns.
4.	Select Pivot.
5.	Rename Pivot Field Names to Pollutant.
6.	Rename Pivot Field Values to Concentration.
If Tableau does not let you select all six columns, select them together using Ctrl-click, then right-click.
Part B: Create the chart
1.	Open a new worksheet.
2.	Rename it Pollutant Analysis.
3.	Drag Pollutant to Columns.
4.	Drag Concentration to Rows.
5.	Set the aggregation to Average.
6.	Select Bar from the Marks card.
7.	Drag Pollutant to Color if you want different colors for each pollutant.
Business insight
Compare pollutant concentrations and identify which pollutants have elevated levels requiring investigation.
Recommendation: Investigate potential emission sources based on the pollutants exceeding relevant standards.
Important: Pollutants have different units and health standards. Do not conclude that the pollutant with the highest numerical concentration is automatically the most dangerous.
________________________________________
Step 5: Create Business Insight 4 — What Percentage of Observations Show Poor Air Quality?
Chart: Donut chart
First, create a calculated field.
Part A: Create an AQI Category
1.	In the Data pane, right-click an empty area.
2.	Select Create Calculated Field.
3.	Name it AQI Category.
4.	Enter this calculation:
IF [AQI] <= 50 THEN "Good"
ELSEIF [AQI] <= 100 THEN "Satisfactory"
ELSEIF [AQI] <= 200 THEN "Moderate"
ELSEIF [AQI] <= 300 THEN "Poor"
ELSEIF [AQI] <= 400 THEN "Very Poor"
ELSE "Severe"
END
5.	Click OK.
These categories follow India's national AQI classification.
Business insight
Instructions:
1.	Double-click State.
2.	Tableau will generate a map.
3.	Drag AQI Category to Color.
4.	Drag AQI to Tooltip.
5.	Drag City to Tooltip.
6.	Select Map from the Marks card if necessary.
7.	Choose colors for AQI categories.

3. Recommended AQI Colors
AQI Category	  Color
Good	Green
Satisfactory	Light Green
Moderate	Yellow
Poor	Orange
Very Poor    	Red
	
4. Map Chart Title
AQI Category Distribution Across Indian States
5. Business Insights
Your map should help identify:
•	Which states have Good air quality?
•	Which states have Moderate air quality?
•	Which states have Poor or Very Poor air quality?
•	Which regions need more pollution monitoring?
•	Where should pollution-control activities be prioritized?

Determine what percentage of observations fall into each AQI category.
Recommendation: Pay particular attention to the proportion of observations in the Poor, Very Poor, and Severe categories.
________________________________________
Step 6: Create Business Insight 5 — Which Are the Top 10 Most Polluted Cities?
Chart: Ranked bar chart
Instructions
1.	Create a new worksheet called Top 10 Polluted Cities.
2.	Drag City to Rows.
3.	Drag AQI to Columns.
4.	Change AQI to Average.
5.	Right-click City and select Filter.
6.	Open the Top tab.
7.	Select By field.
8.	Choose Top 10 by Average of AQI.
9.	Click OK.
10.	Sort the bars in descending order.
11.	Drag AVG(AQI) to Label.
Business insight
Identify the 10 cities with the highest average AQI in the dataset.
Recommendation: Prioritize cities with consistently high AQI for further investigation and targeted environmental monitoring.
________________________________________
Step 7: Create KPI Cards
KPI cards help users understand the overall pollution situation at a glance.
Create four separate worksheets.
KPI 1: Average AQI
1.	Create a new worksheet named KPI Average AQI.
2.	Drag AQI to Text on the Marks card.
3.	Change the aggregation to Average.
4.	Increase the font size.
KPI 2: Highest AQI
1.	Create a worksheet named KPI Highest AQI.
2.	Drag AQI to Text.
3.	Change the aggregation to Maximum.
KPI 3: Number of Cities
1.	Create a worksheet named KPI Number of Cities.
2.	Drag City to Text.
3.	Change the aggregation to Count (Distinct).
KPI 4: Poor AQI Observations Percentage
Create a calculated field named Poor AQI Flag:
IF [AQI] > 200 THEN 1
ELSE 0
END
Then create another calculated field named Poor AQI Percentage:
SUM([Poor AQI Flag]) / COUNT([AQI])
Drag Poor AQI Percentage to Text and format it as a percentage.
This calculates the percentage of individual observations with AQI above 200, corresponding to the Poor, Very Poor, and Severe categories in the classification used above.
________________________________________
Step 8: Build the Final Dashboard
Create a new dashboard.
Arrange your components like this:
Position	Component
Top	Air Quality & Pollution Control Dashboard title
Row 1	Average AQI, Highest AQI, Number of Cities, Poor AQI %
Row 2	City AQI Analysis and Monthly AQI Trend
Row 3	Pollutant Analysis and AQI Category Distribution
Bottom	Top 10 Polluted Cities
Add interactive filters
Display these filters:
•	City
•	State
•	Date
•	AQI Category
For each filter, select Apply to Worksheets → All Using This Data Source if you want it to control all relevant views.
________________________________________
Step 9: Present Your Final Business Insights
Once your dashboard is ready, examine the actual chart results and complete this table.
Business Question	What to Identify	Decision Supported
Which city has the highest average AQI?	City with the largest average	Prioritize monitoring
Which month has the highest average AQI?	Peak month	Plan seasonal interventions
Which pollutants have elevated concentrations?	Pollutants requiring further investigation	Investigate possible emission sources
What percentage of observations have AQI above 200?	Poor AQI percentage	Assess the frequency of poor air quality
Which cities are in the top 10?	Highest average AQI rankings	Prioritize further analysis
Final tip: In your Tableau interview, explain the business problem, the chart you created, the insight you discovered from the actual results, and the recommendation you would make. This demonstrates both technical skills and business understanding


4. Create KPI Cards in Tableau
Your dashboard should have four important KPI cards.
KPI	Tableau Calculation	Purpose
Average AQI	AVG(AQI)	Overall pollution level
Highest AQI	MAX(AQI)	Maximum pollution recorded
Total Cities	COUNTD(City)	Number of cities analyzed
Poor AQI %	Poor AQI records / Total records	Percentage of poor-air-quality records
Steps:
1.	Create a new worksheet.
2.	Drag the required measure into Text.
3.	Increase font size.
4.	Hide unnecessary headers.
5.	Remove gridlines.
6.	Give each KPI a clear title.
7.	Repeat for all four KPIs.
5. Create Your Final Tableau Dashboard
Now combine all visualizations into one dashboard.
Suggested dashboard layout:
Dashboard Section	Visualization
Top	Average AQI, Highest AQI, Total Cities, Poor AQI %
Left	City Pollution Ranking
Right	Monthly AQI Trend
Bottom Left	Pollutant Analysis
Bottom Right	AQI Category Distribution
Bottom	Top 10 Polluted Cities
Add Filters
Add these filters to your dashboard:
1.	City
2.	State
3.	Date
4.	AQI Category
How to add filters:
1.	Open a worksheet.
2.	Drag City into Filters.
3.	Right-click City.
4.	Select Show Filter.
5.	Repeat for State, Date and AQI Category.
6.	Add the worksheets to your dashboard.
7.	Apply filters to all relevant worksheets using Apply to Worksheets.
________________________________________
6. Important Business Insights for Your Project Presentation
These are the business insights you should discuss after checking your actual dashboard results.
Analysis	What You Identify	Business Recommendation
City-wise AQI	Most polluted cities	Prioritize pollution control
Monthly AQI	High-pollution months	Seasonal pollution management
Pollutant Analysis	Major pollutant concentrations	Monitor emission sources
AQI Distribution	Percentage of poor AQI	Public health awareness
Top 10 Cities	Highest AQI cities	Allocate monitoring resources

