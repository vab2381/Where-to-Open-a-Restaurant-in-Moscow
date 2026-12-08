# Moscow Restaurant Market Analysis

[Русская версия](README_RU.md) · [Russian notebook](moscow_restaurant_market_analysis_RU.ipynb) · [English notebook](moscow_restaurant_market_analysis_EN.ipynb)

## Business objective

The study compares Moscow districts by venue mix, chain presence, and price level. Results are broken down by district and venue format to identify segments for more detailed location analysis.

## Analytical question

The analysis compares venue formats and districts by outlet counts, chain affiliation, and prices. Price measures are calculated separately for venues with a known nonzero average check.

## Data and evaluation design

The directory is a summer 2022 snapshot. The venue directory covers category, district, name, address, opening hours, seating, rating, and chain status. The **4,058-row** pricing table is joined by venue ID. Incomplete coverage of pricing and seating affects comparisons because the overall directory and cleaned price subset can describe different groups.

## Analyses performed

1. **Format and geography.** Compare venue categories by district, chain shares, and seating distributions. Repeated brand names can represent separate outlets of the same chain.
2. **Ratings.** Compare rating distributions and use PhiK for feature associations. The leading relationships with price band and district are still weak, at about **0.22** and **0.20** respectively.
3. **Pricing.** Check missing and zero bills and compare district means and medians. Rare high values affect the mean, so the median complements it.

## Findings

The join preserves **8,406 venues**. Cafés account for approximately **28%**, restaurants **24%**, and coffee shops **17%**. Around **62%** of venues are independent. The pricing comparison uses **3,148 records** after reviewing missing and zero amounts.

| District | Mean bill in the price subset |
| --- | ---: |
| Central | ≈ RUB 1,190 |
| Western | ≈ RUB 1,050 |
| Northern | ≈ RUB 930 |
| North-Eastern | ≈ RUB 720 |
| South-Eastern | ≈ RUB 650 |

The median in the Central district is approximately **RUB 1,000**. The gap from the mean shows why the price distribution is more informative than a single average for a typical venue.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Average bill by Moscow district](results.png)

## Interpretation

The analysis helps shortlist districts and formats for fieldwork. A location decision also needs foot traffic, rent, and local competition. The original venue records are excluded.

**Tools.** pandas, Matplotlib, seaborn, and PhiK.

## Project materials

[Russian notebook](moscow_restaurant_market_analysis_RU.ipynb) · [English notebook](moscow_restaurant_market_analysis_EN.ipynb)
