# Data Science in Politics & Public Administration: Border Violence Analysis

## Project Overview
This repository contains a comprehensive data-driven analysis of political and cartel violence in Mexican border cities, with a localized focus on Tijuana. The core question investigated is: *How have the patterns of political and cartel violence affected targeted civilians and state security forces in specific Mexican border cities like Tijuana during recent years?*

## Project Structure
* `data/`: Contains the raw and cleaned ACLED dataset.
* `code/`: 
  * `01_data_cleaning.ipynb`: Data filtering, missing value handling, and actor feature engineering.
  * `02_exploration.ipynb`: Summary statistics, temporal EDA, and static geographical visualizations.
  * `03_analysis.ipynb`: Advanced data wrangling mapping out specific violence typologies, interactive Plotly line charts, and Folium spatial clustering.
  * `Z_generate_report.py`: An automated script that aggregates visual outputs and renders the final narrative HTML document.
* `docs/`: 
  * `index.html`: The final ~1500-word interactive analytical report.
  * `note_on_ai_use.md`: A 500-word disclosure regarding the use of AI in this project.

## Core Findings
1. Temporal analysis indicates a "balloon effect," where spikes in direct Cartel-vs-State military friction often correlate directly with subsequent spikes in civilian-targeted violence.
2. Geospatial mapping of Tijuana demonstrates that gangland turf wars are heavily embedded in dense, low-income residential zones, far beyond the immediate border checkpoints. 

## Data Source
* **Armed Conflict Location & Event Data Project (ACLED)**: Real-time, disaggregated conflict data covering political violence and protest.
