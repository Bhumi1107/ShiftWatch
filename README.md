# ShiftWatch

**A local-first numerical data distribution monitoring studio for ML workflows.**

Compare a baseline CSV with a current CSV and inspect how their numeric features have changed. This is an educational prototype, not a production monitoring system.

## Try it

Download the repository and open `index.html` in a modern browser. The fictional sample loads immediately. Upload both CSV files and choose **Compare datasets**, select a feature, and export an aggregate JSON report.

A Python standard-library CLI is also available:

```sh
python shiftwatch.py --demo
python shiftwatch.py baseline.csv current.csv --column score
```

## Current functionality

- Browser-only CSV processing with no external libraries or server requests.
- Comparison of shared numerical columns, means, missing rates and empirical KS distances.
- Feature-specific cumulative distribution plots and schema mismatch summaries.
- JSON export of aggregate statistics, excluding individual rows and distribution points.

The browser accepts at most 2 MB per file, 10,000 data rows and 100 columns. Nonnumeric, empty or out-of-range columns are skipped. Upload both files to avoid unintentionally comparing against the built-in sample.

## Method and limitations

The two-sample empirical Kolmogorov–Smirnov distance is the maximum absolute difference between empirical cumulative distribution functions. It ranges from 0 to 1. It is descriptive here: no statistical significance test, calibrated alert threshold, trained model, or evidence of model degradation is provided. Numeric inference is heuristic. Aggregate reports may still contain sensitive column names and statistics; avoid confidential data.

For the fictional sample's score column, baseline mean is 30, current mean is 50, KS distance is 0.40 and current missing rate is 1/6. Twelve focused JavaScript logic checks passed during initial development. Eight additional simulated-interface checks verified the comparison table, custom-file isolation, readiness and reset behavior. Real-browser end-to-end verification and persistent automated tests remain future work.

## Project structure

- `index.html`: browser dashboard and JavaScript numerical analysis.
- `shiftwatch.py`: original single-column Python CLI.

## Hosting

To publish the static dashboard using GitHub Pages, open **Settings → Pages → Deploy from a branch**, choose **main** and **/(root)**, then save. The expected URL is https://bhumi1107.github.io/ShiftWatch/ after deployment succeeds. Live deployment has not been verified.

## Next milestones

Persistent regression tests, browser usability checks, configurable schema policies, and documented comparison with the Python implementation.
