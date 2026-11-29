# Reproduce the Food Access Atlas Analysis

This notebook uses the USDA Food Access Research Atlas to model which U.S. census tracts meet the USDA’s low-income, low-access designation. It compares model performance with and without the USDA low-income flag, then summarizes tract scores by county.

## 1. Get the project

Clone the repository or use **Code → Download ZIP** on GitHub and extract it. Open a terminal in the project folder containing `requirements.txt`.

You’ll need Python 3 installed. Run the commands for your operating system below.

## 2. Create and activate a virtual environment

### macOS or Linux (Bash or Zsh)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Windows (PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## 3. Install dependencies and start JupyterLab

With the virtual environment active, run:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

## 4. Run the notebook

In JupyterLab, open `notebook/food_access_analysis.ipynb` and select **Kernel → Restart Kernel and Run All Cells**. The notebook reads the included USDA data and writes its outputs to `results/`.

## What to look for

| Output | What it contains |
| --- | --- |
| `results/model_metrics.csv` | Held-out evaluation metrics for the baseline and both model runs |
| `results/tract_scores.csv` | USDA labels and model scores for individual census tracts |
| `results/county_scores.csv` | Average tract model scores and the observed share of included tracts meeting the USDA designation |
| `results/model_evaluation.png` | ROC, precision–recall, and calibration plots |

The checked-in run reports a held-out ROC-AUC of **0.899** with the USDA low-income flag and **0.825** with that flag excluded. Both runs use the same held-out tracts.

## Interactive map

These steps reproduce the notebook analysis and its exported results. The earlier interactive HTML map is a separate demo, and its optional policy popup uses a local Ollama server. You can run the notebook without a map API key or Ollama.
