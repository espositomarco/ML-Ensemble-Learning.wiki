## Environment

Python 3.6  
OS: ...  
PC specs: ...  

## Preprocessing

Compared to previous assignments the preprocessing of data sets for this assignment is kept simple. We concluded that a detailed exploratory analysis and minute preparation of selected data sets is not relevant to the task at hand and will not significantly influence our conclusions.  
  
Our approach is as follows: 
* We label encode all non-numeric features using the encoding functions found in Python's pandas library.
* Missing values (if any) are imputed using mode (categorical, ordinal) and mean (numeric) imputation. We considered using more advanced MICE, or KNN imputation strategies, but ultimately deemed these simple approaches sufficient.
* Data is normalized using the StandardScaler found in scikit library (z-score standardization)

## Results