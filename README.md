# 🏞️ National Park Analytics

**An end-to-end Python data pipeline that extracts, cleans, analyzes, and visualizes U.S. National Park Service data — surfacing pet-friendly hiking opportunities and 20-year visitation trends in an auto-generated PDF report.**

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![FPDF2](https://img.shields.io/badge/FPDF2-PDF%20Reports-red)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📖 Overview

This project pulls live data from the **National Park Service (NPS) Developer API**, cleans and normalizes it, and answers two practical questions for park visitors and analysts alike:

1. **Where can I hike with my dog?** — Which National Parks offer the most listed pet-friendly hiking activities, and what are the details (duration, season, trail names)?
2. **Which parks draw the most visitors, and how has that changed?** — Ranking the 54 official U.S. National Parks by cumulative recreation visits from 2006–2025, including the impact of the 2020 disruption.

The pipeline is organized as three sequential Jupyter notebooks that flow from raw API extraction, to cleaning and analysis, to visualization, to a polished PDF deliverable.

## ✨ Key Findings

- **415** pet-friendly activity records were pulled from the NPS Things To Do API, of which **169 (40.7%)** are hiking-related, spanning **25** National Parks.
- **Acadia National Park** leads with **44** listed pet-friendly hikes, followed by Shenandoah (37) and Hot Springs (25).
- Across 2006–2025, **Great Smoky Mountains NP** was the most visited National Park with **218.3M** cumulative recreation visits (14.2% of all visits across 54 parks) — far ahead of Grand Canyon (96.2M) and Yosemite (76.7M).
- **Kobuk Valley National Park** had the fewest visits over the same period, at just **212,358**.

## 🗂️ Project Structure
```text
├── Notebook_01_NPS_API_Data_Extraction.ipynb
├── Notebook_02_National_Park_Petfriendly_Hikes_Data_Analysis.ipynb
├── Notebook_03_National_Park_Annual_Visits_Data_Analysis.ipynb
├── Raw_Data/
│ ├── pet_friendly_national_parks.csv
│ └── visitation_all_parks.csv
├── Charts/
│ ├── top5_NP_visits.png 
│ └── pet_friendly_national_parks.png
├── National_Park_Report.pdf
├── Report.pdf
├── .env
└── README.md
```

**File descriptions:**

- `Notebook_01_NPS_API_Data_Extraction.ipynb` — Pulls and filters pet-friendly activity data from the NPS API
- `Notebook_02_National_Park_Petfriendly_Hikes_Data_Analysis.ipynb` — Cleans data, computes KPIs, builds chart and PDF
- `Notebook_03_National_Park_Annual_Visits_Data_Analysis.ipynb` — Analyzes 20 years of park visitation trends
- `Raw_Data/pet_friendly_national_parks.csv` — Output of Notebook 1
- `Raw_Data/visitation_all_parks.csv` — Input for Notebook 3
- `Charts/top5_NP_visits.png` — Line chart of annual visits, top 5 parks
- `National_Park_Report.pdf` — Final combined analytics report
- `Report.pdf` — Supplementary report
- `.env.example` — An example illustration of `NPS_API_KEY` & `HUGGINGFACE_API_KEY`
Copy this content to .env file and add your API keys.

## 🔄 Pipeline Workflow

| Stage | Notebook | Input | Output |
|---|---|---|---|
| 1. Extract           | `Notebook_01` | NPS `thingstodo` API | `Raw_Data/pet_friendly_national_parks.csv` (415 rows × 14 cols) |
| 2. Clean & Analyze   | `Notebook_02` | Notebook 1 CSV | Cleaned hiking dataset, KPI table, bar chart, PDF section |
| 3. Trend Analysis    | `Notebook_03` | `Raw_Data/visitation_all_parks.csv` | Ranked visitation table, top-5 line chart |

### Notebook 1 — NPS API Data Extraction

Calls the official [NPS Developer API](https://www.nps.gov/subjects/developer/api-documentation.htm) `thingstodo` endpoint, then filters records where:

- `arePetsPermitted == "true"`, **and**
- the related park's `designation` is exactly `"National Park"` (excluding monuments, historic sites, etc.)

Each activity–park relationship becomes one row, with `try`/`except`-guarded field extraction so malformed API records don't break the run.

### Notebook 2 — Pet-Friendly Hikes Analysis

- Loads the raw CSV and profiles it (row/column counts, duplicates, missing values, dtypes).
- Fills missing descriptive fields with `"Unknown"`, strips whitespace, and strips HTML markup from long-form NPS descriptions using regex.
- Applies a two-stage filter: pet-friendly, then hiking-related (`activityName` containing `"hik"`, e.g. *Hiking*, *Front-Country Hiking*).
- Aggregates hike counts per park and computes KPIs (totals, top park, hiking share of all pet-friendly activities).
- Renders a horizontal bar chart (top 3 parks highlighted) and compiles a PDF report via `fpdf2`.

### Notebook 3 — Annual Visitation Analysis

- Loads 20 years (2006–2025) of NPS unit visitation data and filters to the 54 units officially designated `"National Park"`.
- Runs a data-quality pass (duplicates, nulls, whitespace normalization).
- Computes cumulative visitation totals per park, ranks them, and isolates the top 5.
- Plots a multi-year line chart of annual visits for the top 5 parks, capturing the 2020 dip and subsequent recovery.

## 🛠️ Tech Stack

- **Data collection:** `requests`, `python-dotenv`
- **Data wrangling:** `pandas`, `re`, `os`, `pathlib`
- **Visualization:** `matplotlib`
- **PDF generation:** `fpdf2`
- **Environment:** Jupyter Notebook (Python 3.10)

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas python-dotenv requests matplotlib fpdf2
```

### Configuration

1. Request a free API key at the [NPS Developer portal](https://www.nps.gov/subjects/developer/get-started.htm).
2. Create a `.env` file in the project root:

   ```text
   NPS_API_KEY=your_nps_api_key_here
   ```

3. Do not commit `.env` — add it to `.gitignore`; it contains a credential.

### Running the pipeline

Run the notebooks in order:

```bash
jupyter notebook Notebook_01_NPS_API_Data_Extraction.ipynb
jupyter notebook Notebook_02_National_Park_Petfriendly_Hikes_Data_Analysis.ipynb
jupyter notebook Notebook_03_National_Park_Annual_Visits_Data_Analysis.ipynb
```

Notebook 1 creates `Raw_Data/` and populates it — subsequent notebooks read from that checkpoint so the NPS API isn't called repeatedly.

## ⚠️ Data Notes & Limitations

- `arePetsPermitted = "true"` reflects the NPS record's general flag, not a park-wide guarantee — leash rules, restricted zones, and seasonal closures can still apply. Always confirm via the linked official NPS page (`url` field) before planning a trip.
- Visitation figures are recreation visits, not unique visitors — one person can be counted multiple times.

## 📌 Possible Next Steps

- Cross-reference pet-friendly hikes with visitation volume to flag high-traffic, dog-friendly trails.
- Add geospatial mapping (latitude/longitude are already captured in the raw extract).
- Automate the pipeline with a scheduled job (e.g., cron) to refresh data and regenerate the PDF periodically.
- Deduplicate/validate high-priority trail recommendations against live NPS pages.

## 📄 License

This project is available under the MIT License. NPS data is sourced from the public [National Park Service Developer API](https://www.nps.gov/subjects/developer/api-documentation.htm).
