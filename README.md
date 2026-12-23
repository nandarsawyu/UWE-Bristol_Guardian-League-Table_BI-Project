# UWE Bristol in the Guardian League Table, 2011–2022

A business intelligence project that uses twelve years of Guardian University Guide data to show how UWE Bristol's position has changed, where it beats its competitors, and what it should protect next.

*Tools:* Python (pandas, Matplotlib, Seaborn, SciPy, scikit-learn), Power BI (Power Query, DAX), Excel

![UWE rank by year against the shortlist average](images/uwe_rank_trend.png)

## Key findings

- *UWE climbed 58 places in five years*, from 79th in 2016 to 21st in 2021. It then fell to 36th in 2022.
- *It still ranks first in its shortlist of ten*, but Cardiff, Coventry, Plymouth and Northumbria are all within five places.
- *Student satisfaction is its main strength.* UWE beats all nine shortlist competitors on course and teaching satisfaction.
- *Continuation is the clearest weakness.* UWE is 1.3 points below the shortlist average, and the gap has widened every year since 2019.
- *The 2022 fall was widespread.* 23 of the 33 UWE subjects with data in both years dropped.

## Business questions

| Stakeholder | Question |
|---|---|
| University Leadership | Has our position improved, and is it stable? |
| Admissions and Marketing | Where do we beat our peers, and who is catching up? |
| Teaching Quality | Which parts of the student experience are slipping? |

## Recommendations

| Action | Owner | Proposed target |
|---|---|---|
| Run a short mid-module check on every course | Teaching Quality | Return to the sector top 10 for course satisfaction (21st in 2022) |
| Focus support on courses with the weakest continuation | University Leadership | Close the 1.3-point gap to the shortlist average |
| Lead marketing with course and teaching satisfaction, and review rivals each year | Admissions and Marketing | Stay first in the shortlist |

## Repository structure

text
.
├── README.md
├── images/                                   Charts used in this README
├── notebooks/
│   └── Guardian_EDA.ipynb                    Cleaning and exploratory analysis
├── powerbi/
│   └── Guardian League Table/
│       ├── Guardian League Table.pbip        Open this file in Power BI Desktop
│       ├── Guardian League Table.Report/     Six report pages
│       └── Guardian League Table.SemanticModel/   Data model, Power Query and 42 DAX measures
├── excel/
│   └── Guardian League Table Solution.xlsx   Metrics, dashboard and findings
└── presentation/
    └── UWE in the Guardian League Table.pdf  Stakeholder slides


## Data

The source workbook has one row per university per year, plus subject-level data and a list of competitors.

| Sheet | Rows | Contents |
|---|---|---|
| Institution Level Data | 1,435 | Rank, Guardian Score and nine metrics, 2011–2022 |
| Subject Level Data | 31,574 | The same measures by subject, 2012–2022 |
| Competitor Institutions | 18 | UWE, 9 shortlist and 8 longlist universities |

The figures come from the [Guardian University Guide](https://www.theguardian.com/education/universityguide) and belong to their original publisher.

### Data issues found

| Issue | How it was handled |
|---|---|
| Number columns contained blank text | Converted to missing values |
| Entry tariff changed scale in 2018 | Never compared across 2017 and 2018 |
| Continuation is empty for 2011–2018 | Used from 2019 only |
| 2022 career figures repeat the 2021 figures for every university | No change in careers is claimed for 2022 |
| Scores move for the whole sector each year | Rank and percentiles used for trends, not raw score |
| 109 exact duplicate rows in the subject data | Removed |

## Method

1. *Clean* the data and join each university to its competitor group.
2. *Explore* missing values, distributions, sector trends, correlations, rank stability and similar universities in Python.
3. *Measure* rank change, improvement, volatility, gap to shortlist and efficiency in DAX.
4. *Challenge* each metric. The efficiency measure was kept out of the findings because it mostly rewards low spending (correlation with spend score: -0.91).
5. *Report* the results in Power BI and a stakeholder presentation.

![UWE minus the shortlist average on eight measures](images/gap_to_shortlist.png)

## How to run it

### Python notebook

bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn openpyxl jupyter
jupyter notebook notebooks/Guardian_EDA.ipynb


In the setup cell, set FILE to the location of the source workbook, then run all cells. In Google Colab, upload the workbook first.

### Power BI

1. Download the whole powerbi/Guardian League Table folder.
2. Open Guardian League Table.pbip in a recent version of Power BI Desktop.
3. Click *Refresh*. The data is stored in the project, so there is no file path to set.

## Limitations

- The data shows *what* changed, not *why*. Explaining the fall in satisfaction needs student comments and course records.
- Correlation is not cause. The Guardian Score is built from measures like the ones analysed here.
- Spend is a score out of 10, not an amount in pounds.
- The 2022 guide is the latest year in the data, so the results do not describe UWE's current position.

## About this project

This began as a Business Intelligence group assessment at the University of the West of England (UWE Bristol). The original files were lost, so this version was rebuilt in December 2026 with help from an AI assistant (Claude).

- *Author of this version:* Saw Nandar
