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