# Part 2 - RFM Segmentation & Retention Strategy

This is the Part 2 submission for the D2C customer churn capstone. It builds an RFM-based segmentation of all 2,400 customers, layers in 4 non-RFM behavioural signals, assigns customers to one of 7 named segments, and produces a retention strategy for each.

The snapshot date is 30 September 2025.

## What is in this repo

```
part2-rfm/
  README.md                       this file
  requirements.txt                pip dependencies
  rfm_segmentation.ipynb          main analysis notebook
  segments.csv                    output: customer_id, segment_name, key features
  retention_strategy.md           per-segment retention plan + budget split
  manual_review_cases.md          13 ambiguous customer cases for hand review
  data/                           the 7 raw csv files
  charts/                         generated charts (also embedded in the notebook)
  outputs/                        supporting csvs from the analysis
```

## Running the notebook

```
pip install -r requirements.txt
jupyter notebook rfm_segmentation.ipynb
```

Then run all cells from the top. The files 'segmets.csv' and 'charfts/' directory will be generated upon code execution. 

## What the notebook produces

The notebook has 9 sections:

1. Setup and imports
2. Load all 7 source CSVs
3. Build RFM features from raw orders (and compare with the pre-built snapshot)
4. RFM quintile scoring (R, F, M each on a 1-5 scale)
5. Correlation analysis to pick the 4 strongest non-RFM signals
6. Segment assignment rules using 7 different segments
7. Segment validation - churn rate, RFM averages, signal averages per segment
8. Six charts covering segment size, churn, RFM averages, non-RFM signals, RFM heatmaps, and revenue at risk
9. Manual review candidates - 13 ambiguous cases pulled out for the retention team

## Key findings

- Churn rate across segments ranges from 8.9% (champions) to 87.1% (dormant)
- The "at-risk customers" segment holds the highest expected revenue at risk (about 371,000 rupees)
- 4 non-RFM signals chosen by correlation strength: web activity, category diversity, discount usage, loyalty tier
- The CRM's existing manual priority bucket (high/medium/low) was used as a sanity check, not as input to segment assignment

## Notes

- The notebook uses `rfm_modeling_snapshot.csv` as the feature table (this file is provided and is safe to use - all features are pre-snapshot). Raw orders are also processed once to verify reproducibility.
- The `loyalty_tier` column has 1,386 nulls (57.8% of customers). These are not missing values - they represent customers who never enrolled in the loyalty programme. They are filled with the label "Not Enrolled" before analysis.
- No post-snapshot data is used as a feature. The `churn_next_60d` label is referenced only for validation and correlation discovery, not for segment assignment.

## Dependencies

Python 3.9 or newer. See `requirements.txt` for the full list. The main libraries are pandas, numpy, matplotlib and seaborn.
