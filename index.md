# Do Vegan Recipes Get Lower Ratings?

**By: Angelina Jo**

## Overview

This project focuses on relationship between ratings of a recipe and the recipe type it falls under. Specifically, this project compares the avg rating between vegan and non-vegan recipes in relation to the average rating

## Introduction

Finding appealing vegan food options can sometimes be challenging. People who follow a vegan diet may have fewer options when eating out, leading them to prepare more meals at home. However, there is a common perception that vegan food is less flavorful or enjoyable than non-vegan food.

Therefore, the main question I explore is whether **recipes tagged as vegan receive lower average ratings than recipes that are not tagged as vegan?**

In this project, I investigate the relationship between a vegan-labeled recipe with its average rating. I will also explore whether other factors such as a recipe's calories, prep time, number of steps, and number of ingredients are associated with a recipe's ratings.

The two datasets I used from Food.com to investigate this question are:

1. The `recipes` data set, which contains 83782 rows and 12 columns with the following information:

| Column | Description |
|:---|:---|
| `name` | Recipe name |
| `id` | Recipe ID |
| `minutes` | Minutes to prepare recipe |
| `contributor_id` | User ID who submitted this recipe |
| `submitted` | Date recipe was submitted |
| `tags` | Food.com tags for recipe |
| `nutrition` | Nutrition information in the form [calories (#), total fat (PDV), sugar (PDV), sodium (PDV), protein (PDV), saturated fat (PDV), carbohydrates (PDV)]; PDV stands for “percentage of daily value” |
| `n_steps` | Number of steps in recipe |
| `steps` | Text for recipe steps, in order |
| `description` | User-provided description |
| `ingredients` | Text for recipe ingredients |
| `n_ingredients` | Number of ingredients in recipe |

2. The `interactions` dataset, which contains 731927 rows and 5 columns with the following user-interaction information:

| Column | Description |
|:---|:---|
| `user_id` | User ID |
| `recipe_id` | Recipe ID |
| `date` | Date of interaction |
| `rating` | Rating given |
| `review` | Review text |

## Data Cleaning and Exploratory Data Analysis

To make it more convenient to analyze the following datasets, I made the following data cleaning steps:

1. Merged the recipes and interactions datasets together on recipe_id
- This helps match unique recipes with their following user-interactions
- I used a left merge on the recipes, so interactions for recipes that are not in the recipes dataset are dropped.

2. Handle missing ratings by replacing 0 as missing values (NaN).
- Recipe ratings that has a rating of zero does not represent a valid rating on a scale of 1-5.

3. Add `avg_rating` column to the DataFrame
- I first calculated the average rating-per-recipe as a Series for each unique recipe and merged it into the main DataFrame.

4. Converted the DataType on the `tags` and `nutrition` column
- The `tags` column contains values list-like strings. Therefore, I turned the strings to an actual list to make the following steps easier

5. Add `is_vegan` column to the DataFrame
- Using each recipe's tags, I created a boolean column that classifies a recipe as vegan if the tag contained the word 'vegan.'

6. Add `calories` column to the DataFrame
- I used the `nutrition` column in the DataFrame to extract the calories for each unique recipe

7. Converting the `date` and `submitted` columns to DateTime
- I changed the datatype of these two columns so that they could be used for time-based analysis if needed

After cleaning, the merged dataset contained 234,429 interaction rows with 13 columns (the `review` text column is left out of the table below to keep it readable):

|   recipe_id |   minutes |   contributor_id | submitted           |   n_steps |   n_ingredients |          user_id | date                |   rating |   avg_rating | is_vegan   |   calories |
|------------:|----------:|-----------------:|:--------------------|----------:|----------------:|-----------------:|:--------------------|---------:|-------------:|:-----------|-----------:|
|      333281 |        40 |           985201 | 2008-10-27 00:00:00 |        10 |               9 | 386585           | 2008-11-19 00:00:00 |        4 |            4 | False      |      138.4 |
|      453467 |        45 |          1848091 | 2011-04-11 00:00:00 |        12 |              11 | 424680           | 2012-01-26 00:00:00 |        5 |            5 | False      |      595.1 |
|      306168 |        40 |            50969 | 2008-05-30 00:00:00 |         6 |               9 |  29782           | 2008-12-31 00:00:00 |        5 |            5 | False      |      194.8 |
|      306168 |        40 |            50969 | 2008-05-30 00:00:00 |         6 |               9 |      1.19628e+06 | 2009-04-13 00:00:00 |        5 |            5 | False      |      194.8 |
|      306168 |        40 |            50969 | 2008-05-30 00:00:00 |         6 |               9 |      768828      | 2013-08-02 00:00:00 |        5 |            5 | False      |      194.8 |

### Univariate Analysis
I first examined the distributions of average ratings, preparation time, number of steps, calories, and number of ingredients.

Average ratings: The distribution of average ratings is concentrated toward the higher end of the rating scale. This suggests that recipes on Food.com generally receive favorable ratings, which may make it more difficult to distinguish between recipes based on their average ratings.

Preparation time: Cooking times are right-skewed, with most recipes requiring relatively less time and a smaller number requiring substantially longer preparation times.

Number of ingredients: The median number of ingredients is 9, while the mean is approximately 9.07. Most recipes therefore contain around 9 ingredients, although some recipes require considerably more.

<iframe
  src="assets/rating-distribution.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate Analysis

I also examined relationships between pairs of numerical variables.

One relationship I investigated was the relationship between average ratings and the number of steps in a recipe. The scatter plot shows how ratings vary across recipes with different numbers of steps. There is no obvious trend: recipes at each rating level span a similar range of step counts. A permutation test I ran while exploring (recipes with more steps vs. fewer steps) agrees, finding essentially no difference in average rating (observed difference of about -0.003, p ≈ 0.75).

<iframe
  src="assets/rating-vs-steps.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

I also explored the relationship between calories and the number of ingredients. This comparison helped me understand how recipe complexity and nutritional characteristics vary together.

### Interesting Aggregates

To investigate the main question, I compared average ratings between vegan and non-vegan recipes.

| is_vegan   |   recipe_count |   mean_rating |
|:-----------|---------------:|--------------:|
| False      |          79755 |       4.67723 |
| True       |           4027 |       4.66342 |

This comparison is important because it directly examines whether vegan-tagged recipes receive different average ratings. It also helps establish the size of any observed difference before conducting a formal hypothesis test.

## Assessment of Missingness

### NMAR Analysis
I believe that the rating column could potentially be Not Missing At Random (NMAR).

One possible explanation is that users may be less likely to submit a rating when they feel indifferent about a recipe. For example, users who have a particularly positive or negative experience may be more motivated to leave feedback, while users with a neutral experience may choose not to rate the recipe.

If this is the case, the probability of a rating being missing could depend on the user's unobserved opinion of the recipe itself. This would make the missingness potentially NMAR.

However, this is only a possible explanation. Additional information about users, such as their satisfaction with a recipe, their reasons for not submitting ratings, or their review-writing habits, could help explain the missingness. If these observed variables explained the missingness, it could instead be considered MAR.


### Missingness Dependency

I examined missingness in the rating column, which had approximately 6.41% missing values in the merged dataset.

I used permutation tests to investigate whether the probability of a rating being missing was associated with other recipe characteristics. Each test compares the mean of another column between interactions where the rating is missing and interactions where it is present (two-sided, 1,000 permutations, run on a random sample of 100,000 interactions for speed).

First, I tested whether rating missingness depended on preparation time (minutes).

**Null hypothesis**: The mean preparation time is the same for interactions with missing ratings and interactions with non-missing ratings.

**Alternative hypothesis**: The mean preparation time differs between the two groups.

Observed difference in means: Approximately 63.16 minutes (interactions with missing ratings are for recipes that take longer on average).

P-value: 0.0020.

Using a significance level of 0.05, I reject the null hypothesis. There is evidence that the missingness of ratings is associated with preparation time.

<iframe
  src="assets/rating-missingness-minutes.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Second, I tested whether rating missingness depended on the number of ingredients in a recipe.

**Null hypothesis**: The mean number of ingredients is the same for interactions with missing ratings and interactions with non-missing ratings.

**Alternative hypothesis**: The mean number of ingredients differs between the two groups.

Observed difference in means: Approximately 0.156 ingredients.

P-value: 0.0040.

Using a significance level of 0.05, I reject the null hypothesis. There is evidence that the missingness of ratings is associated with the number of ingredients.

<iframe
  src="assets/rating-missingness-ingredients.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Finally, I tested whether rating missingness depended on whether a recipe is vegan (is_vegan).

**Null hypothesis**: The proportion of vegan recipes is the same for interactions with missing ratings and interactions with non-missing ratings.

**Alternative hypothesis**: The proportion of vegan recipes differs between the two groups.

Observed difference in proportions: -0.0069 (interactions with missing ratings are about 0.7 percentage points less likely to be for a vegan recipe).

P-value: 0.018.

At a significance level of 0.05 this would be significant. However, I ran seven missingness tests in total (preparation time, number of ingredients, number of steps, calories, submission date, contributor ID, and is_vegan), so I applied a Bonferroni correction, which gives a significance level of 0.05 / 7 ≈ 0.007. At that level, I fail to reject the null hypothesis for is_vegan: there is not enough evidence that the missingness of ratings is associated with whether a recipe is vegan. The other six tests all had p-values of 0.004 or below, so they still reject the null hypothesis at this level and the conclusions above do not change. The difference for is_vegan is also very small, under one percentage point.

Because the missingness of ratings depends on observed columns such as preparation time and number of ingredients, it is at least partly MAR. This does not rule out an additional NMAR mechanism, such as users skipping a rating because they feel indifferent about the recipe.

## Hypothesis Testing

My main research question is whether vegan-tagged recipes receive lower average ratings than non-vegan recipes.

I performed a permutation test comparing the average ratings of vegan and non-vegan recipes.

Null hypothesis: Vegan and non-vegan recipes have the same mean average rating. Any observed difference is due to random chance.

Alternative hypothesis: Vegan recipes have a lower mean average rating than non-vegan recipes.

I used the difference in mean average ratings as my test statistic: mean rating of vegan recipes − mean rating of non-vegan recipes.

This statistic is appropriate because it directly measures the difference between the two groups that I am interested in comparing.

| Measurement | Result |
|:---|:---|
| `Observed difference in mean ratings` | -0.02084 |
| `P-value` | 0.0248 |
| `Significance level` | 0.05 |

The observed difference was approximately -0.021, meaning that vegan recipes had a slightly lower average rating than non-vegan recipes in the sample.

Since the p-value of 0.0248 is below the significance level of 0.05, I reject the null hypothesis. There is some statistical evidence that vegan-tagged recipes have lower average ratings than non-vegan recipes.

However, the difference is very small. Furthermore, this result does not establish that stereotypes about vegan food cause users to give lower ratings. Other factors, such as recipe ingredients, preparation time, and the types of users who choose to rate each recipe, could contribute to the observed difference.

It is also important to consider that I explored several different hypotheses during this project (for example, number of steps, number of ingredients, calories, and preparation time). With a multiple-comparisons correction such as Bonferroni, a p-value of 0.0248 would not be significant, so the result should be interpreted cautiously.

## Framing a Prediction Problem
For the prediction portion of this project, I chose to predict the average rating (avg_rating) of a recipe. I chose this response variable because it summarizes how well-liked a recipe is and connects directly to my question about vegan and non-vegan ratings.

This is a regression problem because the response variable is numerical and represents the average rating of a recipe.

I selected the following features:
- calories
- minutes
- is_vegan

These features describe characteristics of a recipe that would be available before users submit their ratings. Therefore, they are reasonable inputs for predicting a recipe's average rating.

I used Root Mean Squared Error (RMSE) to evaluate model performance. RMSE measures the typical size of prediction errors, with larger errors receiving a greater penalty because the errors are squared before averaging.

Since the goal is to predict a numerical rating, RMSE is more appropriate than classification metrics such as accuracy, precision, or recall. Among regression metrics, I chose RMSE over MAE because it penalizes large misses more heavily and is in the same units as the rating, and over R² because it is easy to compare directly against the RMSE of simply predicting the mean rating.

## Baseline Model
For my baseline model, I used a K-Nearest Neighbors (KNN) Regressor.

I trained the model using three features:
- Two quantitative features: calories and minutes.
- One nominal categorical feature: is_vegan.
- No ordinal features.

I used a OneHotEncoder to transform the categorical vegan indicator into numerical features. I also used median imputation to handle missing numerical values.

I implemented these transformations and the KNN model together in a single Scikit-learn Pipeline.

I split the data into training and testing sets using an 80/20 split. The training set was used to fit the model, while the test set was used to evaluate how well it generalized to unseen recipes.

The results of the baseline model were:

| Metric | RMSE |
|:---|:---|
| `Training RMSE` | 0.5689 |
| `Testing RMSE` | 0.7114 |

The test RMSE indicates that the model's predictions typically differ from actual average ratings by approximately 0.71 rating points. This is worse than simply predicting the training-set mean for every recipe (test RMSE of 0.6534), so I do not consider this baseline model to be good.

Although this provides a starting point, the model has room for improvement. In particular, the original numerical features may not adequately represent the differences between recipes.

## Final Model

To improve upon my baseline model, I developed a more advanced KNN regression pipeline with additional engineered features and transformations.

I kept the same training and testing split so that the final model could be compared fairly against the baseline model.

### Feature Engineering

I introduced several new features and transformations:

- Calories per ingredient: I divided calories by the number of ingredients. This represents the calorie amount relative to the size of a recipe's ingredient list.

- Steps per ingredient: I divided the number of steps by the number of ingredients. This provides another measure of recipe complexity.

- Log transformations and standardization: I applied log1p and StandardScaler to calories, preparation time, and calories per ingredient. These transformations help reduce the influence of extremely large values and put numerical features on comparable scales.

- Quick recipe indicator: I used a Binarizer to distinguish recipes that take 30 minutes or less from recipes that take longer.

- Quantile transformation: I applied a QuantileTransformer to the number of steps and steps per ingredient to reduce the influence of highly skewed distributions.

I retained the one-hot encoding of is_vegan.

These transformations are particularly useful for KNN because KNN relies on distances between observations. Features with very different numerical scales or extreme values can otherwise dominate the distance calculation.

### Modeling Selection and Hyperparameter Tuning

I used GridSearchCV with five-fold cross-validation to select the best hyperparameters.

I tuned three hyperparameters:

- n_neighbors: The number of neighboring recipes used to make a prediction.

- weights: Whether all neighbors contribute equally or closer neighbors receive more weight.

- p: The distance metric, where 1 represents Manhattan distance and 2 represents Euclidean distance.

The best hyperparameters were:

| Hyperparameter | Best value |
|:---|:---|
| `n_neighbors` | 100 |
| `weights` | uniform |
| `p` | 1 |

The final model achieved the following results:

| Metric | RMSE |
|:---|:---|
| `Cross-validation RMSE` | 0.6393 |
| `Training RMSE` | 0.6331 |
| `Testing RMSE` | 0.6550 |
| `Baseline KNN testing RMSE` | 0.7114 |
| `Predict-the-mean testing RMSE` | 0.6534 |

The final KNN model improved upon the baseline KNN model, reducing the test RMSE from approximately 0.711 to 0.655.

However, an important limitation is that the final model's test RMSE was still slightly higher than the RMSE obtained by simply predicting the training-set mean for every recipe (0.6534).

This suggests that although feature engineering and hyperparameter tuning improved the model compared with the original KNN baseline, the available recipe characteristics do not provide much additional predictive information about average ratings.

Overall, the model generalizes reasonably consistently between training and testing data, but its predictive ability remains limited.

## Fairness Analysis
For my fairness analysis, I investigated whether the final model performed differently for recipes with shorter and longer preparation times.

I divided the test recipes into two groups:

- Group 1: Recipes requiring 35 minutes or less.

- Group 2: Recipes requiring more than 35 minutes.

I chose 35 minutes because it was the median preparation time used to divide the groups.

I used RMSE to compare the model's prediction errors between these two groups.

Null hypothesis (H₀): The model has the same RMSE for recipes requiring 35 minutes or less and recipes requiring more than 35 minutes. Any observed difference is due to random chance.

Alternative hypothesis (H₁): The model has a higher RMSE for recipes requiring more than 35 minutes.

My test statistic was:

RMSE(over 35 minutes) - RMSE(35 minutes or under)

The permutation test produced the following results:

| Measurement | Result |
|:---|:---|
| `RMSE for recipes over 35 minutes` | 0.6607 |
| `RMSE for recipes of 35 minutes or less` | 0.6495 |
| `Observed RMSE difference` | 0.0113 |
| `P-value` | 0.2519 |
| `Significance level` | 0.05 |

The model had a slightly higher RMSE for recipes requiring more than 35 minutes. However, the observed difference was small, approximately 0.011 rating points.

Since the p-value of 0.2519 is greater than 0.05, I fail to reject the null hypothesis. There is not sufficient statistical evidence that the model performs worse for recipes requiring more than 35 minutes.

This does not prove that the model is perfectly fair. Rather, the test suggests that the observed difference in prediction errors between these two preparation-time groups could reasonably be explained by random variation.

One additional limitation is that the model's RMSE is close to the RMSE of the simple predict-the-mean baseline. This suggests that the model may not be capturing much meaningful variation in recipe ratings, which also limits how much can be concluded from the fairness comparison.
