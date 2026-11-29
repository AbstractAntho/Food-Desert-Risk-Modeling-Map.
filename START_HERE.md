# Start here · Run the Food Access Atlas project

You’ll download the project and its data, run a few setup commands in a
terminal, then open the notebook and view the map in your browser.

## What you need

- **Python 3.** Python 3.12 is recommended because the notebook was tested
  with that version. If Python is missing, install it from
  [python.org](https://www.python.org/downloads/).
- **An internet connection** to install packages, download county outlines,
  and load the map background.

The default run includes three action briefs and requires no OpenAI API key.

## 1. Download and extract the project

On the GitHub repository page, click **Code → Download ZIP**. Extract the
ZIP and open the extracted folder. You should see `requirements.txt` and
the `data/` and `notebook/` folders.

## 2. Put the USDA data in the project folder

Open `data/raw/` in Finder or File Explorer. If `food_access_atlas.csv` is
already there, go to step 3.

Otherwise:

1. Open the [USDA download page](https://ers.usda.gov/data-products/food-access-research-atlas/download-the-data).
2. Find **2019 Large Retailer Access Map (LRAM)**, formerly the Food Access
   Research Atlas, and download its **CSV ZIP**.
3. Extract the CSV, rename it `food_access_atlas.csv`, and move it into the
   project’s `data/raw/` folder. Keep `variable_lookup.csv` alongside it.

The CSV should now be at `data/raw/food_access_atlas.csv` relative to the
project folder.

## 3. Open a terminal in the project folder

**On macOS:** Open Terminal. Type `cd` followed by a space, then drag the
**extracted project folder** from Finder into the Terminal window. Press
Enter.

**On Windows:** Open the extracted project folder in File Explorer. Click
the address bar, type `powershell`, and press Enter.

## 4. Set up Python in the terminal

Run the commands for your operating system **in the terminal, one line at
a time**.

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

The version command should show **Python 3**. After activation, your
terminal prompt should show `(.venv)`.

## 5. Install the packages and start JupyterLab

In the **same terminal window**, run:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Keep that terminal window open. JupyterLab should open in your browser.
If it doesn’t, copy the full JupyterLab URL printed in Terminal and paste
it into your browser.

## 6. Run the notebook in JupyterLab

1. In the **JupyterLab file browser**, open `notebook/`, then
   `food_access_analysis.ipynb`.
2. Leave `REFRESH_BRIEFS = False` in Section 8.3 to use the included briefs.
3. In the notebook menu, choose **Kernel → Restart Kernel and Run All Cells**.
4. Scroll to **Section 8.5** to see the map. You can also open
   `results/food_access_county_map.html` in your browser.

With the original input, expect **71,782 retained tracts**, **3,139
matched county summaries**, and **three action briefs**. Hover over a
county to compare its mean model score with the observed USDA share.
Click a blue marker to read the corresponding brief and its sources.

## Optional · Generate new action briefs with OpenAI

1. With JupyterLab open, open a **new terminal** in the project folder.
   Activate the same `.venv` using the command from step 4, then run:

   ```bash
   python -m pip install openai
   ```

2. Return to the **notebook in your browser**. Set `REFRESH_BRIEFS = True`
   in Section 8.3 and run Sections 8.3–8.5 in order.
3. If the notebook needs a new draft, it uses `OPENAI_API_KEY` from the
   environment or asks for a key in Jupyter. To get a key, sign in to the
   [OpenAI API dashboard](https://platform.openai.com/api-keys), select
   your API project, and choose **Create new secret key**.
4. Paste the key into the **hidden Jupyter prompt** and press Enter.
   Press Enter with the field empty to skip generation. Keep your key
   out of notebook cells and GitHub.

Successful drafts are cached in `results/researched_county_briefs.json`.
Review the drafts and source links before sharing the map. Set
`REFRESH_BRIEFS = False` to use the saved briefs on future runs.

## Output files

| File | Contents |
| --- | --- |
| `results/model_metrics.csv` | Held-out metrics for the baseline and both model versions |
| `results/model_evaluation.png` | ROC, precision–recall, and calibration plots |
| `results/tract_scores.csv` | USDA labels and model scores by census tract |
| `results/county_scores.csv` | County mean model scores, observed USDA shares, and tract coverage |
| `results/food_access_county_map.html` | Interactive county map and source-linked briefs |
| `results/run_metadata.json` | Input checksum, package versions, split settings, features, and metrics |

## Troubleshooting

- **Missing input CSV.** Open the project folder and check that the CSV is
  named `food_access_atlas.csv` and sits inside `data/raw/`.
- **Folium import error.** In the terminal with `.venv` active, run
  `python -m pip install folium==0.20.0`. Then restart the notebook kernel.
- **OpenAI refresh error.** Set `REFRESH_BRIEFS = False` and rerun Sections
  8.3–8.5 to build the map with the included or cached briefs.
- **Map missing.** Check Section 8.5 for an error. If that cell printed a
  saved file path, open `results/food_access_county_map.html` directly.
