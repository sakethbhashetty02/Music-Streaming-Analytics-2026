# Music Streaming Analytics 2026

## Project Overview

This project explores music streaming habits and listener behaviour using Databricks. It demonstrates an end-to-end data analytics workflow, including data ingestion, cleaning, transformation, storage, SQL analysis and interactive dashboard development.

## Project Objectives

- Analyse music listening behaviour across different countries.
- Identify the most popular music streaming platforms and genres.
- Understand subscription preferences among listeners.
- Evaluate listening duration, daily song consumption and skip rates.
- Present analytical findings through an interactive dashboard.

## Dataset Information

- Dataset: Music Streaming Habits 2026
- File format: CSV
- Total records: 4,000
- Original columns: 15
- Columns after feature engineering: 17

- - Dataset Source: [Kaggle – Music Streaming Habits 2026](https://www.kaggle.com/datasets/uditjain13/music-streaming-habits-2026)

The dataset contains information about listener demographics, streaming platforms, music genres, subscription types and listening habits.

## Technologies Used

- Databricks
- Python
- PySpark
- SQL
- Pandas
- Delta Lake
- Databricks SQL Dashboard
- GitHub

## Project Workflow

### 1. Data Ingestion

The CSV dataset was uploaded into a Databricks managed volume and loaded into a PySpark DataFrame.

### 2. Data Cleaning and Preparation

The dataset was examined for missing values, duplicate records and data quality issues. String values were standardised, and additional features were created to categorise listeners by age group and listening behaviour.

### 3. Data Storage

The cleaned dataset was stored as a Delta table in Databricks.

Table name: `workspace.music_streaming.music_streaming_cleaned`

### 4. SQL Analysis

Eight SQL analytical queries were developed to explore listener engagement, platform popularity, country-level listening patterns, music genres, subscription preferences and demographic characteristics.

### 5. Exploratory Data Analysis

PySpark and Pandas were used to perform descriptive statistical analysis, artist popularity analysis, correlation analysis and subscription comparisons.

### 6. Dashboard Development

An interactive dashboard was created using the built-in Databricks visualization tools.

### Live Interactive Dashboard

[View Music Streaming Analytics Dashboard 2026](https://dbc-73ce36ba-4335.cloud.databricks.com/dashboardsv3/01f1ef88c126137ba6bd0d483b46c561/published?o=7474649876340634)

Note: Databricks access permissions are required to view the interactive dashboard.

The dashboard includes:

- Total Listeners
- Average Listening Minutes
- Average Songs Per Day
- Average Skip Rate
- Average Listening Time by Country
- Most Popular Music Genres
- Subscription Distribution
- Music Streaming Platform Popularity

Interactive country and platform filters were added to support further exploration.

## Key Findings

| Metric | Result |
|---|---:|
| Total listeners | 4,000 |
| Average daily listening time | 138.7 minutes |
| Average songs per day | 39.14 |
| Average skip rate | 28.16% |
| Most popular platform | Spotify (39.77%) |
| Most popular genre | Pop (721 listeners) |
| Highest average listening time | Canada (143.10 minutes) |
| Most common subscription | Free (45.50%) |

## Repository Contents

- `Music_Streaming_Analysis.ipynb` – Databricks notebook containing Python, PySpark and SQL analysis.
- Dashboard JSON file – Dashboard configuration, visualizations and filters.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates how Databricks can be used to transform raw music streaming data into meaningful insights. The combination of PySpark, SQL, Delta Lake and interactive visualizations provides a structured approach to understanding listener behaviour, platform preferences and music consumption patterns.

## Academic Information

- Student: Bhashetty Saketh
- Institution: EU Business School Munich
- Course: MADSC102 – Unlocking the Power of Big Data
- Assessment: Individual Final Project
