# Automated-Data-Cleaning-Validation-System
Automated Data Cleaning and Validation System using Python

An automated tool built with Python that detects and fixes common data quality problems (missing values, duplicates, inconsistent formats, outliers) and produces a clean, analysis-ready file with a cleaning report.

> Built as an OJT internship project.

## Features

- Load data from CSV, Excel, and JSON files
- Data profiling: column types, missing values, duplicates, summary statistics
- Handle missing values (drop, fill with mean/median/mode, or flag)
- Remove duplicate rows
- Standardize formats (whitespace, letter case, dates, numbers)
- Detect and treat outliers (IQR / Z-score)
- Configurable cleaning pipeline
- Before/after cleaning report and exportable cleaned file

## Tech Stack

- Python 3.x
- pandas, NumPy
- Streamlit (interface)
- pytest (testing)

## Project Structure

```
Automated-Data-Cleaning-Validation-System/
├── src/            # Source code
├── data/
│   ├── raw/        # Original messy datasets
│   └── cleaned/    # Cleaned output
├── tests/          # Unit tests
├── docs/           # Project plan and sprint notes
├── requirements.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/jadhavdivyaa/Automated-Data-Cleaning-Validation-System.git
cd Automated-Data-Cleaning-Validation-System
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## How It Works

Upload → Profile → Clean → Report → Export

## Sprint Progress

| Sprint | Focus | Status |
|--------|-------|--------|
| 1 | Planning and setup | Done |
| 2 | Data ingestion | Not started |
| 3 | Data profiling | Not started |
| 4 | Missing values | Not started |
| 5 | Duplicates and formatting | Not started |
| 6 | Outlier handling | Not started |
| 7 | Type and error fixes | Not started |
| 8 | Automation pipeline | Not started |
| 9 | Interface | Not started |
| 10 | Reports and export | Not started |
| 11 | Testing and bug fixes | Not started |
| 12 | Final project | Not started |

## Author

- **Name:** Divya Jadhav
