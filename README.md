# Forecasting Monthly International Visitor Arrivals to South Korea

Course project for AI-2 Projects 2026, Department of Artificial Intelligence, Mansoura University.

Authors: Mohamed Ahmed Mohamed Fathy Hamed, Mohamed Ibrahim El-Sherbiny.

## Research question

Can a machine learning model forecast next month's international visitor arrivals to South Korea more accurately than the simplest rule, which repeats the current month's count? The study answers that for every nationality category in the dataset, one month ahead, and it keeps the simple rule in the comparison as a baseline.

## Dataset

`Enter_korea_by_age.csv`, from the **South Korea Visitors** dataset published on Kaggle by `bappekim`:

https://www.kaggle.com/datasets/bappekim/south-korea-visitors

- License: CC BY-SA 4.0. The figures come from the Korea Tourism Organization (KTO), which publishes the underlying visitor statistics; the Kaggle uploader rebuilt them into this analysis-ready file.
- 960 rows and 11 columns: `date`, `nation`, `visitor`, `growth`, `share`, `age0-20`, `age21-30`, `age31-40`, `age41-50`, `age51-60`, `age61`.
- 60 nationality categories, monthly, January 2019 to April 2020 (16 months).
- No missing values and no duplicate rows.

The CSV is not included here. Download it from the Kaggle link above and use it under the same CC BY-SA 4.0 terms. If you reuse the data or build on this work, credit the dataset and KTO as the source, and share anything you derive under the same license.

## Method

Each nationality category is sorted by date and given a one-month lag (`Previous_Month_Visitors`) and a one-month lead (`Next_Month_Visitors`, plus `Next_Month_Date`). The lead columns are the target, so the first month of each category has nothing behind it and the last month has nothing ahead of it. That drops 120 rows and leaves 840 modelling rows with 14 predictors. Month and year come from the row date, and month is also encoded as a cycle with sine and cosine.

The split follows the calendar, not chance: rows whose target month falls before 1 January 2020 train the models (600 rows), and rows with targets from January to April 2020 test them (240 rows). Nothing is shuffled.

Three forecasters are compared:

- Persistence baseline: next month equals this month's count.
- Linear Regression, on scaled numeric features and one-hot nationality.
- Random Forest, 300 trees, maximum depth 10, minimum 3 samples per leaf, `random_state = 42`.

Accuracy is measured with MAE, RMSE and R² on the 240 test rows.

## Result

| Model | MAE (visitors) | RMSE (visitors) | R² |
| --- | --- | --- | --- |
| Persistence baseline | 6,303.85 | 29,705.17 | 0.3925 |
| Random Forest | 13,362.29 | 37,711.31 | 0.0210 |
| Linear Regression | 19,196.93 | 63,733.35 | -1.7963 |

The baseline wins on all three metrics. Its MAE is about 52.8% lower than the Random Forest MAE and 67.2% lower than the Linear Regression MAE. On this dataset and this test period, neither trained model beats repeating the last count. The test months are the first four of 2020, when COVID-19 shut down international travel, and training stopped before the collapse, so the result describes a period with a large shock in it. The paper discusses that limit and the others in Sections 6 and 7.

## How to reproduce

1. Download `Enter_korea_by_age.csv` from the Kaggle link above.
2. Open `Tourism_ML_Project.ipynb` in Google Colab or Jupyter.
3. Put the CSV where the first cell expects it. In Colab that means uploading it to `/content/Enter_korea_by_age.csv`; in Jupyter, change `file_path` in the first cell to the file's location.
4. Run all cells in order. `RANDOM_STATE = 42` is set in the first cell and every model uses it, so the numbers in Table 3 of the paper and in the result table above come back unchanged.
5. The last cell mounts Google Drive and is not needed for the analysis. Skip it or let it fail outside Colab; the results are complete before it.

The notebook also writes `Model_Comparison.csv` and `Tourism_Predictions.csv` if you want the per-country predictions.

## Files

- `Tourism_ML_Project.ipynb`: the notebook, with its stored outputs, that produces every number in the paper.
- `Korea_Visitor_Arrivals_Forecasting.pdf`: the paper. A Word version is in `Korea_Visitor_Arrivals_Forecasting.docx`.
- `Korea_Visitor_Arrivals_Research_Proposal.pdf`: the research proposal.
- `Korea_Visitor_Arrivals_Presentation.pdf`: the ten-slide project presentation. A PowerPoint version is in `Korea_Visitor_Arrivals_Presentation.pptx`.
