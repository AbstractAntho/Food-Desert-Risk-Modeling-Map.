# Food Access Atlas · Classification and Interactive County Map

**Anthony Moore · UC Berkeley**

How can communities identify where low income and limited grocery access overlap, and what can they do next? I used the USDA Food Access Research Atlas to model tract-level food access and built an interactive map that compares model scores with observed USDA designations across **3,139 counties**.

The map also includes **three source-linked, AI-assisted action briefs**. Each gives residents a step they can take, proposes a pilot local leaders could evaluate, and suggests how to measure whether access improves.

[View the notebook](notebook/food_access_analysis.ipynb) · [Reproduce the analysis and map](START_HERE.md)
![County food access map with San Diego’s action brief open](food-access-map.png)

## Results

The analysis retained **71,782 census tracts**. All models were evaluated on the same stratified holdout set.

| Model | Held-out ROC-AUC |
| --- | ---: |
| Class-prior baseline | 0.500 |
| Logistic regression with the USDA low-income flag available | 0.899 |
| Logistic regression with the USDA low-income flag excluded | 0.825 |

The USDA low-income flag is part of the target definition. I reran feature selection and training without it to see how much performance depended on that input. Without the flag, the model still ranked a randomly chosen USDA-flagged tract above an unflagged tract about **83% of the time** on the holdout set.

## How it works

1. **Validate the data.** Check tract IDs, required fields, and the USDA target `LILATracts_1And10`. Report exclusions due to missing values.
2. **Train and compare models.** Use an 80/20 stratified split. For each model, rank features with a random forest fitted on the training set, then fit class-weighted logistic regression on the top ten features.
3. **Evaluate on held-out tracts.** Compare both models with a class-prior baseline using ROC-AUC, average precision, and threshold-based metrics.
4. **Summarize and map county results.** Average tract model scores by county, calculate the observed share of analyzed tracts meeting the USDA designation, and join the summaries to county boundaries using five-digit FIPS codes.

## Explore the map

Run the notebook or follow [START_HERE.md](START_HERE.md) to generate `results/food_access_county_map.html`. Open the exported file in a browser or view it inline in Jupyter.

- **Map color** shows the county’s average model score across analyzed tracts.
- **Hover** to compare the score with the observed percentage of analyzed tracts flagged by the USDA.
- **Click a county** to see both model scores and how many tracts were analyzed.
- **Click a blue marker** to read a brief for Lyman County, South Dakota, San Diego County, California, or Navajo County, Arizona.

## Community action briefs

The briefs connect county indicators to local sources and distinguish existing services from proposals for local review. They cover questions such as whether residents can reliably reach food pickup sites, whether transit schedules make grocery trips harder, and whether outreach could improve access to benefits.

Suggested measures include **grocery travel time, affordability, missed pickups, and distribution reliability**. Where the data supports it, the briefs suggest checking whether improvements reach residents across income, race and ethnicity, and vehicle-access groups.

The three included briefs display without an API key. An optional OpenAI research step can generate and cache new cited drafts for those counties.

## Limitations

The USDA inputs are historical. The model was evaluated on held-out tracts. Holding out entire counties would test how well it generalizes geographically. County summaries include training tracts and give each analyzed tract equal weight. The class-weighted model scores are uncalibrated.

Use the map to identify places for follow-up. Evaluate proposed interventions using outcomes residents experience directly, such as grocery costs, travel times, and reliable access to food.

## Repository guide

| Path | Contents |
| --- | --- |
| [`START_HERE.md`](START_HERE.md) | Setup and reproduction instructions |
| [`notebook/food_access_analysis.ipynb`](notebook/food_access_analysis.ipynb) | Data validation, modeling, evaluation, and map export |
| `data/raw/` | Source notes and variable lookup, plus the USDA CSV after local setup |
| `results/` | Metrics, figures, tract and county summaries, run metadata, and the generated map |

**Tools** · Python, pandas, NumPy, scikit-learn, Matplotlib, Folium, JupyterLab, and the OpenAI Responses API for optional brief refreshes.

**Data source** · [USDA Food Access Research Atlas](https://ers.usda.gov/data-products/food-access-research-atlas/)
