# Start here · Reproduce the Food Access Atlas analysis and map

This project uses USDA Food Access Research Atlas data to model food
access at the census-tract level and map the results by county. The map
includes three source-linked action briefs for residents and local leaders.

## 1. Get the project and input data

**Requirements:** Python 3 and an internet connection. Python 3.12 is
recommended because the notebook was tested with that version.

Clone this repository or select **Code → Download ZIP** on GitHub and
extract it. Open a terminal in the project folder that contains
`requirements.txt`.

The notebook looks for this input file:

```text
data/raw/food_access_atlas.csv
```

If the file is missing, open the [USDA download page](https://ers.usda.gov/data-products/food-access-research-atlas/download-the-data).
Find **2019 Large Retailer Access Map (LRAM)**, formerly the Food Access
Research Atlas, and download the **CSV ZIP**. Extract the CSV, rename it
`food_access_atlas.csv`, and put it in `data/raw/`. Keep the repository’s
`variable_lookup.csv` in the same folder.

## 2. Set up Python and launch JupyterLab

**macOS or Linux (Bash or Zsh)**

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -3 --version
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

With the virtual environment active, install the dependencies and
launch JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

## 3. Run the notebook and open the map

1. Open `notebook/food_access_analysis.ipynb` in JupyterLab.
2. Leave `REFRESH_BRIEFS = False` in Section 8.3 to use the included briefs.
3. Select **Kernel → Restart Kernel and Run All Cells**.
4. View the interactive map in Section 8.5 or open
   `results/food_access_county_map.html` in your browser.

The first map build downloads and caches county boundaries. The map
background loads over the internet. With the original input, expect
**71,782 retained tracts**, **3,139 matched county summaries**, and
**three action briefs**.

Hover over a county to compare its mean model score with the observed
USDA share. Click a blue marker to read the county’s action brief and
open its sources.

## 4. Optional · Refresh the action briefs with OpenAI

The default run uses the three included briefs and needs no OpenAI API
key. To request new cited drafts for missing or changed inputs, install
the OpenAI Python package in the environment used by Jupyter:

```bash
python -m pip install openai
```

Set `REFRESH_BRIEFS = True` in Section 8.3, then run Sections 8.3–8.5.
If new drafts are needed, the notebook uses `OPENAI_API_KEY` from your
environment or asks for a key in Jupyter.

### If Jupyter asks for an API key

1. Go to the [OpenAI API keys page](https://platform.openai.com/api-keys).
2. Sign in, select your API project, and choose **Create new secret key**.
3. Copy the key, paste it into the hidden Jupyter prompt, and press **Enter**.
   Keep the key out of notebook cells, GitHub, and screenshots.

Press **Enter** with the prompt empty to skip generation and continue
with the included or cached briefs. Successful responses are saved to
`results/researched_county_briefs.json`. Review new drafts and their
citations before sharing the map. Set `REFRESH_BRIEFS = False` for future
runs that use saved briefs.

## 5. Check the outputs

| File | What it contains |
| --- | --- |
| `results/model_metrics.csv` | Held-out metrics for the baseline and both model versions |
| `results/model_evaluation.png` | ROC, precision–recall, and calibration plots |
| `results/tract_scores.csv` | USDA labels and model scores by census tract |
| `results/county_scores.csv` | County mean model scores, observed USDA shares, and tract coverage |
| `results/food_access_county_map.html` | Interactive map and source-linked action briefs |
| `results/run_metadata.json` | Input checksum, package versions, split settings, selected features, and metrics |

## Troubleshooting

- **Input CSV missing.** Confirm the extracted file is named
  `food_access_atlas.csv` and sits in `data/raw/` under the project folder.
- **Folium import fails.** Confirm `requirements.txt` includes
  `folium==0.20.0`. Install the requirements in the environment used by
  the notebook kernel, then restart the kernel.
- **OpenAI refresh fails.** Set `REFRESH_BRIEFS = False` and rerun Sections
  8.3–8.5 to build the map with the saved briefs.
- **Map output missing.** Check Section 8.5 for errors and look for
  `results/food_access_county_map.html`.
