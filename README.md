# Titanic Survival Prediction

This project is my solution to the Kaggle competition [Titanic – Machine Learning from Disaster](https://www.kaggle.com/c/titanic).

## Data

The competition provides passenger records from the Titanic:

- `train.csv`: 891 passengers, with features such as sex, age, ticket class, fare and number of family members aboard, plus whether each passenger survived.
- `test.csv`: 418 passengers with the same features but without the survival outcome.

The data files are not included in this repository. They can be downloaded from the [competition page](https://www.kaggle.com/c/titanic/data).

## Prediction

The notebook analyses the training data and predicts whether each passenger in the test set survived. The output is a CSV file with two columns, `PassengerId` and `Survived` (1 = survived, 0 = did not survive), one row for each of the 418 test passengers. 
Submission files are submitted to Kaggle, which scores the predictions by accuracy.

## Submissions

| File | Method |
| --- | --- |
| `submission_1.csv` | Rule-based baseline by sex: all female passengers are predicted to survive and all male passengers not to survive, based on the much higher survival rate of women in the training data (74% vs 19%). |
