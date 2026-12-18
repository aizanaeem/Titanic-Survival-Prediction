# Titanic-Survival-Prediction

Predicting whether a Titanic passenger survived from their class, sex, age, family aboard, fare and port of embarkation, and choosing the classifier with the **lowest test error**.

This was a team project for **EAS 508: Statistical Learning** at the **University at Buffalo** (Fall 2026). This repository contains the Titanic part of the project.

---

## Data

The Titanic passenger dataset (Kaggle): **891 passengers**, of whom 549 died and 342 survived (a 38.4% survival rate).

| Variable | Meaning |
|---|---|
| `Survived` | **Target:** 0 = died, 1 = survived |
| `Pclass` | Ticket class (1st, 2nd, 3rd) |
| `Sex` | Female / male |
| `Age` | Age in years |
| `SibSp` | Number of siblings / spouses aboard |
| `Parch` | Number of parents / children aboard |
| `Fare` | Ticket fare |
| `Embarked` | Port: C = Cherbourg, Q = Queenstown, S = Southampton |

**Cleaning**
- Dropped `PassengerId`, `Name`, `Ticket` (identifiers / free text) and `Cabin` (77% blank).
- Filled 177 missing ages with the median age (28).
- Filled 2 missing ports with the most common port (S).
- Converted `Survived`, `Pclass`, `Sex` and `Embarked` to factors.

---

## Exploration

![Survival by sex and class](survival_by_sex_class.png)

- **Sex** shows the clearest difference: 74% of women survived vs. 19% of men ("women and children first").
- **Class** matters too: 63% of 1st-class, 47% of 2nd-class and 24% of 3rd-class passengers survived.
- **Age alone** is a weak predictor, but it helps in combination with sex (young boys had better odds).

---

## Approach

Four classification methods were compared, each scored by **10-fold cross-validation using the same folds**, so every method was tested on exactly the same passengers:

1. **Logistic regression** (threshold 0.5)
2. **Classification tree**, pruned to 6 leaves with `cv.tree()`
3. **Random forest** (500 trees, `mtry = 2`)
4. **Support vector machine** (radial kernel), with cost and gamma tuned over a 16-combination grid using `tune()`

The baseline, predicting that everyone died, has an error of **0.384**. A useful model has to beat it.

![Pruned classification tree](pruned_tree.png)

---

## Results

| Rank | Method | Tuning | CV error | Accuracy |
|---|---|---|---|---|
| **1** | **Random forest** | 500 trees, mtry = 2 | **0.159** | **84.1%** |
| 2 | SVM (radial kernel) | cost = 10, gamma = 0.1 | 0.180 | 82.0% |
| 3 | Classification tree (pruned) | 6 leaves | 0.181 | 81.9% |
| 4 | Logistic regression | threshold 0.5 | 0.201 | 79.9% |
| | Baseline (everyone died) | | 0.384 | 61.6% |

![Comparison of methods](method_comparison.png)

---

## Key findings

- **The random forest had the lowest error (0.159, 84.1% accuracy).** Averaging 500 decorrelated trees keeps the flexibility of trees, which capture interactions like sex × class, while reducing their variance. Its out-of-bag error (16.6%) agrees closely with the CV estimate.
- **The SVM and the pruned tree performed about equally** (0.180 and 0.181). The 6-leaf tree is the easiest model to explain to a non-technical audience.
- **Logistic regression had the highest error (0.201)** because its boundary is linear without interactions, but it is the most interpretable: holding other factors fixed, a man's odds of survival were about **15 times lower** than a woman's.
- **All methods agree on what drove survival:** sex is by far the most important predictor, followed by passenger class, fare and age.
- **Every method found survivors harder to predict than passengers who died**, since survivors are the smaller class and some (like adult men who reached a lifeboat) look like typical non-survivors.

![Random forest variable importance](rf_importance.png)

---

## Files

| File | Contents |
|---|---|
| `titanic_survival.Rmd` | Full R Markdown code: cleaning, exploration, CV, all 4 methods |
| `titanic_code_output.pdf` | The knitted code with all outputs |
| `Titanic_Report.pdf` | Written report with analysis and conclusions |
| `Titanic-Dataset.csv` | The dataset (from Kaggle) |
| `*.png` | Figures used in the report |

## How to run

1. Download or clone this repository. The dataset is already included, in the same folder as the code.
2. Install the packages once:
   ```r
   install.packages(c("tree", "randomForest", "e1071", "rmarkdown"))
   ```
3. Open `titanic_survival.Rmd` in RStudio and click **Knit**, or run the chunks one by one.

## Possible improvements

- Impute missing ages by class and sex, or by title extracted from the name (e.g. "Master", "Miss").
- Engineer new features such as family size or title.
- Tune the random forest's `mtry`.

## Author

**Aiza Naeem** · M.S. Data Science, University at Buffalo
