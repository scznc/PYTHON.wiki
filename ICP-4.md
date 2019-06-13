# 1. find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

## The code use for the given is
### import pandas as pd
### train_df = pd.read_csv('./train.csv')
### test_df = pd.read_csv('./test.csv')
### combine = [train_df, test_df]
### train_df[["Sex", "Survived"]].groupby(['Sex'], as_index=False).mean().sort_values(by='Survived', ascending=False)
### print(train_df[["Sex", "Survived"]].groupby(['Sex'], as_index=False).mean().sort_values(by='Survived', ascending=False))


## Explanation of code is that

### 1. we imported libraries
### 2.we are creating data frames as train_df,test_df using train.scv and test.csv respectively
### 3.first we selected the two columns sex and survived where sex is an feature and survived is the target
### 4.we are forming two groups male and female using the command "groupby" and we are getting the output of survived for each category
### 5.we got the output as the below screenshot
![output](https://github.com/scznc/PYTHON/blob/master/ICP%204/documentation/output%20of%20icp%204.3.png)

## Conclusion: The correlation of sex and the survived is very useful in this use case as this feature helps in finding how many are survived based on their sex easily using a single command from a large data. And we got the output that more females survived than the males in this use case.
