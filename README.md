# Expense Analysis Calculator

A Python command-line application that collects monthly spending amounts by category, calculates the total, exports the results to CSV, and opens a bar chart for visualization.

## Features

- Prompts for spending in each predefined category
- Calculates the overall monthly total
- Exports results to `montlhy_spendings.csv`
- Generates a bar chart with Matplotlib

## Categories

- Shopping
- Withdrawals
- Travel
- Leisure
- Bills
- Subscriptions
- Transfers
- Other

## Requirements

- Python 3
- pandas
- matplotlib

## Installation

Create and activate a virtual environment, then install the dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas matplotlib
```

## Usage

Run the application from the project directory:

```bash
python3 main.py
```

Enter a numeric spending amount when prompted for each category. The program also creates `montlhy_spendings.csv` and displays a bar chart.

## Output

The CSV is written to:

```text
montlhy_spendings.csv
```

The chart uses the values collected during the current run.

## Notes

The current CSV and chart filenames contain `montlhy` in the source code (a misspelling of `monthly`). The project currently opens the chart window directly rather than exporting it to an image or PDF.
