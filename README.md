# Probability Sampling for Phone Interviews in COVID-19 Times

The sampling design behind WFP Nepal's remote household surveys during the COVID-19 period, when in-person enumeration was not possible.

Phone surveys have no household frame to draw from, only a space of possible phone numbers. This code generates a random digit dial frame: it takes the valid operator and zone prefixes in use in Nepal, enumerates the possible number space behind each prefix, and draws stratified random samples sized to the precision required for each reporting domain. The output is a call list that field teams can work through directly.

The main trade-off is coverage against effort. Random digit dialling reaches numbers that no contact list holds, but a large share of generated numbers will be unassigned or unreachable, so the sample has to be drawn well above the target. Stratum sample sizes come from a separate size table rather than being hardcoded, so the design can be re-run when precision requirements change.

The related question of whether phone owners differ systematically from non-owners on food security outcomes is examined in [mvam_phones](https://github.com/MoctarAboubacar/mvam_phones).

## Methods

Random digit dial frame construction, stratified random sampling, sample size allocation by reporting domain.

## Files

| File | Purpose |
|---|---|
| `phone numbers generator.R` | Builds the number space from prefixes and draws the stratified sample |
| `index.html` | Rendered write-up of the design ([view](https://moctaraboubacar.github.io/Covid_sampling/)) |

## Data

Two small input tables are required, neither of which is redistributed here. Place them in `data/`:

| File | Description |
|---|---|
| `Phone numbers first digits.csv` | Valid operator and zone prefixes, with zone identifiers |
| `sample size by type.csv` | Target sample size per stratum |

Generated call lists are written to `output/`.

## Reproducing

Paths resolve from the repository root through the `here` package.

```r
install.packages(c("tidyverse", "xlsx", "openxlsx", "here"))

source("phone numbers generator.R")
```

## License

MIT — see [LICENSE](LICENSE).
