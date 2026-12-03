---
layout: default
title: KUAN CHI KIT
---

## About me

I am a CISC7204 student interested in how tourism data can help explain transport and hotel activity. I use Python to compare indicators over time and communicate what the evidence supports.

## Technical skills

- Python, NumPy and SciPy for exploratory analysis and statistical testing
- Data validation and alignment of monthly series
- Pearson correlation, least-squares regression and partial correlation
- Interpreting data visualizations and documenting reproducible workflows

## Visitor arrivals, hotel occupancy, and bus ridership in Macao

**Status:** Completed · CISC7204 Class E, Team 01

**Research question.** How did visitor arrivals, hotel occupancy and bus trips move together over 36 months, and did the hotel–bus relationship persist after accounting for arrivals?

**My contribution.** I led the hotel occupancy module and the relationship analysis. I also served as team reporter and quality reviewer.

The team aligned official tourism, hotel and transport statistics by month. We compared Pearson correlations and then tested whether hotel occupancy and bus trips still moved together after removing their separate linear relationships with visitor arrivals.

[![Pearson correlations across six monthly indicators. Arrivals and occupancy have r = 0.913, while occupancy and bus trips have r = 0.741 before adjustment.](images/monthly-correlations.png)](images/monthly-correlations.png)

*Team 01 final report, Figure 3. The matrix shows unadjusted monthly correlations from January 2023 to December 2025. Select the image to view it at full size.*

### Findings

Hotel occupancy was strongly associated with monthly visitor arrivals (`r = 0.913`). The correlation between occupancy and bus trips fell from `0.741` to `0.179` after accounting for arrivals (nominal `p = 0.303`). These data provided insufficient evidence for a remaining linear association.

October averaged more arrivals than July (3.12 million versus 3.08 million), while hotel occupancy averaged 86.8% in October and 89.9% in July. That difference of 3.1 percentage points shows why arrivals alone can give an incomplete picture of hotel demand.

### Limitation

Monthly citywide aggregates can share trends and seasonal patterns. Bus counts also combine residents and visitors. These data cannot show how individual visitors travel or establish a causal relationship.

[View the analysis code, data sources and reproduction steps](https://github.com/Kuanchikit-Ray/data-science-project).
