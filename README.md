# QS World University Rankings 2024: Data Analysis & Visualization

An exploratory data analysis of the **2024 QS World University Rankings** (about 1,500 institutions, 29 columns) using Python. The project cleans a messy real-world dataset, summarizes it statistically, and visualizes which countries and institutional traits are linked to a high Overall Score.

Group project for a Data Analytics & Visualization with Python training, by **Karabo Keabotsa** and **Amogelang Maforaga**.

## Repository contents

| Path | What it is |
|------|------------|
| `notebooks/QS_Rankings_Analysis.ipynb` | Full analysis: loading, cleaning, statistics and charts |
| `presentation/QS_2024_Rankings_Analysis_Presentation.pptx` | Slide deck that presents the findings |
| `images/` | Charts exported from the notebook |
| `data/` | Place the raw CSV here (not included, see below) |
| `requirements.txt` | Python packages needed to run the notebook |

## Data cleaning

The raw QS file has several real-world problems that the notebook fixes:

- A byte-order-mark artifact (`ï»¿`) in the first column name
- A second header row embedded in the data
- Tied ranks marked with `=` (e.g. `33=`) and banded ranks (e.g. `601-610`), converted to numbers
- `SIZE`, `FOCUS` and `STATUS` stored as letter codes, decoded to readable labels
- `Overall SCORE` given as `-` for institutions ranked below about 600, since QS only publishes a composite score for the top tier. These rows are dropped for score-based analysis.

## Key findings

- **Volume is not quality.** The US and UK have by far the most ranked universities, but among countries with at least 3 scored universities, **Hong Kong SAR (67.3), Singapore (56.3), Switzerland (52.2), the Netherlands (51.6) and Sweden (51.1)** have the highest average Overall Score.
- **Academic Reputation drives the ranking.** It correlates with Overall Score at **r = 0.91**, more strongly than Employer Reputation or Employment Outcomes.
- **Size matters.** Large and Extra Large universities tend to have higher average Overall Scores than smaller ones, although the ranges overlap.
- **The top 10** are MIT, Cambridge, Oxford, Harvard, Stanford, Imperial College London, ETH Zurich, NUS Singapore, UCL and UC Berkeley.
- **Caveat:** QS only assigns a composite score to roughly the top 600 institutions, so score-based results describe that top tier, not all ranked universities.

## Charts

| | |
|---|---|
| ![Top countries by number of universities](images/chart1_top_countries.png) | ![Top countries by average score](images/top_countries_by_avg_score.png) |
| ![Score by university size](images/chart2_score_by_size.png) | ![Academic reputation vs overall score](images/chart3_reputation_vs_overall.png) |
| ![Correlation heatmap](images/chart4_correlation_heatmap.png) | ![Top 10 universities](images/chart5_top10_universities.png) |

## How to run

1. Download the **2024 QS World University Rankings** CSV from Kaggle and save it in `data/` as
   `2024 QS World University Rankings 1.1 (For qs.com).csv`.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook from the `notebooks/` folder and run all cells:
   ```bash
   jupyter notebook notebooks/QS_Rankings_Analysis.ipynb
   ```

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter.

## Data source

QS World University Rankings 2024, published by QS Quacquarelli Symonds and obtained via Kaggle. The data belongs to its owners and is used here for educational purposes only.
