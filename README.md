# Weather Dashboard - Power BI | Real-Time Data Integration
---

## Overview

A real-time weather monitoring dashboard built in Power BI that integrates live data from the WeatherAPI using REST API calls. The dashboard dynamically fetches and displays current weather conditions, air quality index (AQI), forecast and health-based recommendations for multiple Indian cities - refreshed on demand without any manual data entry.

The project follows a complete ETL pipeline - data is extracted via REST API, transformed in Power Query and loaded into a structured relational data model.

---

## Real-Time Data Integration Architecture

```
WeatherAPI (REST API)
        |
        | JSON Response
        v
Power BI Web Connector (Get Data > Web > URL)
        |
        | Raw JSON
        v
Power Query Editor
        |-- Expand nested records (location, current, forecast, air_quality)
        |-- Remove unwanted columns
        |-- Convert data types (Date, Decimal, Text)
        |-- Remove duplicates
        |-- Append 7 city queries into Weather_Data
        v
Data Model (4 structured tables with relationships)
        |
        v
DAX Measures (AQI logic, temperature, rain, colors)
        |
        v
Interactive Dashboard (Cards, Charts, Gauges, Slicers)
```

---

## Tools and Technologies

| Component        | Tool/Service                        |
|-----------------|-------------------------------------|
| Dashboard       | Microsoft Power BI Desktop          |
| Data Source     | WeatherAPI.com (REST API, JSON)     |
| Transformation  | Power Query                         |
| Analytics       | DAX (Data Analysis Expressions)     |
| Connection Type | Web Connector - live API URL        |

---

## Cities Covered

Ajmer, Goa, Hyderabad, Lucknow, Mumbai, Noida, Pune

---

## Data Model

4 core tables connected through the Locations table as the central reference:

```
              Locations
            (1)  |  (1)  (1)
             /   |        \
           (*)  (*)       (*)
        Current  Forecast_Day  Forecast_Hour
```

**Tables:**

- Locations - central reference table with city names linking all other tables
- Current - live temperature, humidity, wind speed, UV index, pressure, AQI values
- Forecast_Day - daily forecast with average temperature, chance of rain, sunrise and sunset
- Forecast_Hour - hourly forecast data

**Relationships (all One to Many):**

- Locations[Current_location.name] to Current
- Locations[Current_location.name] to Forecast_Day
- Locations[Current_location.name] to Forecast_Hour

Note: Individual city tables (Mumbai, Goa, Hyderabad, etc.) and Weather_Data are hidden from report view. They serve only as source queries that feed into the 4 core tables above.

---

## Dashboard Sections

**Left Panel - Current Weather**
- City selector (button slicer - Ajmer, Goa, Hyderabad, etc.)
- Live temperature in Celsius
- Weather condition text (Sunny, Partly Cloudy, Mist, etc.)
- Humidity, Wind Speed, Visibility, Pressure, UV Index, Precipitation

**Top Row - Forecast**
- Day-wise weather icons with average temperature
- Line chart showing temperature trend across forecast days

**Sunrise and Sunset**
- Formatted time cards for daily sunrise and sunset times

**Air Quality Index**
- Donut gauge showing PM10 value with dynamic color
- KPI cards for PM10, PM2.5, NO2, CO, SO2, O3
- AQI status label and health suggestion text (dynamic health advisory)

**Chance of Rain**
- Stacked bar chart across days
- Conditional formatting - orange highlight on high-risk days

---
## Features

- Live data refresh from REST API - no static files or manual uploads
- City-level interactivity via button slicers
- Dynamic AQI color coding using DAX conditional formatting
- Health-based recommendations derived from live PM10 readings
- Relational data model with Locations as the central reference table
- Dark theme with modern card-based layout
- Scalable model - new cities or pollutants can be added by reusing existing DAX templates

---

## Project Significance (Business Analytics Context)

This project demonstrates:
- API integration in business intelligence tools without coding
- End-to-end ETL pipeline - Extract (REST API), Transform (Power Query), Load (Data Model)
- Star schema style data modeling with a central Locations reference table
- DAX-based classification logic applied to real environmental data
- Dashboard design principles - actionable insight over raw numbers
- Scalability - architecture supports additional cities, metrics, or time periods

---

## How to Set Up

1. Create a free account at weatherapi.com and copy your API key
2. Open Weather_Dashboard.pbix in Power BI Desktop
3. Go to Power Query Editor
4. For each city query (Mumbai, Goa, Hyderabad, etc.), click the Source step
5. Replace the API key in the URL:
   ```
   https://api.weatherapi.com/v1/forecast.json?key=YOUR_API_KEY&q=CITY_NAME&days=3&aqi=yes
   ```
6. Click Close and Apply
7. Click Refresh to pull live data

Note: The free WeatherAPI plan returns 3 days of forecast data. A paid plan extends this to 7 to 14 days.

---


## File Structure

```
Weather_Dashboard.pbix      Main Power BI report file
README.md                   Project documentation
```
