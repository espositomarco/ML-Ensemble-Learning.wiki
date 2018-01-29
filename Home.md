## Environment

Python 3.6  
OS: ...  
PC specs: ...  

## Preprocessing

Compared to previous assignments, preprocessing of data sets for this assignment is kept fairly uniform and simple. We concluded that a detailed exploratory analysis and minute preparation of selected data sets is not relevant to the task at hand and will not significantly influence our conclusions.  
  
Our approach is as follows: 
1. Label-encode all non-numeric features.  
2. Impute missing values using mode (categorical, ordinal) and mean (numeric) imputation.
3. Normalize using z-score standardization.
4. If data set is large, pick 10.000 samples at random (stratified).
5. If data set is highly dimensional perform feature selection using [PCA | Trees | ?]

The label-encoding is done using encoding functions found in Pythons pandas library. For the imputation of missing values we considered using MICE or KNN imputation strategies, but ultimately deemed the simple mean/mode approaches sufficient. Some classifiers require data to be normalized to ensure good performance. We find this normalization step is important in order to level the field between classifiers in our ensemble. The reductions in number of samples and dimensions for large data sets are for purely practical reasons, to ensure reasonable execution times and allow us to test various algorithm and parameter combinations. We did not perform 1-n encoding of nominal variables, and even though it would preserve nominal characteristic of features, the additional dimensions would introduce further complexity and increase run times. 

## Results

The results include: mean accuracy, mean f1 score, and std. Number of runs: [5](?). 

EDIT HOWEVER YOU LIKE 

### Single Model Performance Per Dataset

### Single Model Performance Averaged

### Ensemble Performance Averaged (Many or all combinations of 3, 5 models)

### Top 3-5(?) Ensembles Performance Per Dataset 

### Ensemble (Weighted) Performance Averaged (Only model combinations from previous step)

### Ensemble (Weighted) Performance Per Dataset 




