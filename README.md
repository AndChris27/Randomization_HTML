# Randomization_HTML

A single web page that assigns samples to plates, chips and positions for Illumina BeadChip experiments (for example, EPICv2), to reduce the risk of batch effects.

## How to use

1. Download `Randomization.html` and open it in your browser. There is nothing to install, but you need an internet connection, because the page loads three libraries (SheetJS, Chart.js and JSZip).
2. Load a spreadsheet (`.xlsx`, `.xls` or `.csv`) with one row per sample, or generate fictitious data to try it.
3. Choose the BeadChip, the sample ID column, the pairing column (optional) and the variables to balance.
4. Run the allocation and export the layout to Excel.

Your spreadsheet is read in your own browser. The page does not upload it.

## How it works

- **Plates:** samples are split at random between 96-well plates. The page tries many splits and keeps the most balanced one.
- **Chips and positions:** inside each plate, the page tries many random layouts and keeps the one with the lowest imbalance score.
- **Linked samples:** samples with the same value in the pairing column always stay on the same chip. If they do not fit, the page shows an error.
- **Numeric variables:** variables with many values, such as age, are balanced in quartiles.
- **Missing values:** they are balanced as a separate category.

## Reproducibility

The same file, in the same row order, with the same settings and the same seed gives the same layout. The exported file has a `Run_Info` sheet with the seed and the settings. Keep it with your experiment records.

## Limits

- The page searches at random, so the result is a good layout, not necessarily the best possible one.
- More variables make balancing harder. Choose the ones that matter most for your analysis.
- Always check the balance tables and charts before you go to the bench.
