# Tamil Nadu Election Analysis 2021 vs 2026

## Election Data Analysis and Power BI Dashboard

This project analyzes Tamil Nadu Assembly Election data for the years 2021 and 2026.

The goal of this project is to understand regional voting patterns, constituency-level changes, party performance, flipped constituencies, and election competitiveness using Python and Power BI.

Python was used for data cleaning and analysis, while Power BI was used to build an interactive dashboard and present insights visually.

---

## Project Overview

Election data contains valuable information about how people vote across different regions and constituencies.

In this project, I analyzed Tamil Nadu constituency-wise election results for 2021 and 2026 to compare how the election outcome changed over time.

The analysis focuses on:

- Region-wise seat distribution
- Winning party comparison
- Constituency flips
- Party performance
- Victory margin analysis
- Strongholds and battleground constituencies
- Election competitiveness

---

## Objectives

The main objective of this project is to answer the following questions:

- How did different regions vote in Tamil Nadu?
- Which constituencies changed winning parties between 2021 and 2026?
- Which parties gained or lost seats?
- Was the 2026 election more competitive than 2021?
- Which constituencies had strong victory margins?
- Which constituencies had close contests?

---

## Tools and Technologies Used

- Python
- Pandas
- Power BI
- CSV Files
- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Dashboard Storytelling

---

## Dataset

The project uses constituency-wise Tamil Nadu election datasets.

### Raw Data Files

```text
constituency_master.csv
tn2021_results.csv
tn2026_results.csv
```

### Processed Analysis Tables

```text
closest_10_2021
closest_10_2026
constituency_flip
flip_summary
margin_2021
margin_2026
region_seat_comparison
strongholds_10_2021
strongholds_10_2026
winner_2021
winner_2026
```

The dataset contains information such as:

- Constituency name
- Region
- Party
- Candidate
- Votes
- Winning party
- Margin of victory

---

## Project Workflow

```text
Collect election datasets
        ↓
Clean constituency names
        ↓
Fix name mismatches
        ↓
Merge master data with election results
        ↓
Identify winner for each constituency
        ↓
Calculate constituency flips
        ↓
Calculate victory margins
        ↓
Create processed analysis tables
        ↓
Build Power BI dashboard
        ↓
Generate election insights
```

---

## Dashboard Pages

The Power BI dashboard contains three main pages.

### 1. Geographic Story

This page shows region-wise seat distribution and party performance across Tamil Nadu regions.

It helps understand which parties performed better in different regions.

![Geographic Story](assets/geographic_story.png)

---

### 2. Constituency Flip Story

This page shows constituencies where the winning party changed between 2021 and 2026.

It helps identify political shifts at the constituency level.

![Constituency Flip Story](assets/constituency_flip_story.png)

---

### 3. Margin of Victory Analysis

This page compares victory margins between 2021 and 2026.

It identifies stronghold constituencies and close-contest battlegrounds.

![Margin of Victory Analysis](assets/margin_analysis.png)

---

## Key Insights

- Total constituencies analyzed: **234**
- Total regions analyzed: **6**
- Total flipped constituencies: **71**
- Constituencies with no change: **163**
- Average margin in 2021: **22,717.83**
- Average margin in 2026: **16,742.37**

The average victory margin decreased in 2026 compared to 2021.

This indicates that the 2026 election was more competitive than the 2021 election.

---

## Analysis Performed

### Constituency Flip Analysis

The project compares winning parties in 2021 and 2026 for each constituency.

If the winning party changed, the constituency is marked as flipped.

This helps understand where major political changes happened.

---

### Margin Analysis

The margin of victory was calculated for each constituency.

This was used to identify:

- Strongholds with large victory margins
- Battlegrounds with close contests
- Overall election competitiveness

---

### Region-Wise Analysis

Constituencies were grouped into regions.

This helped compare party performance across different parts of Tamil Nadu.

---

## Project Structure

```text
TamilNaduElectionAnalysis/
│
├── data/
│   ├── raw/
│   │   ├── constituency_master.csv
│   │   ├── tn2021_results.csv
│   │   └── tn2026_results.csv
│   │
│   └── processed/
│       ├── closest_10_2021.csv
│       ├── closest_10_2026.csv
│       ├── constituency_flip.csv
│       ├── flip_summary.csv
│       ├── margin_2021.csv
│       ├── margin_2026.csv
│       ├── region_seat_comparison.csv
│       ├── strongholds_10_2021.csv
│       ├── strongholds_10_2026.csv
│       ├── winner_2021.csv
│       └── winner_2026.csv
│
├── assets/
│   ├── geographic_story.png
│   ├── constituency_flip_story.png
│   └── margin_analysis.png
│
├── notebooks/
│   └── election_analysis.ipynb
│
├── dashboard/
│   └── tamil_nadu_election_dashboard.pbix
│
├── README.md
└── requirements.txt
```

---

## How to Use This Project

### 1. Clone the Repository

```bash
git clone <your-github-repository-link>
cd TamilNaduElectionAnalysis
```

### 2. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 3. Run the Python Analysis

Open the notebook or Python script and run the data cleaning and analysis steps.

### 4. Open Power BI Dashboard

Open the `.pbix` file in Power BI Desktop to explore the dashboard.

---

## Business and Analytical Impact

This project shows how election data can be transformed into useful insights.

It can help users understand:

- Regional voting behavior
- Party-wise performance
- Constituency-level political changes
- Competitive constituencies
- Stronghold regions
- Election trend changes over time

---

## What I Learned

While building this project, I learned how to:

- Clean real-world election datasets
- Fix constituency name mismatches
- Merge multiple CSV files
- Calculate winners and victory margins
- Identify flipped constituencies
- Build processed analysis tables
- Create Power BI dashboards
- Present insights using data storytelling

---

## Conclusion

This project helped in understanding how election data can be cleaned, analyzed, and visualized using Python and Power BI.

The analysis shows regional voting patterns, constituency flips, party performance, and margin-based competitiveness.

The project demonstrates practical skills in data cleaning, exploratory data analysis, dashboard creation, and business-style storytelling using data.

---

## Author

Built by **Sujitha** as a Data Analysis, Python, and Power BI portfolio project.