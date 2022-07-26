## User
- email
- username
- password
- about 
- profile pic (AWS)

has many recipes they post
has many follows
has many favorite recipes


## Recipes
author_id
title
descriptions
direction
prep time 
category 
 - by meal type (break dinner lunch)
 - by budget
 - by occasion (bbq night, date night, birthday, boozy brunch etc.)
 - by cuisine type (Chinese, Indian, Italian etc.) 
imageUrl
- Num ratings
- sum ratings

has many ingredients
has many ratings , num ratings, average rating 
numlikes / numfavs

## Likes / favorte / collects - CRUD
user_id
recipe_id


## Stars Ratings  - CRUD
user_id
recipe_id 
rating 


## Meal Plans 
 - name 
- owner id
- meal _days : [
{
   - day (mon - sun)
   - bkft_recipe_id
   - lunch_recipe_id
   - dinner_recipe_id
}

{
   - day (mon - sun)
   - bkft_recipe_id
   - lunch_recipe_id
   - dinner_recipe_id
}

....


]

## Recipe_Ingredients
- ingredient id
- unit 
- num units
- recipe id

## base_ingredients
- name
- nutrition value per unit









