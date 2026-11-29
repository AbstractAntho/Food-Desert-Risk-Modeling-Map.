# Reproduce the Food Access Atlas analysis and map

## 1. Get the project and input data

Clone the repository or select **Code → Download ZIP** on GitHub and extract it. Open a terminal in the project folder containing `requirements.txt`.

The notebook expects the USDA input at:

```text
data/raw/food_access_atlas.csv
```

If that file is missing, go to the [USDA download page](https://ers.usda.gov/data-products/food-access-research-atlas/download-the-data), find the **2019 Large Retailer Access Map (LRAM)**, and download its CSV ZIP. Extract the CSV, rename it `food_access_atlas.csv`, and place it in `data/raw/`. Keep `variable_lookup.csv` in the same folder. The project’s source notes are in `data/raw/source_notes.csv`.

## 2. Set up Python

**Requirements:** Python 3 and an internet connection for installing
dependencies and downloading the county boundaries. Python 3.12 is
recommended because the notebook was tested with that version.

Check your Python version with `python3 --version` on macOS or Linux,
or `py -3 --version` in Windows PowerShell. Then create and activate
a virtual environment from the project folder.

**macOS or Linux (Bash or Zsh)**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the dependencies and start JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

## 3. Run the notebook and open the map

1. Open [`notebook/food_access_analysis.ipynb`](notebook/food_access_analysis.ipynb) in JupyterLab.
2. Leave `REFRESH_BRIEFS = False` in Section 8.3.
3. Select **Kernel → Restart Kernel and Run All Cells**.
4. View the map in Section 8.5 or open `results/food_access_county_map.html` in a browser.

The first map build downloads and caches county outlines. The background tiles load over the internet. The default run shows the three included action briefs without an OpenAI API key.

With the original input, expect **71,782 retained tracts**, **3,139 matched county summaries**, and **three action briefs**. Hover over a county to compare its mean model score with the observed USDA share. Click a blue marker to verify that the brief and its source links open.

## 4. Check the outputs

| File | Contents |
| --- | --- |
| `results/model_metrics.csv` | Held-out metrics for the baseline and both trained models |
| `results/model_evaluation.png` | ROC, precision–recall, and calibration plots |
| `results/tract_scores.csv` | USDA labels and model scores by census tract |
| `results/county_scores.csv` | County mean scores, observed USDA shares, and tract coverage |
| `results/food_access_county_map.html` | Interactive map and source-linked action briefs |
| `results/run_metadata.json` | Input checksum, package versions, split settings, features, and metrics |

## Optional · Refresh the action briefs

Install the OpenAI Python package in the notebook’s environment.

```bash
python -m pip install openai
```

Set `REFRESH_BRIEFS = True` in Section 8.3 and run Sections 8.3–8.5. The notebook reads `OPENAI_API_KEY` from the environment or prompts for it. Keep your key out of the notebook and repository.

The notebook requests cited drafts when the cache has no matching entry for the county’s inputs and prompt. It saves successful responses to `results/researched_county_briefs.json`. Review the drafts and their citations before publishing the map. Set `REFRESH_BRIEFS = False` to build the map using saved briefs.

## Troubleshooting

- **Input CSV missing.** Confirm that the extracted CSV is named `food_access_atlas.csv` and lives in `data/raw/` under the project folder.
- **Folium import fails.** Confirm `requirements.txt` includes `folium==0.20.0`, install the requirements in the environment used by the notebook kernel, and restart the kernel.
- **Map output missing.** Check Section 8.5 for errors and look for `results/food_access_county_map.html`.
