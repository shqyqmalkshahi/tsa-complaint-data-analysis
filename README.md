# tsa-complaint-data-analysis
Analyzed TSA complaint data from 2015–2024 using advanced data visualization and storytelling techniques to identify operational issues, complaint trends, and actionable improvement strategies for airport leadership.

# TSA Complaint Data Analysis

## Overview
This project analyzes TSA complaint data across U.S. airports from 2015 to 2024 to identify patterns in passenger dissatisfaction, operational inefficiencies, and opportunities for targeted improvements. The analysis focuses on temporal trends, airport-level concentration, complaint categories, variability, and geographic distribution to provide a comprehensive view of operational performance.

---

## Objective
The goal of this project is to support TSA airport operations leadership in making data-driven decisions by identifying where complaints are concentrated, how trends evolve over time, and which operational areas contribute most to passenger dissatisfaction.

The analysis is designed to move beyond descriptive reporting and provide actionable insights that can inform staffing, process improvements, and service quality enhancements.

---

## Business Problem
Airports handle millions of passengers annually, and maintaining both security effectiveness and passenger satisfaction is a complex operational challenge. High complaint volumes can indicate inefficiencies in screening processes, communication gaps, or resource misalignment.

Without structured analysis, complaint data remains underutilized. This project transforms raw complaint records into actionable intelligence to support operational decision-making and improve passenger experience.

---

## Dataset
This project uses multiple TSA complaint datasets covering the period from 2015 to 2024:

- Complaints by airport (monthly counts)
- Complaints by category
- Complaints by subcategory
- Airport reference dataset (IATA/ICAO codes for geographic mapping)

### Data Characteristics
- Time range: January 2015 – January 2024 :contentReference[oaicite:0]{index=0}  
- Total complaints analyzed: 583,000+ records :contentReference[oaicite:1]{index=1}  
- Data granularity: Monthly, airport-level, category-level  

---

## Methodology

### Data Preparation
- Loaded multiple datasets and validated structure
- Converted date fields to datetime format
- Converted complaint counts to numeric values
- Removed invalid and missing airport codes
- Filtered dataset to U.S. airports only for geographic analysis :contentReference[oaicite:2]{index=2}  

### Data Transformation
- Aggregated complaint counts by airport and time
- Combined datasets to align airport, category, and subcategory information
- Created time-series datasets for trend analysis
- Selected top airports and top complaint categories for focused analysis

### Analysis Approach
The analysis combines multiple perspectives:

- Temporal analysis → trends over time
- Spatial analysis → geographic distribution
- Categorical analysis → complaint drivers
- Variability analysis → operational stability

---

## Visualizations

This project includes multiple visualization types designed for executive-level decision-making:

- **Time-Series Line Chart** → overall complaint trends over time  
- **Bar Chart** → top airports by complaint volume  
- **Stacked Bar Chart** → category distribution at high-volume airports  
- **Heatmap** → intensity of complaints by airport and category  
- **Box Plot** → monthly variability and operational consistency  
- **Geographic Scatter Map** → spatial distribution of complaints  

For example, the time-series chart shows a sharp drop in 2020 followed by a strong rebound after 2021, indicating operational strain during travel recovery :contentReference[oaicite:3]{index=3}.

---

## Key Insights

- Complaint volume dropped significantly in 2020 due to reduced travel but increased sharply after 2021  
- Complaints are highly concentrated in major airports such as LAX, JFK, and EWR :contentReference[oaicite:4]{index=4}  
- A small number of complaint categories drive the majority of dissatisfaction  
- Expedited screening, baggage handling, and customer service are primary drivers  
- Monthly variability indicates operational instability during peak travel periods  
- Geographic clustering shows complaints are concentrated in high-traffic metropolitan regions  

---

## Recommendations

Based on the analysis, the following actions are recommended:

- Implement a targeted **90-day operational improvement plan** at high-complaint airports  
- Improve communication and efficiency in expedited screening processes  
- Optimize staffing levels during peak travel periods  
- Enhance baggage and property handling procedures  
- Prioritize interventions in high-volume airports rather than system-wide changes  

---

## Business Value

This project provides direct value to TSA operations by:

- Enabling data-driven decision-making  
- Identifying high-impact operational improvement areas  
- Supporting efficient resource allocation  
- Improving passenger satisfaction without compromising security  
- Reducing complaint volume through targeted interventions  

---

## Audience & Communication Strategy

This analysis is designed for:

- TSA Airport Operations Leadership  
- Executive Airport Security Directors  
- Regional Operations Managers  

The communication approach prioritizes:

- Clear visual storytelling over statistical complexity  
- Actionable insights rather than raw data  
- Strategic recommendations aligned with operational goals  

---

## Ethical Considerations

- No personally identifiable information (PII) is used  
- Complaint data represents reported dissatisfaction, not verified incidents  
- High-volume airports naturally generate more complaints due to passenger throughput  
- Data filtering (e.g., top categories) was applied only for visualization clarity  
- Results are presented as prioritization indicators, not judgments of performance :contentReference[oaicite:5]{index=5}  

---

## Project Structure

- `tsa_complaint_analysis.ipynb` → data analysis and visualizations  
- `tsa_complaint_report.pdf` → full analytical report  
- `complaints-by-airports.csv` → datasets
- `complaints-by-category.csv` → datasets
- `iata-icao.csv` → datasets

---

## Tools Used

- Python  
- pandas  
- numpy  
- matplotlib  
- seaborn  
- Jupyter Notebook  

---

## Author
Shaghayegh Malekshahi  
Master’s in Data Science  
