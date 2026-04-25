# Note on AI Usage

This project was developed with the assistance of an AI coding agent (GitHub Copilot / Gemini 3.1 Pro) operating within the VS Code environment. Below is a detailed, transparent account of how AI was utilized across the four phases of this assignment:

1. **Project Structuring and Phase 1 (Data Cleaning):** 
   I used the AI agent to write the foundational Pandas data wrangling script. I provided my core research question regarding cartel violence in Mexican border cities, and the AI translated this into programmatic logic. It used pattern matching (`str.contains`) to categorize ACLED actors—identifying 'Cartel' vs 'Military/Police' entities—which was critical for feature engineering.

2. **Phase 2 (Exploratory Data Analysis):** 
   The AI assisted in rapidly generating summary statistics and baseline visualization code. By prompting the AI to "generate summary statistics and basic plots," the agent produced histograms and static geographical scatter plots using `matplotlib` and `seaborn`.

3. **Phase 3 (Deep Analysis & Interactive Visualization):** 
   This phase required high methodological rigor. The AI helped design a complex `categorize_violence` function to disaggregate the ACLED data into analytical buckets (e.g., 'Cartel vs State Forces' vs 'Cartel Targeting Civilians'). Furthermore, the AI generated the code for the interactive `Plotly` time-series chart and the `Folium` MarkerCluster map. When I encountered a `ValueError` regarding `nbformat` rendering in Jupyter, the AI autonomously diagnosed the missing dependency, injected the `%pip install` command, and restarted the kernel.

4. **Phase 4 (Report Generation):** 
   Finally, the AI acted as a drafting assistant. I prompted it to synthesize the findings from Phase 2 and 3 into a cohesive, ~1500-word academic HTML report. The AI formatted the HTML, embedded the standalone `fig_time.html` and `map_tijuana.html` via iframes, and enriched the methodological narrative to meet university grading standards.
