Only when outliers are treated as noise

# Challenges
> 1. Defining a representative normal region
> 2. Bounding between normal and outliers is often not precise
> 3. Local outliers are hard to find which makes the generalization hard

# Treating Outliers
## Trimming
> It excludes the outliers values from the analysis. Data becomes thin when most outliers are present.
## Capping
> Above a particular value or below a particular value, all values will be considered outliers.
## Discretization (binning)
> Create groups of values such that outliers belong to groups.

# Detecting outliers (with the help of visualization)
## If the data is distributed normally:
> Use empirical relations of Normal distribution
> Data points that fall below μ-3σ or above μ+3σ are outliers

## For Skewed distributions:
> Use inter quartile range proximity rule
> Data will be selected based on percentiles
> Choose only 75% of the data

## For other distributions:
> Use a combination!