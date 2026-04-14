# boston-311-analysis
Analysis of 200K+ Boston 311 service requests to uncover complaint patterns, city response times, and neighborhood trends using Tableau.

# Overview
An end-to-end analysis of 200K+ service requests filed through Boston's 311 system in 2024. This project explores complaint patterns, city response times, and neighborhood-level trends to uncover how the City of Boston handles resident issues and where it falls short.

# https://public.tableau.com/app/profile/rakshan.gade/viz/Boston311ComplaintsAnalysis2024/Boston311CityComplaintsAnalysis-2024
<img width="999" height="802" alt="Screenshot 2026-04-14 at 12 22 12 AM" src="https://github.com/user-attachments/assets/8ff4e74d-debb-49df-a667-2d653cde114e" />

# Key Findings 
1.Parking enforcement dominates complaints, accounting for more requests than the next three categories combined — suggesting either a genuine enforcement gap or high resident sensitivity to parking issues.

2.Complaint volume peaks in August–September and drops sharply into winter months. Summer heat drives more outdoor activity, more trash, and more visible infrastructure issues.
Health-related complaints have the slowest response times. Lead and carbon monoxide cases average 60–80 days to resolve — significantly longer than routine issues like parking or street cleaning. This 

3.raises questions about whether the city is adequately prioritizing public health hazards.

4.Dorchester files the most complaints (35K+), followed by Roxbury and South Boston. However, Dorchester is also Boston's largest neighborhood by population — a per-capita analysis would better reflect true complaint intensity.

5.Capital improvement projects take the longest to close at ~180 days average, which is expected given the scope of infrastructure work.

# Data Source -
Boston 311 Service Requests — 2024
Source: Analyze Boston (Official City Data Portal)
Format: CSV (~200K+ rows)
Fields used: case_enquiry_id, open_dt, closed_dt, case_title, type, neighborhood

# Tools Used
Tableau Public — Dashboard creation and interactive visualization

# Dashboard Components
ChartWhat It ShowsTop Complaint TypesHorizontal bar chart ranking complaint categories by volumeComplaints Over TimeLine chart showing monthly trends across 2024Response TimeAverage days to resolve by complaint type, sorted descendingNeighborhood MapComplaint volume by Boston neighborhood
All charts are interactive — clicking a complaint type filters every other chart to show data for that category only.

#How to Reproduce
Download the 2024 CSV from data.boston.gov/dataset/311-service-requests
Open Tableau Public (free) and connect to the CSV file
Create a calculated field: Response Days = DATEDIFF('day', [open_dt], [closed_dt])
Build four worksheets: complaint types (bar), time trend (line), response time (bar), neighborhood (bar)
Combine into a single dashboard and enable filter actions

# What I'd Do Next - 
Normalize complaint counts by neighborhood population to get a true per-capita complaint rate
Cross-reference with Boston property assessment data to see if complaint density correlates with property values
Build a predictive model for response time based on complaint type, neighborhood, and season
Track year-over-year trends by adding 2022 and 2023 data

# About
Built as part of a data analyst portfolio project. The goal was to demonstrate exploratory analysis, dashboard design, and the ability to extract actionable insights from real civic data.

