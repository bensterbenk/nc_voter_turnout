# NC Voter Turnout 

County-level demographic turnout tables for North Carolina elections, built from publicly available data from the North Carolina State Board of Elections.

🔗 **Live Demo:** https://nc-voter-turnout.vercel.app/

This project:

- Joins statewide voter history and voter registration records using SQL
- Aggregates ballots cast by county and demographic group
- Calculates turnout rates using historical registration totals
- Serves the results to a small React + Vite web app for interactive exploration

It is designed as a reproducible data pipeline + lightweight frontend for analyzing turnout disparities across demographic groups.

---

## What This Project Does

For a given election, this repository uses SQL queries in a Python script tables of:

- Total ballots cast  
- Total registered voters  
- Turnout rate  

Grouped by:

- County  
- Race  
- Gender  
- Ethnicity  
- Party  

Turnout is calculated as:

```
Turnout = (Ballots Cast by Group) / (Registered Voters in Group at Time of Election)
```

The resulting CSV files are used by the frontend to allow filtering and county-level exploration.

---

## Data Sources 

All data comes from the North Carolina State Board of Elections:

1. **Statewide Voter History (VHIS)**  
   Records of each time a voter participated in an election  
   https://www.ncsbe.gov/results-data/voter-history-data  

2. **Statewide Voter Registration (NCVOTER)**  
   One record per registered voter, including demographic fields  
   https://www.ncsbe.gov/results-data/voter-registration-data  

3. **Historical Voter Registration Statistics**  
   Registered voter totals by demographic group at the time of each election  
   https://www.ncsbe.gov/results-data/voter-registration-data  

---

## How It Works 

At a high level:

Using DuckDB:

- Voter history is joined to voter registration on `NCID`
- Ballots cast are grouped by:
  - county
  - race
  - gender
  - ethnicity
  - party
- These counts are compared to historical registration totals
- Turnout is calculated for each demographic slice

The heavy lifting is done with SQL inside the build scripts.

---

## Project Structure 

```
data/
  raw/
    ncvhis/        # voter history files
    ncvoter/       # voter registration files
    voter_stats/   # voter_stats_YYYYMMDD.txt files
  derived/         # DuckDB database + generated CSV outputs

scripts/
  build_demographic_turnout.py
  build_demographic_turnout_all.py

web/
  src/data/        # generated CSVs consumed by frontend
```

### Raw Data Expectations

The following structure is expected:

```
data/raw/voter_stats/
  voter_stats_20201103.txt
  voter_stats_20221108.txt
  voter_stats_20241105.txt
```

Voter history and registration files should be placed in:

```
data/raw/ncvhis/
data/raw/ncvoter/
```

These datasets can be found in the Data Sources section above. 

---

## Quickstart 

### Prerequisites

- Python 3.9+
- `duckdb` Python package  

```
pip install duckdb
```

- Node 18+ and npm (for the web app)

---

### 1️⃣ Build Turnout Data

Build turnout for a single election:

```
python scripts/build_demographic_turnout.py --election_mmddyyyy 11/04/2025
```

Build turnout for all elections found in `data/raw/voter_stats/`:

```
python scripts/build_demographic_turnout_all.py
```

Outputs are written to:

- `data/derived/`
- `web/src/data/` (for use in the frontend)

---

### 2️⃣ Run the Web App

```
cd web
npm install
npm run dev
```

Then open:

http://localhost:5173

---

## Example Output 📈

For each election, the pipeline generates:

- County-level turnout tables by demographic slice
- Combined CSV across multiple elections (if using the “all” script)
- QA CSVs for validation

The web app allows filtering by demographic category and visual comparison across counties.

---
