## INTRO-TO-DS
## 19AI403 ASSIGNMENT-LAB INTRODUCTION
## NAME :Revanth kumar.B
## Register Number : 212224240023
## DEPT : AIML
## Requirements :
Python 3.x Pandas library

## Data :
The data used for this assignment is from bank_train.csv, which includes various columns related to client information and their interactions with the bank.

## CODE :
Activity 1 This section covers the tasks in Activity 1, which involve selecting specific columns and filtering rows based on certain conditions from a DataFrame.

## Task 1: Select the 'name' and 'score' columns from a given DataFrame

import pandas as pd
import numpy as np

# Sample DataFrame
exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily', 'Michael', 'Matthew', 'Laura', 'Kevin', 'Jonas'],
    'score': [12.5, 9, 16.5, np.nan, 9, 20, 14.5, np.nan, 8, 19],
    'attempts': [1, 3, 4, 3, 5, 3, 6, 1, 7, 1]
}
df_exam = pd.DataFrame(exam_data)
# Selecting 'name' and 'score' columns
name_score_df = df_exam[['name', 'score']]
print(name_score_df)


## Output:
![image](https://github.com/user-attachments/assets/f4c1229b-52ea-4cfb-a5f9-45e38b89212a)

Task 2: Select the rows where the 'attempts' column is greater than 3

attempts_gt_3 = df_exam[df_exam['attempts'] > 3]
print(attempts_gt_3)

## Output:
![image](https://github.com/user-attachments/assets/d9645ddd-1fcc-43d8-ad42-0da327434aa9)

Task 3: Index rows and columns based on specific conditions Given DataFrame:


data = {
    'name': ['Alice', 'Bob', 'Charlie', 'Dave'],
    'age': [25, 35, 40, 28],
    'gender': ['F', 'M', 'M', 'M'],
    'salary': [50000, 70000, 60000, 80000]
}
df = pd.DataFrame(data)
a. Select rows where age is greater than 30:
age_gt_30 = df[df['age'] > 30]
print(age_gt_30)

## Output:
![image](https://github.com/user-attachments/assets/dcbbf28e-769d-403d-bb3d-e3d399f04f72)

b. Select rows where name contains 'e':

name_contains_e = df[df['name'].str.contains('e')]
print(name_contains_e)

## Output:
i![image](https://github.com/user-attachments/assets/9de880ee-d6a5-48f2-9d26-3d733fef9dfa)


c. Select rows where gender is 'M' and salary is greater than 65000:

male_high_salary = df[(df['gender'] == 'M') & (df['salary'] > 65000)]
print(male_high_salary)

## Output:
![image](https://github.com/user-attachments/assets/4eac5116-25a8-4593-a153-a41589430c36)


d. Select columns 'name' and 'age':

name_age_df = df[['name', 'age']]
print(name_age_df)
 
## Output:
![image](https://github.com/user-attachments/assets/9f28e55d-75da-43e1-89a4-8948fb599d97)


## Activity 2
This section covers the tasks in Activity 2, which involve filtering and selecting specific rows and columns from the bank_train.csv dataset.

## Task a
Condition: Select the rows where clients with primary education have subscribed to a deposit.

primary_education_subscribed = df_bank.loc[(df_bank['education'] == 'primary') & (df_bank['deposit'] == 'yes')]
print(primary_education_subscribed)

## Output:
![image](https://github.com/user-attachments/assets/55bf435d-5f91-447e-a6f5-ef4d26d3853b)


## Task b
Condition: Select the rows where clients have not subscribed to a deposit.

not_subscribed = df_bank.loc[df_bank['deposit'] == 'no']
print(not_subscribed)

## Output:
![image](https://github.com/user-attachments/assets/77ae21b4-522e-4f1a-a48e-9c5e63eddfb8)


## Task c
Condition: Select the rows where clients who have subscribed to a deposit either have a housing or a personal loan.

subscribed_with_loans = df_bank.loc[(df_bank['deposit'] == 'yes') & ((df_bank['housing'] == 'yes') | (df_bank['loan'] == 'yes'))]
print(subscribed_with_loans)

## Output:
![image](https://github.com/user-attachments/assets/4ae3a09e-ab32-4798-9667-a92f838d15a9)


## Task d
Condition: Select the rows where clients with secondary education who have not subscribed to a deposit.

secondary_not_subscribed = df_bank.loc[(df_bank['education'] == 'secondary') & (df_bank['deposit'] == 'no')]
print(secondary_not_subscribed)

## Output:

![image](https://github.com/user-attachments/assets/6b0d7d23-9689-449c-8341-f4951517f071)

## Task e
Condition: select coloumns ‘education’ and ‘balance’ where age is less than or equal to 30.

young = df_bank.loc[df_bank['age'] <= 30, ['education', 'balance']]
print(young_clients)

## Output:
![image](https://github.com/user-attachments/assets/a49448b6-555a-4786-a916-f56e128fe904)


## Task f
Condition: Select the rows where unemployed clients have not subscribed to a deposit.

unemployed_not_subscribed = df_bank.loc[(df_bank['job'] == 'unemployed') & (df_bank['deposit'] == 'no')]
print(unemployed_not_subscribed)

## Output:
![image](https://github.com/user-attachments/assets/5512011b-78b7-400d-a9e4-e58b057c81d9)
![image](https://github.com/user-attachments/assets/bfc43178-2467-4fe6-9a31-ba08dcf479b7)
![image](https://github.com/user-attachments/assets/1f4fdff7-24fb-4cdc-ad5d-0b4b7cea2bee)
![image](https://github.com/user-attachments/assets/f534cd38-36df-4f92-84a9-c2f4d7a8bc4e)


## Task g
Condition: Select columns 'name' and 'salary' where age is less than or equal to 30. (Note: Adjust 'name' and 'salary' to the actual column names.)

young_clients = df_bank.loc[df_bank['age'] <= 30, ['job', 'balance']]
print(young_clients)

## Output:
![image](https://github.com/user-attachments/assets/d22385c0-0e8b-4d18-8e45-4982fe05a65e)


## Result:
The results above demonstrate how to filter and select data using Pandas' loc method based on specific conditions. This can be useful in analyzing marketing data and understanding client behavior.
