## Covid-19 Trend Analysis & Time-Series Forecasting

An interactive analysis of Covid-19 trends with a Dash dashboard and a simple time-series modeling workflow. Built and maintained by Sujal Bajaj.

Repository: `https://github.com/Sujalbajaj376/Covid-Trend-Analysis`

### Key Features
- Interactive Dash app to explore trends (Confirmed, Deaths, Recovered) by state/country
- Clean data processing pipeline and ready-to-run notebook
- Scikit-learn baseline (SVR) demonstration for forecasting

### Project Structure
```
├── Covid-19_Dashboard.py         # Dash app entrypoint
├── Covid-19_Trend_Analysis.ipynb # Notebook: cleaning, EDA, modeling
├── Covid19 Final Data.csv        # Prepared dataset used by the dashboard
├── covid_19_india.csv            # Raw data
├── covid_vaccine_statewise.csv   # Raw data
├── StatewiseTestingDetails.csv   # Raw data
├── requirements.txt
├── .gitignore
├── LICENSE
├── CONTRIBUTING.md
└── CODE_OF_CONDUCT.md
```

### Quickstart
1) Create and activate a virtual environment (recommended)
2) Install dependencies
3) Run the dashboard

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python Covid-19_Dashboard.py
```

The app will start a local server and print the URL in your terminal.

### Requirements
Dependencies are pinned in `requirements.txt`:
- pandas==1.3.4
- numpy==1.20.3
- matplotlib==3.4.3
- plotly==5.9.0
- seaborn==0.11.0
- dash==2.0.0
- scikit-learn==1.0.2
- ipywidgets>=7.6 (for notebooks)
- jupyter>=1.0 (for notebooks)

### Data Notes
- The dashboard now looks for `data/Covid19 Final Data.csv` first, and falls back to the project root if not found.
- Keep large raw files in `data/` (already gitignored) and commit only small samples if needed.

### Screenshots
Place screenshots in `docs/images/` and they will auto-render here. Example links:

![Dashboard Overview](docs/images/dashboard-1.png)
![State Trend Example](docs/images/dashboard-2.png)

### Results (EDA & Forecasting)
- Observed clear pandemic waves with surges followed by recoveries; states peak at different times.
- Confirmed and recovered trends are strongly correlated; deaths lag peaks by days/weeks.
- Mobility/testing changes align with case spikes (see `StatewiseTestingDetails.csv`).

Model snapshot (illustrative; see notebook for exact run details):

| Model | Target | Validation Window | MAE | MAPE |
|------|--------|-------------------|-----|------|
| Naive last-value | Confirmed | last 14 days | – | – |
| SVR (RBF) | Confirmed | last 14 days | – | – |

Note: Metrics vary by state/country and evaluation window. Re-run the notebook to reproduce numbers.

### How to Contribute
See `CONTRIBUTING.md`. Please be respectful and follow the `CODE_OF_CONDUCT.md`.

### License
MIT © Sujal Bajaj
