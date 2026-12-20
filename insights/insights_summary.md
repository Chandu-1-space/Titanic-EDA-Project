# Titanic Dataset — EDA Insights Summary

## 1. Overall Survival Rate
Out of 891 passengers, 342 survived and 549 did not survive. The overall survival rate was 38.38%.

## 2. Gender and Survival
Female passengers had a survival rate of 74.20%, while male passengers had a survival rate of only 18.89%.

## 3. Passenger Class and Survival
First-class passengers had the highest survival rate of 62.96%, followed by second class at 47.28%. Third-class passengers had the lowest survival rate of 24.24%.

## 4. Age and Survival
Children had a survival rate of 57.97%, while senior passengers had the lowest rate at 22.73%.

## 5. Family Size and Survival
Passengers travelling in small families (2–4 members) had a survival rate of 57.88%. Passengers travelling alone had 30.35%, while large families (5 or more members) had 16.13%.

## 6. Fare Distribution and Outliers
The average ticket fare was 32.20, while the median was 14.45. IQR analysis identified 116 possible fare outliers, with the highest fare being 512.33.

## 7. Gender and Passenger Class
First-class females had the highest survival rate at 96.81%, while third-class males had the lowest survival rate at 13.54%.

## 8. Missing Values and Data Cleaning
The original dataset contained missing values in Age (177), Cabin (687), and Embarked (2). Missing Age values were filled using the median, Embarked values using the mode, and Cabin was removed due to its high percentage of missing values.

## Conclusion
The EDA revealed that survival outcomes were associated with gender, passenger class, age, and family size. Data cleaning, statistical analysis, and visualizations helped identify important patterns in the Titanic dataset.

*Note: These findings describe associations in the dataset and do not establish causation.*