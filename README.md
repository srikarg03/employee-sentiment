# Employee sentiment analysis

## Setup
Use Python 3.12. Create a virtual environment with `python3 -m venv .venv`, activate it with `source .venv/bin/activate`, then run `python -m pip install -r requirements.txt`. Place the original CSV alongside the notebook as `test.csv` or `test(in).csv`. Open the notebook in VS Code, select the virtual environment as its kernel, and run all cells.

## Outputs
The notebook reports dataset quality, sentiment distribution, monthly top and bottom three, first rolling threshold dates, and held-out model metrics. It exports charts under `visualization/`. Employee codes correspond to normalized senders sorted alphabetically. Use the original assessment data privately. No API key is needed.

The monthly score resets by calendar month. The threshold uses 30 calendar dates across month boundaries. Review the separate report for methodology and evaluation notes.

## Run summary

See the executed notebook and report for the monthly top and bottom three, threshold list and evaluation results.

The supplied CSV has 2,191 rows. The analysis retained 2,161 messages from 10 coded senders. Positive was the largest class with 1,152 messages (53.3%). Eight coded senders reached the rolling threshold. The regression achieved a held-out MAE of 1.231 versus 2.310 for the training-mean baseline.
