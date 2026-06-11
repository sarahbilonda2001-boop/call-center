📊 Call Center Analytics Dashboard (Power BI)
🔍 Overview

Developed an interactive Power BI dashboard connected to a SQL database, designed to analyze call center performance across multiple dimensions, enabling data-driven decision-making and generating operational insights.

📌 Key Features
Total Calls by Day – Trend analysis to monitor daily call volumes and identify peak periods
Total Calls by State – Geographic distribution of calls
Total Calls by City – Detailed location-based analysis for targeted improvements
Total Calls by Reason – Categorization of calls to understand customer needs and issues
Total Calls by Sentiment – Analysis of customer sentiment (Positive, Neutral, Negative)
Total Calls by Channel – Performance comparison across communication channels (Phone, Email, Chat, etc.)
🛠️ Tools & Technologies
Power BI
SQL (data connection, extraction, transformation, and querying)
DAX (Data Analysis Expressions)
Data Modeling
Data Visualization
🗄️ SQL Analysis Examples
Total Calls:
SELECT COUNT(*) AS Total_Calls
FROM [Call-Center-Sentiment];
Calls by Sentiment:
SELECT 
    Sentiment,
    COUNT(*) AS Total_Calls
FROM [Call-Center-Sentiment]
GROUP BY Sentiment;
Calls by City:
SELECT 
    City,
    COUNT(*) AS Total_Calls
FROM [Call-Center-Sentiment]
GROUP BY City
ORDER BY Total_Calls DESC;
Calls by Day:
SELECT 
    CAST(Call_Timestamp AS DATE) AS Call_Date,
    COUNT(*) AS Total_Calls
FROM [Call-Center-Sentiment]
GROUP BY CAST(Call_Timestamp AS DATE)
ORDER BY Call_Date;
📈 Key Insights
Identified high call volume periods to improve workforce planning
Highlighted recurring customer issues to support process optimization
Analyzed sentiment trends to enhance customer experience strategies
Provided geographic insights for regional performance evaluation
🎯 Outcome

This dashboard improved visibility into call center operations, enabling stakeholders to make informed decisions and enhance overall efficiency and customer satisfaction.
