# F75 Trial Interim Report

**Team:** Peace Njoku (team lead), Pavithra Sadasivam, Hasna Alghamdi, Aigerim Zhakshybaeva

## Project description

This report uses interim data from the first 6 months of a year-long randomized trial
comparing modified F75 vs. standard F75 therapeutic milk in children with severe acute
malnutrition. It describes baseline characteristics, correlations between clinical
variables, changes in MUAC and weight over time, and clinical outcomes by treatment arm.

## Data

- `data/f75_interim.csv` – raw trial data (do not edit)
- `data/f75_interim_clean.rds` – cleaned data, created by `code/00_clean_data.R`

## Project structure

| File | Owner | Output |
|---|---|---|
| `code/00_clean_data.R` | Peace | `data/f75_interim_clean.rds` |
| `code/01_table_one.R` | Pavithra | `output/table_one.rds` – baseline characteristics |
| `code/02_correlation_map.R` | Hasna | `output/phi_matrix.rds` – correlation heatmap |
| `code/03_MUAC_figure.R` | Aigerim | `output/muac.png` – MUAC and weight over time |
| `code/04_table_two.R` | Peace | `output/table_two.rds` – clinical outcomes |
| `config.yml` | Peace | Report customization settings |
| `Report.Rmd` | Peace | `Report.html` – final report |
| `Makefile` | Peace | Build rules |

## 1. Install packages

This project uses `renv` to record the exact package versions used to build the report.
After cloning the repository, run this in the terminal from the project folder:

```
make install
```

## 2. Build the report

```
make
```

This cleans the data, runs each script, and creates `Report.html`.

To delete all generated files and start fresh:

```
make clean
```

## 3. Customize the report

The report can be filtered by sex using `config.yml` and the `WHICH_CONFIG` environment variable:

| Setting | Report includes | Report title |
|---|---|---|
| `default` | All children | F75 Trial Interim Report (Default) |
| `female` | Female children only | F75 Trial Interim Report (Female) |
| `male` | Male children only | F75 Trial Interim Report (Male) |

To build a customized version, run `make clean` first, then set `WHICH_CONFIG`:

```
make clean
WHICH_CONFIG=female make
```

Every table and figure in the report is filtered to the chosen group.

## 4. Updating the data

To rebuild the report with new data, replace `data/f75_interim.csv` with the new file
(same name and same columns), then run:

```
make clean
make
```