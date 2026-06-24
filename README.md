Tamil Nadu Election Analysis 2021 vs 2026
------------------------------------------

* Project Overview

  This project analyzes Tamil Nadu Assembly Election data for the years 2021 and 2026. The main goal of this project is to understand voting patterns, regional seat distribution, constituency-level changes, party performance, and election competitiveness.

  The project was built using Python, Pandas, and Power BI. Python was used for data cleaning and analysis, while Power BI was used to create an interactive dashboard.

* Objective

  The objective of this project is to answer the following questions:

    1. How did different regions vote in Tamil Nadu?
    2. Which constituencies changed winning parties?
    3. Which parties gained or lost seats?
    4. Was the 2026 election more competitive than 2021?
    5. Which constituencies had strong victory margins and close contests?

* Tools and Technologies Used

    - Python
    - Pandas
    - Power BI
    - CSV Files
    - Data Cleaning
    - Data Visualization
    - Exploratory Data Analysis

* Dataset

  The project uses constituency-wise election datasets.

  Files used in this project:
    Raw Data Files

    1. constituency_master.csv
    2. tn2021_results.csv
    3. tn2026_results.csv

    Processed Analysis Tables
    1. closest_10_2021
    2. closest_10_2026
    3. constituency_flip
    4. flip_summary
    5. margin_2021
    6. margin_2026
    7. region_seat_comparison
    8. strongholds_10_2021
    9. strongholds_10_2026
    10. winner_2021
    11. winner_2026


 The dataset contains details such as constituency name, region, party, candidate, votes, winner, and margin of victory.

* Project Workflow

   1. Collected election datasets for 2021 and 2026.
   2. Cleaned constituency names and corrected mismatches.
   3. Merged constituency master data with election result data.
   4. Identified winning party for each constituency.
   5. Calculated constituency flips between 2021 and 2026.
   6. Calculated margin of victory.
   7. Created Power BI dashboard pages for analysis.
   8. Generated insights from the dashboard.

* Dashboard Pages

    - Geographic Story

           This page shows region-wise seat distribution and party performance across Tamil Nadu regions.

    - Constituency Flip Story

           This page shows constituencies where the winning party changed between 2021 and 2026.

    - Margin of Victory Analysis

            This page compares average victory margins and identifies strongholds and battleground constituencies.

     - Key Insights

            -> Total constituencies analyzed: 234
            -> Total regions analyzed: 6
            -> Total flipped constituencies: 71
            -> Constituencies with no change: 163
            -> Average margin in 2021: 22,717.83
            -> Average margin in 2026: 16,742.37
  The average margin decreased in 2026, which indicates that the 2026 election was more competitive.

* Dashboard Preview

   Geographic Story

      ![Dashboard Page 1](image-1.png)

   Constituency Flip Story

      ![Dashboard Page 2](image-2.png)

   Margin of Victory Analysis

      ![Dashboard Page 3](image-3.png)

 * Conclusion

This project helped in understanding how election data can be cleaned, analyzed, and visualized using Python and Power BI. The analysis shows regional voting patterns, constituency flips, party performance, and margin-based competitiveness.

This project demonstrates practical skills in data cleaning, exploratory data analysis, dashboard creation, and business-style storytelling using data.
