# Replication Package: Carbon Risk and Capital Structure

This repository contains the replication materials for the empirical analysis of how the Paris Agreement affected the capital structure of Chinese listed firms.

## Contents

- **RawDataset.dta**  
  Raw firm-level dataset used in the study. Contains the variables required to construct leverage, treatment indicators, and control variables.

- **code.do**  
  Stata script that processes the raw dataset, generates analysis variables, and reproduces all difference-in-differences regressions and summary statistics.

## How to Run

1. Open `code.do` in Stata.
2. Update the working directory path if needed.
3. Ensure `RawDataset.dta` is located in the same directory or update the file path in the script.
4. Run the script to reproduce the processed data, tables, and regression outputs.

## Notes

- The dataset is provided as originally used (`RawDataset.dta`).  
- No external files are required beyond Stata’s built-in commands.  
- This repository is anonymised for peer review.
