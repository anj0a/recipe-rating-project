# Do Vegan Recipes Get Lower Ratings?

**By: Angelina Jo**

## Overview

This project focuses on relationship between ratings of a recipe and the recipe type it falls under. Specifically, this project compares the avg rating between vegan and non-vegan recipes in relation to the average rating

## Introduction

Something that I realized when talking to a friend was how hard it was to find a 'vegan friendly' option when it comes to eating outdoors, so they would often result in cooking at home for themselves. And when they do find a 'vegan' friendly option, it turns out that the recipe doesn't taste too good. 

Roughly 13.4 million people in the U.S population idenitifies as vegan as of 2026, but since they only make up 4% of the population, there aren't many inclusive restraunts that acommidate for this need. And because of this underrepresentation, there are also some stigmatism/stereotypes that surrounds around being vegan. (+ the idea of how vegan food is 'dry/cardoboard' like)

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

2. The `interactions` datset, which contains 731927 rows and 5 columns with the following user-interaction information:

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

2. Handle missing ratings by replacing 0 as missing values (NaN).
- Recipe ratings that has a rating of zero does not represent a valid rating on a scale of 1-5.

3. Add `avg_rating` column to the DataFrame
- I first calculated the average rating-per-recipe as a Series for each unique recipe and merged it into the main DataFrame.

4. Converted the DataType on the `tags` and `nutritions` column
- The `tags` colum contains values list-like strings. Therefore, I turned the strings to an actual list to make the following steps easier

5. Add `is_vegan` column to the DataFrame
- Using each recipe's tags, I created a boolean column that classifies a recipe as vegan if the tag contained the word 'vegan.'

6. Add `calories` column to the DataFrame
- I used the `nutritions` column in the DataFrame to extract the calories for each unique recipe

7. Converting the `date` and `submitted` columns to DateTime
- I changed the datatype of these two columns so that they could be used for time-based analysis if needed

After grouping, the modeling dataset contained 81,173 rated recipes.

Here is a preview of the cleaned recipe-level dataset:

| name                                 |   recipe_id |   minutes |   contributor_id | submitted           | tags                                                                                                                                                                                                                                                                 | nutrition                                    |   n_steps | steps                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | description                                                                                                                                                                                                                                                                                                                                                                       | ingredients                                                                                                                                                                    |   n_ingredients |          user_id | date                |   rating | review                                                                                                                                                                                                                                                                                                                                           |   avg_rating | is_vegan   |   calories |
|:-------------------------------------|------------:|----------:|-----------------:|:--------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------|----------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------:|-----------------:|:--------------------|---------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------:|:-----------|-----------:|
| 1 brownies in the world    best ever |      333281 |        40 |           985201 | 2008-10-27 00:00:00 | ["'60-minutes-or-less'", " 'time-to-make'", " 'course'", " 'main-ingredient'", " 'preparation'", " 'for-large-groups'", " 'desserts'", " 'lunch'", " 'snacks'", " 'cookies-and-brownies'", " 'chocolate'", " 'bar-cookies'", " 'brownies'", " 'number-of-servings'"] | [138.4, 10.0, 50.0, 3.0, 3.0, 19.0, 6.0]     |        10 | ['heat the oven to 350f and arrange the rack in the middle', 'line an 8-by-8-inch glass baking dish with aluminum foil', 'combine chocolate and butter in a medium saucepan and cook over medium-low heat , stirring frequently , until evenly melted', 'remove from heat and let cool to room temperature', 'combine eggs , sugar , cocoa powder , vanilla extract , espresso , and salt in a large bowl and briefly stir until just evenly incorporated', 'add cooled chocolate and mix until uniform in color', 'add flour and stir until just incorporated', 'transfer batter to the prepared baking dish', 'bake until a tester inserted in the center of the brownies comes out clean , about 25 to 30 minutes', 'remove from the oven and cool completely before cutting']                                                  | these are the most; chocolatey, moist, rich, dense, fudgy, delicious brownies that you'll ever make.....sereiously! there's no doubt that these will be your fav brownies ever for you can add things to them or make them plain.....either way they're pure heaven!                                                                                                              | ['bittersweet chocolate', 'unsalted butter', 'eggs', 'granulated sugar', 'unsweetened cocoa powder', 'vanilla extract', 'brewed espresso', 'kosher salt', 'all-purpose flour'] |               9 | 386585           | 2008-11-19 00:00:00 |        4 | These were pretty good, but took forever to bake.  I would send it ended up being almost an hour!  Even then, the brownies stuck to the foil, and were on the overly moist side and not easy to cut.  They did taste quite rich, though!  Made for My 3 Chefs.                                                                                   |            4 | False      |      138.4 |
| 1 in canada chocolate chip cookies   |      453467 |        45 |          1848091 | 2011-04-11 00:00:00 | ["'60-minutes-or-less'", " 'time-to-make'", " 'cuisine'", " 'preparation'", " 'north-american'", " 'for-large-groups'", " 'canadian'", " 'british-columbian'", " 'number-of-servings'"]                                                                              | [595.1, 46.0, 211.0, 22.0, 13.0, 51.0, 26.0] |        12 | ['pre-heat oven the 350 degrees f', 'in a mixing bowl , sift together the flours and baking powder', 'set aside', 'in another mixing bowl , blend together the sugars , margarine , and salt until light and fluffy', 'add the eggs , water , and vanilla to the margarine / sugar mixture and mix together until well combined', 'add in the flour mixture to the wet ingredients and blend until combined', 'scrape down the sides of the bowl and add the chocolate chips', 'mix until combined', 'scrape down the sides to the bowl again', 'using an ice cream scoop , scoop evenly rounded balls of dough and place of cookie sheet about 1 - 2 inches apart to allow for spreading during baking', 'bake for 10 - 15 minutes or until golden brown on the outside and soft & chewy in the center', 'serve hot and enjoy !'] | this is the recipe that we use at my school cafeteria for chocolate chip cookies. they must be the best chocolate chip cookies i have ever had! if you don't have margarine or don't like it, then just use butter (softened) instead.                                                                                                                                            | ['white sugar', 'brown sugar', 'salt', 'margarine', 'eggs', 'vanilla', 'water', 'all-purpose flour', 'whole wheat flour', 'baking soda', 'chocolate chips']                    |              11 | 424680           | 2012-01-26 00:00:00 |        5 | Originally I was gonna cut the recipe in half (just the 2 of us here), but then we had a park-wide yard sale, & I made the whole batch & used them as enticements for potential buyers ~ what the hey, a free cookie as delicious as these are, definitely works its magic! Will be making these again, for sure! Thanks for posting the recipe! |            5 | False      |      595.1 |
| 412 broccoli casserole               |      306168 |        40 |            50969 | 2008-05-30 00:00:00 | ["'60-minutes-or-less'", " 'time-to-make'", " 'course'", " 'main-ingredient'", " 'preparation'", " 'side-dishes'", " 'vegetables'", " 'easy'", " 'beginner-cook'", " 'broccoli'"]                                                                                    | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 | ['preheat oven to 350 degrees', 'spray a 2 quart baking dish with cooking spray , set aside', 'in a large bowl mix together broccoli , soup , one cup of cheese , garlic powder , pepper , salt , milk , 1 cup of french onions , and soy sauce', 'pour into baking dish , sprinkle remaining cheese over top', 'bake for 25 minutes or until cheese is lightly browned', 'sprinkle with rest of french fried onions and bake until onions are browned and cheese is bubbly , about 10 more minutes']                                                                                                                                                                                                                                                                                                                              | since there are already 411 recipes for broccoli casserole posted to "zaar" ,i decided to call this one  #412 broccoli casserole.i don't think there are any like this one in the database. i based this one on the famous "green bean casserole" from campbell's soup. but i think mine is better since i don't like cream of mushroom soup.submitted to "zaar" on may 28th,2008 | ['frozen broccoli cuts', 'cream of chicken soup', 'sharp cheddar cheese', 'garlic powder', 'ground black pepper', 'salt', 'milk', 'soy sauce', 'french-fried onions']          |               9 |  29782           | 2008-12-31 00:00:00 |        5 | This was one of the best broccoli casseroles that I have ever made.  I made my own chicken soup for this recipe. I was a bit worried about the tsp of soy sauce but it gave the casserole the best flavor. YUM!                                                                                                                                  |            5 | False      |      194.8 |
|                                      |             |           |                  |                     |                                                                                                                                                                                                                                                                      |                                              |           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                |                 |                  |                     |          | The photos you took (shapeweaver) inspired me to make this recipe and it actually does look just like them when it comes out of the oven.                                                                                                                                                                                                        |              |            |            |
|                                      |             |           |                  |                     |                                                                                                                                                                                                                                                                      |                                              |           |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                |                 |                  |                     |          | Thanks so much for sharing your recipe shapeweaver. It was wonderful!  Going into my family's favorite Zaar cookbook :)                                                                                                                                                                                                                          |              |            |            |
| 412 broccoli casserole               |      306168 |        40 |            50969 | 2008-05-30 00:00:00 | ["'60-minutes-or-less'", " 'time-to-make'", " 'course'", " 'main-ingredient'", " 'preparation'", " 'side-dishes'", " 'vegetables'", " 'easy'", " 'beginner-cook'", " 'broccoli'"]                                                                                    | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 | ['preheat oven to 350 degrees', 'spray a 2 quart baking dish with cooking spray , set aside', 'in a large bowl mix together broccoli , soup , one cup of cheese , garlic powder , pepper , salt , milk , 1 cup of french onions , and soy sauce', 'pour into baking dish , sprinkle remaining cheese over top', 'bake for 25 minutes or until cheese is lightly browned', 'sprinkle with rest of french fried onions and bake until onions are browned and cheese is bubbly , about 10 more minutes']                                                                                                                                                                                                                                                                                                                              | since there are already 411 recipes for broccoli casserole posted to "zaar" ,i decided to call this one  #412 broccoli casserole.i don't think there are any like this one in the database. i based this one on the famous "green bean casserole" from campbell's soup. but i think mine is better since i don't like cream of mushroom soup.submitted to "zaar" on may 28th,2008 | ['frozen broccoli cuts', 'cream of chicken soup', 'sharp cheddar cheese', 'garlic powder', 'ground black pepper', 'salt', 'milk', 'soy sauce', 'french-fried onions']          |               9 |      1.19628e+06 | 2009-04-13 00:00:00 |        5 | I made this for my son's first birthday party this weekend. Our guests INHALED it! Everyone kept saying how delicious it was. I was I could have gotten to try it.                                                                                                                                                                               |            5 | False      |      194.8 |
| 412 broccoli casserole               |      306168 |        40 |            50969 | 2008-05-30 00:00:00 | ["'60-minutes-or-less'", " 'time-to-make'", " 'course'", " 'main-ingredient'", " 'preparation'", " 'side-dishes'", " 'vegetables'", " 'easy'", " 'beginner-cook'", " 'broccoli'"]                                                                                    | [194.8, 20.0, 6.0, 32.0, 22.0, 36.0, 3.0]    |         6 | ['preheat oven to 350 degrees', 'spray a 2 quart baking dish with cooking spray , set aside', 'in a large bowl mix together broccoli , soup , one cup of cheese , garlic powder , pepper , salt , milk , 1 cup of french onions , and soy sauce', 'pour into baking dish , sprinkle remaining cheese over top', 'bake for 25 minutes or until cheese is lightly browned', 'sprinkle with rest of french fried onions and bake until onions are browned and cheese is bubbly , about 10 more minutes']                                                                                                                                                                                                                                                                                                                              | since there are already 411 recipes for broccoli casserole posted to "zaar" ,i decided to call this one  #412 broccoli casserole.i don't think there are any like this one in the database. i based this one on the famous "green bean casserole" from campbell's soup. but i think mine is better since i don't like cream of mushroom soup.submitted to "zaar" on may 28th,2008 | ['frozen broccoli cuts', 'cream of chicken soup', 'sharp cheddar cheese', 'garlic powder', 'ground black pepper', 'salt', 'milk', 'soy sauce', 'french-fried onions']          |               9 | 768828           | 2013-08-02 00:00:00 |        5 | Loved this.  Be sure to completely thaw the broccoli.  I didn&#039;t and it didn&#039;t get done in time specified.  Just cooked it a little longer though and it was perfect.  Thanks Chef.                                                                                                                                                     |            5 | False      |      194.8 |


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

One relationship I investigated was the relationship between average ratings and the number of steps in a recipe. The scatter plot shows how ratings vary across recipes with different levels of preparation complexity. The corresponding hypothesis test later in this project found very little evidence of a difference in average ratings between recipes with more and fewer steps.

<iframe
  src="assets/rating-vs-steps.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

I also explored the relationship between calories and the number of ingredients. This comparison helped me understand how recipe complexity and nutritional characteristics vary together.

### Interesting Aggregates

To investigate the main question, I compared average ratings between vegan and non-vegan recipes.

The following table should be generated from the recipe-level dataset, with one row per recipe:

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

I used permutation tests to investigate whether the probability of a rating being missing was associated with other recipe characteristics.

First, I tested whether rating missingness depended on preparation time (minutes).

**Null hypothesis**: The mean preparation time is the same for interactions with missing ratings and interactions with non-missing ratings.

**Alternative hypothesis**: The mean preparation time differs between the two groups.

Observed difference in means: Approximately 53.91 minutes.

P-value: 0.0020.

Using a significance level of 0.05, I reject the null hypothesis. There is evidence that the missingness of ratings is associated with preparation time.

<iframe
  src="assets/rating-missingness-minutes.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Second, I tested whether the missingness of reviews depended on the number of ingredients in a recipe.

**Null hypothesis**: The mean number of ingredients is the same for recipes with missing reviews and recipes with non-missing reviews.

**Alternative hypothesis**: The mean number of ingredients differs between recipes with missing reviews and recipes with non-missing reviews.

Observed difference in means: 1.15.

P-value: 0.17382617382617382.

Using a significance level of 0.05, I fail to reject the null hypothesis. There is not enough evidence that the missingness of review is associated with the number of ingredients used in a recipe.

<iframe
  src="assets/review-missingness-num_ingredients.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

## Hypothesis Testing

My main research question is whether vegan-tagged recipes receive lower average ratings than non-vegan recipes.

I performed a permutation test comparing the average ratings of vegan and non-vegan recipes.

Null hypothesis: Vegan and non-vegan recipes have the same mean average rating. Any observed difference is due to random chance.

Alternative hypothesis: Vegan recipes have a lower mean average rating than non-vegan recipes.

I used the difference in mean average ratings as my test statistic:

This statistic is appropriate because it directly measures the difference between the two groups that I am interested in comparing.

| Measurement | Result |
|:---|:---|
| `Observed difference in mean ratings` | -0.02084 |
| `P-value` | 0.04959 |
| `Significance level` | 0.05 |

The observed difference was approximately -0.021, meaning that vegan recipes had a slightly lower average rating than non-vegan recipes in the sample.

Since the p-value of 0.04959 is slightly below the significance level of 0.05, I reject the null hypothesis. There is some statistical evidence that vegan-tagged recipes have lower average ratings than non-vegan recipes.

However, the difference is very small. Furthermore, this result does not establish that stereotypes about vegan food cause users to give lower ratings. Other factors, such as recipe ingredients, preparation time, and the types of users who choose to rate each recipe, could contribute to the observed difference.

It is also important to consider that I explored several different hypotheses during this project. Since this p-value is close to 0.05, the result should be interpreted cautiously.

## Framing a Prediction Problem
For the prediction portion of this project, I chose to predict the average rating (avg_rating) of a recipe.

This is a regression problem because the response variable is numerical and represents the average rating of a recipe.

I selected the following features:
- calories
- minutes
- is_vegan

These features describe characteristics of a recipe that would be available before users submit their ratings. Therefore, they are reasonable inputs for predicting a recipe's average rating.

I used Root Mean Squared Error (RMSE) to evaluate model performance. RMSE measures the typical size of prediction errors, with larger errors receiving a greater penalty because the errors are squared before averaging.

Since the goal is to predict a numerical rating, RMSE is more appropriate than classification metrics such as accuracy, precision, or recall.

## Baseline Model
For my baseline model, I used a K-Nearest Neighbors (KNN) Regressor.

I trained the model using three features:
- Two quantitative features: calories and minutes.
- One nominal categorical feature: is_vegan.

I used a OneHotEncoder to transform the categorical vegan indicator into numerical features. I also used median imputation to handle missing numerical values.

I implemented these transformations and the KNN model together in a single Scikit-learn Pipeline.

I split the data into training and testing sets using an 80/20 split. The training set was used to fit the model, while the test set was used to evaluate how well it generalized to unseen recipes.

The results of the baseline models were:

| Metric | RMSE |
|:---|:---|
| `Training RMSE` | 0.5687 |
| `Testing RMSE` | 0.7109 |

The test RMSE indicates that the model's predictions typically differ from actual average ratings by approximately 0.71 rating points.

Although this provides a starting point, the model has room for improvement. In particular, the original numerical features may not adequately represent the differences between recipes.

## Final Model

To improve upon my baseline model, I developed a more advanced KNN regression pipeline with additional engineered features and transformations.

I kept the same training and testing split so that the final model could be compared fairly against the baseline model.

### Feature Engineering

I introduced several new features and transformations:

- Calories per ingredient: I divided calories by the number of ingredients. This represents the calorie amount relative to the size of a recipe's ingredient list.

- Steps per ingredient: I divided the number of steps by the number of ingredients. This provides another measure of recipe complexity.

- Log transformations and standardization: I applied log1p and StandardScaler to calories and preparation time. These transformations help reduce the influence of extremely large values and put numerical features on comparable scales.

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

| Metric | RMSE |
|:---|:---|
| `n_neighbors` | 100 |
| `weights` | uniform |
| `p` | 1 |

The final model achieved the following results:

| Metric | RMSE |
|:---|:---|
| `Cross-validation RMSE` | 0.6393 |
| `Training RMSE` | 0.6331 |
| `Testing RMSE` | 0.6552 |
| `Baseline KNN testing RMSE` | 0.7109 |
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

RMSE(35-or-under) - RMSE (35+ minutes)

The permutation test produced the following results:

| Measurement | Result |
|:---|:---|
| `RMSE for recipes over 35 minutes` | 0.6590 |
| `RMSE for recipes of 35 minutes or less` | 0.6464 |
| `Observed RMSE difference` | 0.0126|
| `P-value` | 0.2310 |
| `Significance level` | 0.05 |

The model had a slightly higher RMSE for recipes requiring more than 35 minutes. However, the observed difference was small, approximately 0.013 rating points.

Since the p-value of 0.2310 is greater than 0.05, I fail to reject the null hypothesis. There is not sufficient statistical evidence that the model performs worse for recipes requiring more than 35 minutes.

This does not prove that the model is perfectly fair. Rather, the test suggests that the observed difference in prediction errors between these two preparation-time groups could reasonably be explained by random variation.

One additional limitation is that the model's RMSE is close to the RMSE of the simple predict-the-mean baseline. This suggests that the model may not be capturing much meaningful variation in recipe ratings, which also limits how much can be concluded from the fairness comparison.

## possibility of error
There may be biass/ skewness of the data rating because of many reasons:
- maybe people who are vegan are the only ones reviewing vegan recipes, hence they tend to be more "normal"/ indifferent from non-vegan recipes
- likewise for the other, people who arent vegan dont rate the recipe because there is no need to?
- maybe the recipes are unintentionally vegan (aka the ingredientes used happen to not use any animal product, and therefore was 'vegan' coincidently)