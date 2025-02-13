# Feature Selection
> It is a method of reducing input variables to the model by using only relevant data.

## Techniques
### 1. Fillers
> Selection is based on statistical relationships
> > Numerical = Pearson Correlation
> > Categorical = chi-squared test

### 2. Wrapper (most often)
> Selection is based on machine learning algorithm results
> 1. Forward selection: start with all features, then subtract
> 2. Backward selection: start with one feature, then add

### 3. Embedded
> Get accurate features

# Outlier Treatment
> Only when outliers are treated as noise

## Challenges
> 1. Defining a representative normal region
> 2. Bounding between normal and outliers is often not precise
> 3. Local outliers are hard to find which makes the generalization hard

## Treating Outliers
### Trimming
> It excludes the outliers values from the analysis. Data becomes thin when most outliers are present.
### Capping
> Above a particular value or below a particular value, all values will be considered outliers.
### Discretization (binning)
> Create groups of values such that outliers belong to groups.

## Detecting outliers (with the help of visualization)
### If the data is distributed normally:
> Use empirical relations of Normal distribution
> Data points that fall below μ-3σ or above μ+3σ are outliers

### For Skewed distributions:
> Use inter quartile range proximity rule
> Data will be selected based on percentiles