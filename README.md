# DSA Final Project Group 6: Analyzing Detroit Land Bank Authority Property Sales

The notebook 'RQ1_Final_Colab (1).ipynb' has the analysis for question 1. 'DSA6000Q2_population_loss.ipynb' has the analysis for research question 2.  ' DBLA_RQ3.ipynb' contains research for  question 3. The repo includes all the data for each question.

## Run it in the browser (GitHub Codespaces)

1. On this repo's page on GitHub, click **Code → Codespaces → Create codespace on main**.
2. Wait for the setup to finish. It installs the packages in `requirements.txt` automatically.
3. The notebook opens automatically. Pick the Python kernel when VS Code asks, then click **Run All**.

## Run it on your own computer

```bash
git clone <this repo's URL>
cd RQ2
pip install -r requirements.txt
jupyter notebook (Notebook_Name_Here).ipynb
```

Run the notebook from the repo's top folder. It reads data from `data/` using paths relative to that folder.

## Data

| File | Notes |
|---|---|
| `data/parcel_file.csv.gz`, `data/blight_tickets.csv.gz` | Compressed to stay under GitHub's 100 MB file limit. pandas reads them directly. |
| `data/building_permits.csv`, `data/dlba_ownitnow.csv` | |
| `data/external/acs_2020_tracts.csv` | ACS 2016–20 tract baseline |
| `data/external/dlba_past_listings.csv` | |
| `data/external/dlba_auction_sales.csv`, `data/external/city_completed_demolitions.csv` | Saved copies of the City of Detroit ArcGIS layers. The notebook downloads them again only if these files are missing. |
| `data/external/census_raw/` | 2010 and 2020 census redistricting files and the 2010→2020 tract relationship file |
| `data/external/tl_2020_26_tract/` | TIGER/Line 2020 census tracts for Michigan |
