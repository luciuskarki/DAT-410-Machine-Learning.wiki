A technique used to transform the values of features in a dataset to a similar scale or fixed range.
> It guarantees that all features are on a comparable scale <br>
> Ensures that each feature is given the same consideration

# Techniques:
## Absolute Maximum Scaling
Scales each feature by dividing it by its absolute maximum value, ensuring all values fall within the range [-1,1]

<img width="400" alt="image" src="https://github.com/user-attachments/assets/5fe9f24e-6734-48e6-82e8-8ed86f1c47b1" />
> Used for when the dataset has both positive and negative values and absolute maximum scaling suffices for the application <br>
### Advantages
- Simple and intuitive
- Handles both positive and negative values
### Disadvantages
- Sensitive to outliers

## Min-Max Scaling
Scales features to a fixed range, typically [0,1], by shifting and rescaling the data

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b4148e2a-8b6e-42a3-9d40-1b16b384c2fb" />
> Used for when the range of data values needs to be preserved but normalized
### Advantages
- Simple and intuitive
- Preserves relationships between values
### Disadvantages
- Sensitive to outliers, as extreme values distort the scaling

## Standardization
Scales features to have a mean of 0 and a standard deviation of 1, making them unit-less

<img width="400" alt="image" src="https://github.com/user-attachments/assets/5ce612d9-14d3-4f11-a6df-eb14b2f314e4" />
> Used when features follow a normal distribution or algorithms assume Gaussian data
### Advamtages
- Handles outliers better than min-max scaling
- Essential for PCA, k-means, and SVM
### Disadvantages
- Less intuitive range compared to min-max scaling

## Normalization
Scales feature to make the norm (magnitude) of each feature vector equal to 1

<img width="400" alt="image" src="https://github.com/user-attachments/assets/57e9d217-4bf8-4adc-841b-6e499c5e83ba" />
> Used for text mining and image processing, where the magnitude of feature vectors varies significantly
### Advantages
- Ensures all vectors have the same magnitude
- Maintains relative distances between points
### Disadvantages
- Not suitable for datasets with zero centered features

L1 = Manhattan
L2 = Euclidean