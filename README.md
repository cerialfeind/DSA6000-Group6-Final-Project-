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

The table below lists the repository's analysis inputs and saved RQ3 result tables. Compressed inputs can be read directly by pandas; the RQ1 and RQ3 notebooks currently look for `detroit_cleaned_dataset.csv`, so unzip its `.gz` copy before uploading it to those notebooks.

| File | Contribution to the notebooks |
|---|---|
| `detroit_cleaned_dataset.csv.gz` | Event-level parcel, auction, permit, blight, demolition, and location history used by RQ1 to predict permits after auction and by RQ3 to model auction prices. |
| `acs_tracts.json` | Census tract population, income, and poverty characteristics joined to auction sales in RQ3. |
| `data/parcel_file.csv.gz` | Parcel locations, residential status, and census-tract assignments; supplies tract parcel denominators and geography joins for RQ2. |
| `data/blight_tickets.csv.gz` | Blight enforcement events used as an RQ2 outcome. |
| `data/building_permits.csv` | Permit records used to measure investment outcomes in RQ2. |
| `data/dlba_ownitnow.csv` | DLBA Own It Now sales used with auction and listing records to identify DLBA properties in RQ2. |
| `data/external/acs_2020_tracts.csv` | ACS 2016–20 tract baseline characteristics used alongside population change in RQ2. |
| `data/external/dlba_past_listings.csv` | Historical DLBA listings used to identify properties the DLBA sold or listed in RQ2. |
| `data/external/dlba_auction_sales.csv` | DLBA auction sales used as the exposure in RQ2; a saved City of Detroit ArcGIS copy that the notebook downloads only if missing. |
| `data/external/city_completed_demolitions.csv` | Completed demolition events used as an RQ2 control and event series; a saved City of Detroit ArcGIS copy that the notebook downloads only if missing. |
| `data/external/census_raw/mi2010.pl.zip`, `data/external/census_raw/mi2020.pl.zip` | 2010 and 2020 Census redistricting population counts used to calculate tract population change for RQ2. |
| `data/external/census_raw/TAB2010_TAB2020_ST26.zip` | Census relationship file used to crosswalk 2010 tract boundaries to 2020 tracts for the RQ2 population-change measure. |
| `data/external/tl_2020_26_tract/tl_2020_26_tract.shp`, `tl_2020_26_tract.dbf`, `tl_2020_26_tract.shx`, `tl_2020_26_tract.prj`, `tl_2020_26_tract.cpg`, `tl_2020_26_tract.shp.ea.iso.xml`, `tl_2020_26_tract.shp.iso.xml` | TIGER/Line 2020 Michigan tract boundaries and their required geometry, attribute, projection, and metadata sidecars; used to assign events and map tracts in RQ2. |
| `model_results_3class.csv` | Saved RQ3 cross-validation results for predicting low, medium, or high auction-price classes. |
| `model_results_two_class.csv` | Saved RQ3 cross-validation results for distinguishing low- from high-price auctions. |
| `model_results_time_split.csv` | Saved RQ3 results from training on earlier years and testing on later auction years. |
| `feature_importance_3class.csv` | Saved RQ3 permutation feature importance for the three-class price model. |
| `feature_importance_2class.csv` | Saved RQ3 permutation feature importance for the two-class price model. |
