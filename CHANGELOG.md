# Changes

## Original (November 2022), tag `original` (`a9358a1`)

The original November 2022 course notebook (`FoodHub.ipynb`, source: `tyurin.me`, SHA-256 `96fb4c9fdcb3f44e098e0d2b82f5a7c76b4a0fb862cb4c72c0c439eafd704f91`). Removed when preparing the repository, without changing any code cell:

- Course dataset `foodhub_order.csv`: omitted due to course data redistribution restrictions (also ignored via `.gitignore`).
- Saved cell outputs and execution counts: cleared so no rows from the course dataset are stored in the repository.
- Cell-level metadata (`id`, `colab`, `outputId`, `scrolled`) and notebook-level Colab/VS Code metadata: removed.
- Cell 2 (0-based index, `### Context`): removed course assignment brief and data dictionary.
- Course grading markers (`**Marks: 60**` and 17 `[N mark(s)]` tags in markdown headings): removed.
- Full course question texts (Questions 1–17): removed and replaced with short topic headings (the questions' subject matter, structure, and order come from the course and are not covered by the MIT License).
- Cohort group and batch lines (`Group:` and `Batch:`) in the student header cell: removed.

Verification against source `FoodHub.ipynb`: all 33 code cells (32 non-empty, 1 trailing empty cell) are identical to the source notebook.

## 2026

| Commit | Kind | What was wrong | What changed | How it was checked |
| --- | --- | --- | --- | --- |
| `40743e9` | `build` | No dependency list for reproducing the notebook on Python 3.12 | Added `requirements.txt` pinned to tested Windows 11 / CPython 3.12.16 versions; notebook code unchanged | `pip check` clean (`No broken requirements found.`) |
| `a622c8c` | `fix` | `Axes.annotate(s=...)` raised `TypeError` in 2 plotting cells (code cells 13 and 14) under `matplotlib==3.10.8` | Replaced 4 occurrences of `.annotate(s=` with `.annotate(text=` | Reproduced `TypeError` on `original`; passed strict Jupyter run (`31/31`, 0 errors) |
| `f7ac922` | `fix` | `df.groupby('day_of_the_week').mean()["delivery_time"]` raised `TypeError: category dtype does not support aggregation 'mean'` in code cell 31 under `pandas==2.2.3` | Selected `"delivery_time"` before `.mean()`: `df.groupby('day_of_the_week')["delivery_time"].mean()` | Reproduced `TypeError` on `original`; passed strict Jupyter run and produced Weekday `28.340037` / Weekend `22.470022` |
| `4534911` | `fix` | Two chart labels in code cell 13 used Cyrillic capital Es (`U+0421`) instead of Latin `C` in `Cuisine` | Replaced both `U+0421` characters with Latin `C` | Verified diff (`+2/-2`) and `gate.py --stage release` (0 Cyrillic warnings) |
| `7af7b42` | `fix` | Commented-out Colab `#jupyter nbconvert --to html /content/project_1_at.ipynb` export cell remained at the end | Removed the commented-out Colab export cell | Verified valid JSON and strict Jupyter run (`31/31` non-empty code cells, 0 errors) |
| `4987451` | `docs` | Repository lacked documentation, changelog, summary charts, and license file | Added `README.md`, `CHANGELOG.md`, `LICENSE` (MIT with course-text caveat in README), and four summary SVGs in `docs/` | Checked against repository standard, clean local clone (`nbconvert --execute`, 31/31, 0 errors), and `gate.py --stage release` |
| `4c0940b` | `build` | Visitors without the omitted course CSV could not execute `FoodHub.ipynb` end-to-end | Added stdlib-only `scripts/generate_sample_data.py` (1,600 synthetic rows, matching 9-column schema, overwrite guard); notebook code unchanged | Strict Jupyter run on generated synthetic CSV: `31/31` non-empty code cells, `0` errors (13.3 s) |
| `77c4a73` | `docs` | README and CHANGELOG did not document the synthetic sample generator | Documented `scripts/generate_sample_data.py` and synthetic smoke run in `README.md` and `CHANGELOG.md`, keeping original 2022 figures clearly separated | `gate.py --stage release` (0 errors, 0 warnings) |
| `534b470` | `build` | Input CSV path was hard-coded to `'foodhub_order.csv'` in the working directory | Read `DATA_PATH = os.environ.get('FOODHUB_DATA_PATH', 'foodhub_order.csv')` before `pd.read_csv(DATA_PATH)` | Strict Jupyter run from an empty working directory via `FOODHUB_DATA_PATH`: `31/31` non-empty code cells, `0` errors (7.5 s) |
| `259133c` | `docs` | README and CHANGELOG did not document `FOODHUB_DATA_PATH` | Documented `FOODHUB_DATA_PATH` usage and verification in `README.md` and `CHANGELOG.md` | `gate.py --stage release` (0 errors, 0 warnings) |
| `c7b9658` | `build` | Sample generator was CLI-only and defaulted to `foodhub_order.csv` | Exposed `generate_csv()` helper and changed default output filename to `foodhub_sample.csv` | Imported and called directly by `FoodHub.ipynb` in clean-clone run |
| `dc2a1dc` | `build` | Environment variable `FOODHUB_DATA_PATH` was inconvenient for interactive Jupyter / VS Code runs | Replaced env-var lookup with `DATA_PATH = None` in the data-loading cell: auto-uses `foodhub_order.csv` if present, otherwise auto-generates `foodhub_sample.csv`, or uses any explicit path assigned to `DATA_PATH` | Verified both clean-clone scenarios in strict Jupyter mode: no-CSV clone auto-generated `foodhub_sample.csv` (`31/31`, 0 errors, 7.3 s); original-CSV clone auto-selected `foodhub_order.csv` (`31/31`, 0 errors, 7.1 s) |
| `docs` commit | `docs` | README and CHANGELOG still referenced `FOODHUB_DATA_PATH` | Updated `README.md` and `CHANGELOG.md` to document zero-setup `DATA_PATH` auto-detection and verification results | `gate.py --stage release` (0 errors, 0 warnings) |

## Left as written

- Descriptive analysis of a single sample of 1,898 orders; does not establish causality or match comparable weekday/weekend orders.
- The `food_preparation_time` field records restaurant confirmation to courier pickup and can include courier wait time; its sum with `delivery_time` does not measure time from original customer submission.
- The notebook structure and order of the 17 questions come from the course (not covered by the MIT License); full course question texts, grading markers, the course brief/data dictionary, and cohort group/batch lines were removed and replaced with short topic headings.
- Minor spelling typos in original November 2022 markdown observations (such as `coefficents`, `cousines`, `outluer`, `Averege`) were left as originally written.
- One empty trailing code cell at the end of `FoodHub.ipynb` was left as written.
