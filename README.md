# ML Final Presentation

Partial replication of Table 1 from [Bond Risk Premiums with Machine Learning](https://doi.org/10.1093/rfs/hhaa062). The first target is the 10-year Treasury bond excess return forecast.

## Setup

Open the project folder in VS Code. Run these commands in its terminal to set up Python on macOS.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Download `LW_monthly.xlsx` from the [Liu–Wu yield data page](https://sites.google.com/view/jingcynthiawu/yield-data) and place it in `data/raw/`. The raw workbook is stored locally. Each group member can get it from the same source.

Write the data preparation in `prepare_data.py`. Start by loading the workbook and checking the date and maturity columns. Run the script from the project folder with `.venv/bin/python prepare_data.py`.

The downloaded workbook has maturity headers on Excel row 9. Dates are in `YYYYMM` and yields are annualized, continuously compounded percentage points.
