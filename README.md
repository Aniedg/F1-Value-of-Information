# The value of information in Formula One pit-stop strategy

**Anirudh Daga** · Computer Engineering, National University of Singapore  
Independent research manuscript · 2 November 2026 · 21 pages

[Read the paper](paper/Anirudh-Daga-F1-Pit-Stop-Strategy.pdf) · [Reproduce the analysis](paper/REPRODUCIBILITY-V2.md) · [Inspect the results](results/)

Should a driver stay out for one more lap to learn how quickly the tyres are wearing? Waiting costs time. It can also reveal whether a slow lap was noise or the start of a steeper decline.

I used a finite-horizon Bayesian stopping model to put those two effects on the same scale. Both strategies update their beliefs after observing a lap. Only the adaptive strategy accounts for what it might learn **before** choosing whether to wait.

## What changed in simulation?

Across [2,187 simulated decision states](results/segmented-study.json), anticipating future observations changed the first decision **319 times (14.6%)**. In every disagreement, the adaptive strategy waited when the comparator would have stopped.

The estimated gain averaged **0.377 seconds** with equal weight per state. The median was zero. Learning mattered most when the two choices were already close and the next lap could distinguish tyre wear from underlying pace.

## What happened on historical data?

I replayed three held-out 2024 Grands Prix using only the observations available in each race prefix. The benchmark simply predicts that the next lap will take as long as the previous one.

| Grand Prix | Forecasts | Model MAE (s) | Last-lap MAE (s) | Decisions | Changed |
| --- | ---: | ---: | ---: | ---: | ---: |
| Great Britain | 542 | 1.423 | 1.119 | 134 | 0 |
| Hungary | 1,056 | 0.560 | 0.412 | 199 | 10 |
| Belgium | 575 | 0.445 | 0.314 | 193 | 1 |

Lower mean absolute error (MAE) is better. The last-lap benchmark won at all three events. Only **11 of 526** initial recommendations changed, and the results were sensitive to assumptions about pace and pit loss. The replay cannot establish how much time a driver would have saved with an alternative strategy.

[Historical predictions and decisions](results/historical-decisions.json) · [Numerical checks](results/history-policy-audit.json) · [Synthetic recovery study](results/recovery-study.json)

## Run the checks

Use Python 3.13 in a fresh virtual environment. From the repository root on macOS or Linux, run

```sh
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-research.txt -r paper/requirements-publication.txt
PYTHONPATH=src python -m unittest discover -s tests
python paper/verify_v2.py
```

The checks use archived results. Rebuilding the historical inputs separately requires external timing data. Vendor revisions can change those inputs.

## Manuscript versions

The [November PDF](paper/Anirudh-Daga-F1-Pit-Stop-Strategy.pdf) is the current reading copy. Its LaTeX source was not supplied with the revision. The [September manuscript](paper/manuscript-v2.md), [PDF](output/pdf/value-of-information-f1-paper-v2.pdf) and [Word file](output/docx/value-of-information-f1-paper-v2.docx) document the earlier v2 build. The [guide](paper/REPRODUCIBILITY-V2.md) explains which files the scripts regenerate and how to verify the November copy.
