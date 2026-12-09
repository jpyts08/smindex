# smindex

An R script for the **Scaled Mass Index (SMI)** of body condition (Peig & Green 2009).

## What SMI is

Body mass alone is a poor measure of condition because bigger animals are
heavier whatever their condition. Ratio indices (mass / length) and OLS
residual indices only partly remove that size effect. The Scaled Mass Index
standardises every individual to the same body length, using the allometric
relationship between mass and length estimated from the data:

```
SMI_i = M_i × (L0 / L_i) ^ bSMA
```

| Symbol | Meaning |
|---|---|
| `M_i` | mass of individual *i* |
| `L_i` | linear body measurement of individual *i* (e.g. body length) |
| `L0`  | reference length; here the mean `L` of the dataset |
| `bSMA` | slope of the standardised major axis (SMA) regression of `ln(M)` on `ln(L)` |

The result is the mass each individual would have if it were `L0` long, in
the same units as mass, so values can be compared directly across individuals
and populations.

## Installation

`smindex` is a single script, not a package. It needs
[`smatr`](https://cran.r-project.org/package=smatr), which it installs from
CRAN on first use if missing.

Source it straight from GitHub:

```r
source("https://raw.githubusercontent.com/jpyts08/smindex/main/calculate_smi.R")
```

or clone the repository and source the local copy:

```r
source("calculate_smi.R")
```

## Usage

```r
source("calculate_smi.R")

rats <- read.csv("my_rats.csv")   # needs a mass column and a length column

rats <- calculate_smi(
  rats,
  mass_col   = "weight",       # default "weight"
  length_col = "body_length",  # default "body_length"
  method     = "smatr"         # or "manual"
)

head(rats[, c("weight", "body_length", "SMI")])

smi_summary(rats)                      # overall summary
smi_summary(rats, group_col = "city")  # summary by group

attr(rats, "smi_parameters")           # bSMA, L0, method, n_valid
```

`calculate_smi()` returns the input data frame with three new columns:
`LnMass`, `LnBL` and `SMI`. Rows with a missing or non-positive mass or
length get `NA`. At least three valid rows are required.

### Estimating `bSMA`

- `method = "smatr"` (default, recommended) fits the SMA with `smatr::sma()`.
- `method = "manual"` uses `bOLS / r`, the OLS slope divided by Pearson's
  correlation, which gives the same SMA slope without `smatr`'s extras.

Peig & Green recommend estimating `bSMA` and `L0` from the whole population
you want to compare, and choosing the length measure most strongly correlated
with mass. Because `bSMA` and `L0` are estimated from whatever data you pass
in, SMI values are only comparable within one call: compute SMI once on the
pooled data rather than separately per group.

### Demo

`demo_smi()` runs both methods on 100 simulated rats and prints the results:

```r
source("calculate_smi.R")
demo_smi()
```

## Citation

If you use this code, please cite the method:

> Peig, J. & Green, A. J. (2009). New perspectives for estimating body
> condition from mass/length data: the scaled mass index as an alternative
> method. *Oikos*, 118(12), 1883–1891.
> https://doi.org/10.1111/j.1600-0706.2009.17643.x

To cite this software, see [`CITATION.cff`](CITATION.cff) (GitHub's
"Cite this repository" button reads it).

## License

[MIT](LICENSE) © Jeff Tsai
