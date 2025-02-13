 A statistical procedure to convert a set of observations of possibly _correlated variables_ into a set of linearly _uncorrelated variables_

# Definitions
- Variance: Describes the spread between a feature from its mean value
- Co-Variance: Measure of joint variability of two random variables
- Eigen values: Indicates variance in a particular direction
- Eigen vectors: Finds the largest variance that exists in the dataset

# Steps for PCA
1. Clean the data (Handle missing values)
2. Outlier Treatment
3. Standardization of data (Feature Scaling)
4. Calculate **Co-Variance Matrix**
5. Calculate eigen values and eigen vectors form the above co-variance matrix
6. Sort the eigen vectors in descending order
7. Calculate new principal components
8. Select the first few principal components

# Notes
- If numerical apply feature scaling
- Cannot do combining on non numerical easily