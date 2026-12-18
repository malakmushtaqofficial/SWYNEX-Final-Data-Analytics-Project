# US College Costs and Graduate Pay: A Complete Data Analytics Case Study
**SWYNEX Technologies Internship | Task 4: Final Data Analytics Project**

![Overview](images/case_study_overview.png)

This project takes raw public data about US colleges through the full analytics process: **problem, data, cleaning, analysis, dashboard, and business recommendations**.

| Stage | Where | Original task repo |
|---|---|---|
| Cleaning | `notebooks/01_data_cleaning.ipynb` | [SWYNEX-Data-Cleaning-Preparation](https://github.com/malakmushtaqofficial/SWYNEX-Data-Cleaning-Preparation) |
| Analysis | `notebooks/02_exploratory_analysis.ipynb` | [SWYNEX-Exploratory-Data-Analysis](https://github.com/malakmushtaqofficial/SWYNEX-Exploratory-Data-Analysis) |
| Dashboard | `dashboard/index.html` | [SWYNEX-Interactive-Dashboard](https://github.com/malakmushtaqofficial/SWYNEX-Interactive-Dashboard) ([live](https://malakmushtaqofficial.github.io/SWYNEX-Interactive-Dashboard/)) |

---

## 1. Problem statement
*Scenario: a student-advisory service wants evidence-based guidance for families choosing a US college.*

Families usually compare colleges by the advertised tuition. This project asks four questions:
1. How much does college really cost, and how do public, private and for-profit colleges differ?
2. Where (state, 2-year vs 4-year) is it cheaper or costlier?
3. Does a more expensive college lead to higher graduate pay?
4. How reliable is the data behind these answers?

## 2. Dataset information
Two public tables from TidyTuesday (2020-03-10), republished from the US Department of Education and Payscale.

| Table | Rows | Columns | Content |
|---|---|---|---|
| `tuition_cost_raw.csv` | 2,973 | 10 | Tuition, room & board, college type, degree length, state |
| `salary_potential_raw.csv` | 935 | 7 | Early/mid-career pay, STEM share, "makes the world better" share |

**Final dataset:** `us_colleges_cleaned.csv`, 2,973 colleges x 17 columns. 795 colleges have salary data. Pay figures are self-reported.

## 3. Cleaning process
| Problem | Fix |
|---|---|
| `state` missing in 52 rows | Recovered from `state_code` (52 to 0 missing) |
| `room_and_board` missing in 1,094 rows | Kept missing on purpose: mostly 2-year commuter colleges with no housing cost. Added a `has_housing_cost` flag |
| 1 exact duplicate in the salary table | Removed |
| Glued or double-space college names (e.g. `...DallasSystem`) | Fixed (2 names) |
| States written `New-York` (167 rows) vs `New York` | Standardised, otherwise the merge silently loses rows |
| `degree_length` stored as text ("2 Year") | Converted to numeric `degree_years` |
| `type`, `state` stored as text | Converted to category |
| `rank` was a rank inside each state | Renamed `state_rank` |
| Merging two tables | Joined on **normalised name + state** with `validate="one_to_one"`; 795 matched, 139 salary rows unmatched (campus naming differs) and **not** force-matched |

![Cleaning result](images/median_tuition_by_type.png)

## 4. Analysis
Tuition is right-skewed: the mean in-state tuition is $16,491 but the median is only $10,099. The histogram has two humps (a cheap public group and an expensive private group), and the IQR rule finds **no outliers**, so the spread comes from two different groups, not from errors.

![Tuition distribution](images/01_tuition_distribution.png)

| # | Insight | Key number |
|---|---|---|
| 1 | Private colleges cost far more than public ones | 5.7x (median $29,500 vs about $5,135) |
| 2 | Only public colleges charge out-of-state students more | about 2.2x |
| 3 | A private 2-year college costs more than a public 4-year one | $15,974 vs $8,938 |
| 4 | The same kind of college (public 4-year) costs 2x or more in some states | $6,178 (New Mexico) to $14,212 (New Hampshire) |
| 5 | Housing is over half of the total cost at public colleges | 54% (private: 25%) |
| 6 | Higher tuition goes with higher graduate pay | r = 0.63, about +$7,700 pay per +$10,000 |
| 7 | STEM share explains pay as well as tuition does | r = 0.63; median pay $82,400 to $112,650 |
| 8 | Meaningful-work colleges pay less; pay growth is uniform | r = -0.31; mid-career about 1.8x early-career |

![Tuition by type](images/02_tuition_by_type.png)
![Tuition vs pay](images/07_tuition_vs_pay.png)
![States](images/05_states_public_4year.png)

More charts are in `images/` and in `notebooks/02_exploratory_analysis.ipynb`.

**Anomaly:** Lassen Community College reports room & board of only **$30** (next lowest: $536). Likely a data-entry error; kept and flagged because it cannot be verified.

## 5. Dashboard
An interactive dashboard (HTML + Chart.js) with **5 KPIs, 5 charts and 3 filters** (college type, degree length, state). Every number updates together.

**Live:** https://malakmushtaqofficial.github.io/SWYNEX-Interactive-Dashboard/  (a copy is in `dashboard/index.html`; open it in any browser)

![Dashboard](images/dashboard_full.png)

With the filter set to "Public":

![Dashboard filtered](images/dashboard_public_filter.png)

## 6. Key business insights and recommendations
1. **Compare total cost, not tuition.** At public colleges housing (median $9,264) is larger than tuition, so a "cheap" public college is not a cheap year if the student lives on campus. Advise families to compare *total yearly cost*.
2. **Treat out-of-state students differently.** Public colleges charge them about 2.2x, while private and for-profit colleges charge everyone the same. For out-of-state applicants the public price advantage shrinks.
3. **Compare states like with like.** Rank states within the same college type (for example public 4-year). Ranking all colleges mostly shows each state's mix of community and private colleges.
4. **Consider the 2-year route carefully.** A public 2-year college ($4,110) is the cheapest option. A private 2-year ($15,974) costs almost twice a public 4-year ($8,938).
5. **Do not sell tuition as a pay predictor.** Tuition and pay are correlated (0.63), but so are STEM share and pay (0.63). Advise on the major and field first, and use price only as one input.

## 7. Limitations and next steps
- Salary data covers 795 colleges, has **no for-profit colleges** and is 99.5% 4-year colleges, so pay findings apply to 4-year public and private colleges.
- Correlation is not causation: student background and major mix are not in the data.
- Tuition is the advertised price. Financial aid and net price would change the picture.
- Next steps: add net price and aid data, add acceptance and graduation rates, and compare several years to see cost trends.

## Repository structure
```
SWYNEX-Final-Data-Analytics-Project/
├── README.md
├── data/
│   ├── tuition_cost_raw.csv
│   ├── salary_potential_raw.csv
│   └── us_colleges_cleaned.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_exploratory_analysis.ipynb
├── dashboard/
│   └── index.html
└── images/ (charts and dashboard screenshots)
```

## How to run
```bash
pip install pandas numpy matplotlib jupyter
cd notebooks
jupyter notebook
```
Run `01_data_cleaning.ipynb` first (it creates the cleaned file), then `02_exploratory_analysis.ipynb`.

## Tools
Python, Pandas, NumPy, Matplotlib, Jupyter Notebook, HTML, JavaScript, Chart.js
