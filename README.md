# esm_206_a4
# California Spiny Lobster Size & Abundance: MPA vs. Non-MPA Sites (2012–2018)

Statistical analysis of California Spiny Lobster (*Panulirus interruptus*) abundance and size along the Santa Barbara Channel, comparing sites inside Marine Protected Areas (Naples, Isla Vista) with sites outside them (Arroyo Quemado, Mohawk, Carpinteria).

## Data
SBC LTER diver surveys, 2012–2018 ([Reed 2019, EDI](https://doi.org/10.6073/pasta/a593a675d644fdefb736750b291579a0)).

## Methods
- **Data wrangling:** cleaned and expanded count data to individual observations (`tidyverse`, `janitor`, `tidyr::uncount`)
- **Exploratory analysis:** annual abundance by site, and size distributions for 2012 vs. 2018 (`ggplot2`)
- **Hypothesis testing:** two-sample, two-sided t-tests (α = 0.05) comparing mean lobster size across MPA status and years
- **Effect size:** Cohen's d (`effsize`) to assess how meaningful the significant differences are
- **Reporting:** reproducible R Markdown report with formatted summary tables (`knitr`, `kableExtra`)

## Key Findings
- Lobster abundance increased at MPA sites over time, while non-MPA sites stayed consistently low.
- Mean lobster size at MPA sites rose 10.2 mm from 2012 to 2018 (significant, large effect, d = 0.87).
- Non-MPA mean size fell 1.3 mm over the same period (not significant, small effect).
- MPA lobsters were significantly larger than non-MPA lobsters in both 2012 and 2018.

## Tools
R, R Markdown, tidyverse, ggplot2, effsize, kableExtra

## Authors
Derek Nguyen & Bobby Miyashiro — ESM 206 (Statistics & Data Analysis), Bren School, UCSB, 2019
