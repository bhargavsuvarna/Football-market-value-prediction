# Football Player Valuation & Tactical Scouting Intelligence

### A Moneyball Approach Using Machine Learning and Entity Resolution

## Project Overview

This project focuses on predicting football player market values by combining financial information with on-field performance statistics.

The objective is to help football clubs make better recruitment decisions by identifying undervalued players, evaluating player performance and comparing players based on their tactical contributions.

The project follows a data-driven Moneyball approach, using machine learning and football analytics to support scouting and player valuation.

## Problem Statement

Football recruitment decisions often depend on reputation, market prices and subjective judgement. However, a player's market value does not always reflect their actual contribution on the pitch.

This project addresses this gap by integrating financial and tactical performance data to develop a player valuation and scouting intelligence system.

## Dataset

The project combines two major data sources:

**1. Transfermarkt**
- 50,149 professional player profiles.
- Financial and market value information.
- Historical market values and transfer records.
- Player age, position and contract information.
- Coverage: 2012–2026.

**2. WhoScored**
- Tactical and match performance statistics.
- Five seasons of player performance data.
- 5,707 players across Europe's Top Five leagues.
- Coverage: 2021/22–2025/26.

## Methodology

The project involved the following analytical stages:

1. Data Collection – Gathering player financial and performance data.
2. Data Cleaning – Handling inconsistencies and preparing datasets.
3. Entity Resolution – Matching players across different data sources.
4. Feature Engineering – Creating historical peak value, per-90 performance metrics and position-specific features.
5. Exploratory Data Analysis – Understanding player characteristics and market value patterns.
6. Machine Learning – Developing regression models to estimate player market value.
7. Model Evaluation – Assessing predictive performance and cross-validation.
8. Player Valuation – Identifying valuation gaps and Moneyball ROI.
9. Scouting Intelligence – Developing an interactive scouting application.

## Key Results

- Achieved an R² score of 87.8% in the final tactical valuation model.
- Achieved 87.41% in five-fold cross-validation.
- Identified important valuation factors including reputation, age, recent transfer activity and match performance.
- Developed valuation gap and Moneyball ROI measures to identify potential undervalued players.

## Scouting Application

The project also developed a Streamlit-based scouting application with nine modules:

1. Player Profile Inspector
2. Positional Power Rankings
3. Upcoming Wonderkids
4. Underrated Moneyball Targets
5. Overvalued Player Risk Board
6. Similar Player and Clone Engine
7. Scouting and Transfer Radar
8. Head-to-Head Comparison
9. Club Scout Shortlist

## Tools and Technologies

- Python
- Pandas
- NumPy
- Machine Learning
- Streamlit
- RapidFuzz
- Selenium WebDriver
- Data Visualization
- Entity Resolution

## Project Limitations

The analysis is based on the available Transfermarkt and WhoScored data. International competitions, injury records, confidential contract terms and optical tracking data were not included.

The model is intended as a decision-support tool and not a replacement for professional scouting judgement.

## Project Information

**Project Type:** MSc Business Analytics Academic Project

**Institution:** Manipal Academy of Higher Education (MAHE)

**Student Researchers:** Abel Anil and Bhargav

**Faculty Supervisor:** Dr. Sanket Ledwani

**Project Period:** 2026
