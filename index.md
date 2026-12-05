# Analyzing Recipe Ratings in Relationship to Vegan Recipes

**By: Angelina Jo**

## Overview

This project focuses on relationship between ratings of a recipe and the recipe type it falls under. Specifically, this project compares the avg rating between vegan and non-vegan recipes in relation to the average rating

## Introduction

Something that I realized when talking to a friend was how hard it was to find a 'vegan friendly' option when it comes to eating outdoors, so they would often result in cooking at home for themselves. And when they do find a 'vegan' friendly option, it turns out that the recipe doesn't taste too good. 

Roughly 13.4 million people in the U.S population idenitifies as vegan as of 2026, but since they only make up 4% of the population, there aren't many inclusive restraunts that acommidate for this need. And because of this underrepresentation, there are also some stigmatism/stereotypes that surrounds around being vegan. (+ the idea of how vegan food is 'dry/cardoboard' like)

So then it made me wonder, (bold) Do people rate a vegan-tagged recipe lower due to these stereotypes/assumptions?

In this project, I will be investigating the relationship between the avg_recipe ratings with vegan/non-vegan recipes (with other factors such as calories, prep time, n_ingredients and n_steps)

This project contains the recipeis and ratings datset derived from food.com

The first dataset is "recipe", which contains 83782 rows and 12 columns: 
### Recipes Dataset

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

The second dataset used is "interactions, which contains 731927 rows and 5 columns:
### Ratings Dataset

| Column | Description |
|:---|:---|
| `user_id` | User ID |
| `recipe_id` | Recipe ID |
| `date` | Date of interaction |
| `rating` | Rating given |
| `review` | Review text |


## Data Cleaning and Exploratory Data Analysis

We began by cleaning the recipe dataset...

1. Left emrge recipes and interactions data sets together => allows us to only rely on one dataframe

2. fill all ratings of 0 with np.nan (recipes ratings usually go from 1-5; if there is a rating of 0 it is because the user themselves did not input it)

3. Find the avg rating per recipe as a Series

4. Add the series containing avg rating per recipe back to recipes dataset

5. Convert submitted and date to datetime

6. Add is_vegan to data frame

7. Add calories to data frame

(highkey dont think i need "is_easy" in df; edit that out)


### Univariate Analysis

### Bivariate Analysis

### Interesting Aggregates

## Assessment of Missingness

### NMAR Analysis

### Missingness Dependency

We investigated whether missing values were...

## Hypothesis Testing

Our null hypothesis was...

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis

## possibility of error
There may be biass/ skewness of the data rating because of many reasons:
- maybe people who are vegan are the only ones reviewing vegan recipes, hence they tend to be more "normal"/ indifferent from non-vegan recipes
- likewise for the other, people who arent vegan dont rate the recipe because there is no need to?
- maybe the recipes are unintentionally vegan (aka the ingredientes used happen to not use any animal product, and therefore was 'vegan' coincidently)