# UK Road Safety Analytics Dashboard

## Overview

This Power BI project analyses five years of UK road traffic collision data published by the Department for Transport (DfT).

The objective was to transform raw collision, vehicle and casualty datasets into a fully interactive analytics solution capable of identifying trends, geographic hotspots, environmental factors, vehicle involvement and casualty demographics.

The dashboard follows a dimensional modelling approach using a star schema and demonstrates data preparation, data modelling, DAX development and dashboard design techniques.

---

## Project Objectives

The dashboard was designed to answer the following key business questions:

- How have road collisions changed over time?
- Which Police Force areas record the highest number of collisions?
- What environmental factors contribute to collisions?
- Which vehicle types are most frequently involved?
- Which demographic groups are most affected?
- What factors are associated with fatal and serious collisions?

---

## Data Source

**Department for Transport (DfT) Road Safety Statistics**

Datasets used:

- Collision Data
- Vehicle Data
- Casualty Data

Analysis period:

- Last 5 years of available collision data

---

# Development Process

## 1. Data Acquisition

Three source datasets were imported:

### Collision Dataset

Contains information relating to:

- Collision severity
- Date and time
- Speed limits
- Road conditions
- Weather conditions
- Police Force area

### Vehicle Dataset

Contains information relating to:

- Vehicle type
- Driver demographics
- Driver journey purpose
- Vehicle age
- Vehicle propulsion type

### Casualty Dataset

Contains information relating to:

- Casualty severity
- Casualty demographics
- Casualty type
- Casualty location information

---

## 2. Data Preparation

Several data quality improvements were carried out in Power Query:

### Lookup Table Creation

The DfT datasets use coded values for many attributes.

Dimension tables were created to translate coded values into meaningful descriptions including:

- Severity
- Vehicle Type
- Casualty Type
- Weather Conditions
- Road Surface Conditions
- Police Forces
- Gender
- Journey Purpose

### Data Standardisation

Activities included:

- Data type corrections
- Unknown value consolidation
- Removal of historical duplicate categories
- Creation of reporting categories
- Creation of age bands

### Data Quality Observations

| Issue                                   | Resolution                                    |
| --------------------------------------- | --------------------------------------------- |
| Local Authority data not populated      | Excluded from geographic analysis             |
| Multiple unknown gender values          | Consolidated into a single "Unknown" category |
| Vehicle classifications overly granular | Grouped into Vehicle Categories               |
| Historical vehicle classifications      | Consolidated into modern reporting groups     |

---

## 3. Data Modelling

A star schema was implemented to improve model performance and usability.

### Model Architecture

```text
FactCollisions
│
├── FactVehicles
├── FactCasualties
│
├── DimDate
├── DimSeverity
├── DimPoliceForce
├── DimWeather
├── DimRoadSurfaceConditions
├── DimLightConditions
├── DimVehicleType
├── DimGender
├── DimJourneyPurpose
└── DimCasualtyType
```

### Data Model

![Data Model](assets/data-model.png)

---

## 4. Date Dimension

A dedicated Date dimension was created using DAX to support:

- Time Intelligence
- Year-over-Year Analysis
- Monthly Trend Analysis
- Financial Year Reporting

---

## 5. DAX Development

Measures were organised into logical folders:

### KPIs

- Total Collisions
- Total Vehicles
- Total Casualties
- Fatal Collisions
- Fatal Casualties

### Rates

- Fatality Rate
- Casualties per Collision
- Vehicles per Collision
- Collision YoY %
- Fatal Collision Rate

### Geography

- Highest Collision Police Force
- Urban Collision %
- Rural Collision %

### Environmental

- Highest Risk Road Surface
- Most Common Weather
- Most Common Light Condition

### Vehicle Analysis

- Most Common Vehicle Category
- Average Driver Age
- Average Vehicle Age

### Casualty Analysis

- Most Common Casualty Category
- Most Affected Age Group

---

# Dashboard Pages

## Executive Overview

Provides a high-level summary of road collision trends.

### Features

- Total Collisions
- Total Casualties
- Fatal Casualties
- Fatality Rate
- Casualties per Collision
- Collision Trends
- Severity Analysis
- Vehicle Analysis

### Screenshot

![Executive Overview](assets/overview-page.png)

---

## Police Force Analysis

Geographic analysis using Police Force jurisdictions.

### Features

- Total Collisions by Police Force
- Total Casualties by Police Force
- Urban vs Rural Analysis
- Fatal Collision Rate Analysis

### Screenshot

![Police Force Analysis](assets/police-force-analysis.png)

---

## Environmental Factors

Explores the impact of environmental conditions.

### Features

- Weather Conditions
- Light Conditions
- Road Surface Conditions
- Speed Limit Analysis

### Screenshot

![Environmental Analysis](assets/environmental-analysis.png)

---

## Vehicle Analysis

Explores vehicle and driver characteristics.

### Features

- Vehicle Categories
- Driver Demographics
- Journey Purpose Analysis
- Severity by Vehicle Category

### Screenshot

![Vehicle Analysis](assets/vehicle-analysis.png)

---

## Casualty Analysis

Explores casualty demographics and severity.

### Features

- Casualty Categories
- Casualty Age Groups
- Gender Analysis
- Casualty Severity Analysis

### Screenshot

![Casualty Analysis](assets/casualty-analysis.png)

---

# Key Findings

## Overview

- Collision volumes peaked during the reporting period before declining.
- Slight collisions account for the majority of incidents.
- Passenger vehicles dominate collision involvement.

## Police Force Analysis

- Metropolitan Police recorded the highest collision volume.
- Most collisions occur within urban areas.
- Fatal collision rates vary considerably between police force areas.

## Environmental Analysis

- Most collisions occur during favourable driving conditions.
- Wet road surfaces are associated with a higher proportion of serious and fatal collisions.
- Higher speed limits show elevated fatal collision rates.

## Vehicle Analysis

- Passenger vehicles dominate collision involvement.
- Drivers aged 25-34 account for the largest proportion of collisions.
- Journey as part of work is the most common journey purpose.

## Casualty Analysis

- Vehicle occupants account for the largest casualty group.
- The 25-34 age group experiences the highest casualty volume.
- Male casualties account for the majority of recorded casualties.

---

# Technology Stack

- Power BI Desktop
- DAX
- Power Query
- TMDL
- Git
- GitHub

---

# Skills Demonstrated

### Data Analytics

- Data Cleaning
- Data Profiling
- Data Transformation
- Data Quality Assessment

### Data Modelling

- Star Schema Design
- Fact and Dimension Modelling
- Relationship Management

### Power BI

- Advanced DAX
- Time Intelligence
- Dynamic Insights
- Dashboard Development
- Theme Development

### Documentation

- Data Dictionary Creation
- Technical Documentation
- Version Control

---

# Repository Structure

```text
├── assets/
│   ├── overview-page.png
│   ├── police-force-analysis.png
│   ├── environmental-analysis.png
│   ├── vehicle-analysis.png
│   ├── casualty-analysis.png
│   └── data-model.png
│
├── Data_Dictionary.md
│
├── RoadSafetyThemeTwo.json
│
├── RoadSafety.pbix
│
└── README.md
```

---

## Author

Andy Brooks

Power BI Portfolio Project — UK Road Safety Analytics Dashboard
