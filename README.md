Overview
This repository contains my work from the Deloitte Australia Data Analytics Virtual Experience Program hosted on Forage.

The simulation focused on solving real-world business problems using data analytics, visualization, and data classification techniques. The project involved analyzing manufacturing telemetry data to identify equipment downtime patterns and evaluating workplace pay equality using employee compensation data.

Task 1: Telemetry Data Analysis In Tableau
Business Problem
Daikibo Industrials collected telemetry data from manufacturing equipment across four global factories, where nine machine types sent data every 10 minutes throughout May 2021, to monitor machine health and identify operational inefficiencies.

Daikibo's objective in gathering this telemetry data was to answer the following business questions:
In which location did machines break the most?
What are the machines that broke most often in that location?

Methodology
Imported and structured telemetry data from multiple factories into Tableau.
Created a calculated field named 'Unhealthy' to quantify machine downtime.
Built interactive visualizations showing:
Down Time Per Factory
Down Time Per Device Type
Developed an interactive dashboard with filtering functionality to enable drill-down analysis.

Task 2: Gender Pay Equality Table
Business Problem
Daikibo Industrials wanted to investigate potential gender pay inequality across factories and job roles using compensation data.

Methodology
Created an additional classification column called Equality Class based on the Equality Score:
Equality Score	Classification
Fair (+-10)
Unfair (<-10 AND >10)
Highly Discriminative (<-20 AND >20)

