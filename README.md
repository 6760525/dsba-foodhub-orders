# FoodHub Order Analysis

Exploratory analysis of 1,898 New York food-delivery orders examining cuisine demand, preparation and delivery stage durations, order costs, and rating coverage.

**Status:** reproducible demonstration (includes a synthetic sample generator; original course CSV omitted) ·
**Origin:** Post Graduate Program in Data Science and Business Analytics (UT Austin McCombs / Great Learning), November 2022 ·
**Case study:** https://portfolio.tyurin.me/dsba/foodhub.html

## Overview

FoodHub connects diners, restaurants, and couriers across New York. Using a course-provided sample of 1,898 orders across 178 restaurants and 1,200 customers (`foodhub_order.csv`, not included in this repository), `FoodHub.ipynb` explores order concentration by cuisine and restaurant, spending distribution, unrated orders, and elapsed times across two recorded intervals: restaurant confirmation to courier pickup (`food_preparation_time`) and pickup to drop-off (`delivery_time`).

Key findings from the notebook:

- **1,898 orders** across 178 restaurants and 1,200 customers; 71.2% (1,351) were placed on weekends.
- **736 orders (38.8%) have no rating** (`Not given`); all rated orders are 3–5 stars.
- **Mean delivery time (pickup to drop-off):** **28.34 minutes** on weekdays vs **22.47 minutes** on weekends, while confirmation-to-pickup time is nearly flat (27.2 vs 27.4 minutes).
- **10.5% of orders (200)** take more than 60 minutes from restaurant confirmation to drop-off.

![Mean duration by order stage on weekdays vs weekends](docs/foodhub-stages.svg)

![Order share by cuisine](docs/foodhub-cuisines.svg)

![Order counts by rating](docs/foodhub-ratings.svg)

![Order counts by order cost](docs/foodhub-cost.svg)

## My contribution

- **Original November 2022 work (`original` tag):** I wrote all analysis code, visualizations, written observations, conclusions, and recommendations in `FoodHub.ipynb`.
- **From the course:** The business context, dataset (`foodhub_order.csv`), notebook structure, and order of the 17 questions came from the UT Austin McCombs / Great Learning PGP-DSBA course. The course brief, data dictionary, grading point tags, full course question texts, and cohort group/batch identifiers were removed from this repository; short topic headings replace the original questions.
- **November 2026 clean-up (commits after `original`):** Isolated minimal runtime-compatibility fixes for `matplotlib==3.10.8` and `pandas==2.2.3`, replacement of two Cyrillic capital Es (`U+0421`) homoglyphs in chart labels with Latin `C`, removal of a commented-out Colab export cell, pinned `requirements.txt`, an optional synthetic sample CSV generator (`scripts/generate_sample_data.py`), documentation, and summary SVG charts. Analysis logic and original observations were not changed.

## Run it

The course dataset `foodhub_order.csv` is not distributed in this repository. To run the notebook locally:

1. Use Python 3.12 (tested on Windows 11 with CPython 3.12.16).
2. Create and activate a virtual environment, then install pinned dependencies:

   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Choose the input CSV (all `*.csv` files are ignored by `.gitignore`; do not commit them). By default the notebook reads `foodhub_order.csv` from the repository root, or any path set via `FOODHUB_DATA_PATH`:
   - **Option A (exact reproduction):** place your own copy of the course `foodhub_order.csv` in the repository root, or point `FOODHUB_DATA_PATH` to its location without copying it:

     ```bash
     # Windows PowerShell: $env:FOODHUB_DATA_PATH = "/path/to/foodhub_order.csv"
     # macOS/Linux: export FOODHUB_DATA_PATH="/path/to/foodhub_order.csv"
     ```

   - **Option B (code smoke run without course data):** generate a synthetic 1,600-row CSV with matching 9-column schema:

     ```bash
     python scripts/generate_sample_data.py --output foodhub_sample.csv
     # Windows PowerShell: $env:FOODHUB_DATA_PATH = "foodhub_sample.csv"
     # macOS/Linux: export FOODHUB_DATA_PATH="foodhub_sample.csv"
     ```

     Without `--output`, the script writes `foodhub_order.csv` and refuses to overwrite an existing file unless `--force` is passed. Synthetic runs verify that all cells and plots execute end-to-end, while the numbers and SVG charts reported in this README come from the original 2022 course dataset and will differ from synthetic output.

4. Execute `FoodHub.ipynb` in a clean Jupyter kernel without modifying the tracked notebook or leaving executed outputs in the repository:

   ```bash
   python -m nbconvert --to notebook --execute FoodHub.ipynb --output ../FoodHub.executed.ipynb
   ```

   Or open `FoodHub.ipynb` in Jupyter Notebook / JupyterLab with the `.venv` kernel.

## Checked in 2026

Tested on **November 29, 2026** (Windows 11, CPython 3.12.16, pinned versions in `requirements.txt`, local `foodhub_order.csv` with SHA-256 `f30d2358b4d02d93103974a40db3892a32ba71c0b46d2cf3add5848bf957bcc9`):

- **Original code reproduction (before 2026 fixes):** 32 non-empty code cells executed in a fresh Jupyter kernel (`--allow-errors`); 3 raised errors:
  - Code cell 13 and code cell 14: `TypeError: Axes.annotate() missing 1 required positional argument: 'text'` (`matplotlib==3.10.8`).
  - Code cell 31: `TypeError: category dtype does not support aggregation 'mean'` (`pandas==2.2.3`).
- **Fixed notebook on original CSV (strict mode, no `--allow-errors`):** `31/31` non-empty code cells executed with exit code `0` and `0` errors (10.2 s).
- **Verified outputs from the strict run on original CSV:**
  - Code cell 6 (`df.shape`): `There are 1898 rows and 9 columns present in the data.`
  - Code cell 11 (`df.groupby('rating').count()['order_id']`) and code cell 12 (`df['frating'].isnull().sum()`): `Not given 736` / `np.int64(736)`.
  - Code cell 31 (`df.groupby('day_of_the_week')["delivery_time"].mean()`): `Weekday 28.340037`, `Weekend 22.470022`.
- **Clean local clone check (`nbconvert --execute` on original CSV):** exit code `0`, `31/31` non-empty code cells, `0` errors, identical verified outputs.
- **Synthetic sample smoke run (`scripts/generate_sample_data.py`, 1,600 synthetic rows, `seed=2026`, strict mode):** `31/31` non-empty code cells executed with exit code `0` and `0` errors (13.3 s).
- **`FOODHUB_DATA_PATH` override check (strict mode from an empty working directory pointing to local original CSV):** `31/31` non-empty code cells executed with exit code `0` and `0` errors (7.5 s), matching all verified figures above.
- **Not checked:** Visual appearance and layout of the matplotlib/seaborn plots rendered inside the executed notebook were not visually inspected; only execution without errors and numerical summary outputs were verified.

## Limitations

- This is a descriptive exploratory analysis of a single sample of 1,898 orders; it shows where differences appear, not their causal drivers.
- `food_preparation_time` measures restaurant confirmation to courier pickup and may include courier wait time; `total_order_time` does not include the interval between customer submission and restaurant confirmation.
- Nearly 39% of orders have no rating, and all observed ratings are 3 stars or higher; rating comparisons can be affected by response bias.
- The course dataset `foodhub_order.csv` is excluded and must be provided locally to reproduce the execution.

## Project history

Original work completed on **November 27, 2022**. The `original` tag (`a9358a1`) contains my original November 2022 analysis code and observations, with saved outputs, execution counts, platform metadata, the course brief/data dictionary cell, grading point markers, full course question texts (replaced with short headings), cohort group/batch lines, and the course CSV removed. Later commits are the November 2026 clean-up and are listed individually in [CHANGELOG.md](CHANGELOG.md).

## License

The MIT License in [LICENSE](LICENSE) applies to my own code, written observations, and repository documentation (adopted November 27, 2026 for the DSBA project collection).

**Course-material caveat:** The full course question texts, cohort group, and batch identifiers were removed and replaced with short topic headings; the questions' subject matter, notebook structure, and order originate from the UT Austin McCombs / Great Learning course and are **not** covered by the MIT License. The course dataset `foodhub_order.csv` is omitted from this repository.
