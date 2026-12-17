# Economics Indicator Dashboard

An interactive Streamlit dashboard for exploring macroeconomic indicators across countries and years. The application visualizes GDP, inflation, unemployment, and interest-rate trends using interactive Plotly charts.

## Preview

The repository includes dashboard screenshots in [Economics_Dashboard](./Economics_Dashboard/).

## Features

- Filter the dataset by country and year range.
- Select economic indicators to compare.
- Display latest-period KPI summaries for the selected countries.
- Explore country-level time-series trends with interactive line charts.
- Compare average indicator profiles with a radar chart.
- Use a dark Plotly theme for interactive exploration.

## Technology

- **Python** — application logic
- **Streamlit** — interactive dashboard interface
- **Pandas** — tabular data loading and filtering
- **Plotly Express / Graph Objects** — interactive visualizations

## Repository structure

```text
Economics-Dashboard/
├── Economics_Dashboard/
│   ├── app.py
│   ├── dataSet.csv
│   └── screenshots/
└── README.md
```

The screenshots directory currently contains the project's dashboard images.

## Run locally

Python 3.10+ is recommended.

```bash
git clone https://github.com/biswajitpatgiri41-rgb/Economics-Dashboard.git
cd Economics-Dashboard
python -m venv .venv
```

Activate the environment, then install the application dependencies:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install streamlit pandas plotly
streamlit run Economics_Dashboard/app.py
```

**macOS / Linux**
```bash
source .venv/bin/activate
python -m pip install streamlit pandas plotly
streamlit run Economics_Dashboard/app.py
```

The app expects the dataset at `Economics_Dashboard/dataSet.csv`. Keep the CSV column names compatible with the application: `Country`, `Year`, `GDP`, `Inflation`, `Unemployment`, and `Interest_Rate`.

## Interpretation notes

The dashboard displays descriptive summaries and visual comparisons. It does not establish causal relationships between economic indicators. Check the source, units, definitions, and coverage of any dataset before drawing conclusions.

## Roadmap

- Add data-source citations and dataset metadata.
- Add missing-value and data-quality reporting.
- Improve handling of empty country/indicator selections.
- Add automated tests for data loading and transformations.
- Add deployment instructions and a hosted demo.

## Contributing

Issues and pull requests are welcome. Please describe the change, provide steps to reproduce bugs, and include screenshots for UI changes.

## License

No license is currently declared. All rights remain with the repository owner unless a license is added.
