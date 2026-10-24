# DS 3000 Group Project: Does Your Major Pay Off?

Chase Yang and Abhir Naik

We use the U.S. Department of Education's College Scorecard to compare bachelor's majors on early-career earnings, how much those earnings grow, how much debt graduates carry, and the return on investment that results.

## Files

| Path | Contents |
|---|---|
| `DS3000_Project_Phase2.ipynb` | Phase II proof of concept: data pipeline, visualizations, model evaluation functions, ethics |
| `data/scorecard_programs_clean.csv` | Final cleaned dataset, one row per bachelor's program per school (written by the notebook; added after the full data pull) |

## Running the notebook

1. Get a free API key at https://api.data.gov/signup/
2. Copy `.env.example` to `.env` and paste your key in (`.env` is ignored by Git, so the key never gets committed)
3. Run the notebook from this folder. The first run downloads about 20 pages from the API and caches them in `data/raw/`, so later runs don't call the API again.

If you only need the data, load `data/scorecard_programs_clean.csv` directly.

Requires Python 3 with `pandas`, `numpy`, `matplotlib`, `requests`, and `scikit-learn`.
