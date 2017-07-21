I (and my roommates) enjoy cooking food for ourselves and one another however struggle with the organization required to plan for and buy the ingredients for a shared meal. 

In short, I plan on creating a web-app that will allow me to collaborate with roommates and friends (or just for personal use) to plan out meals. This will involve creating recipes, creating "meals" (a recipe at a time) and sharing meals with friends. A meal will be able to be broken up into quantities of ingredients for each participant of the meal to purchase with a monetary amount to go with it or for a participant of the meal to claim ownership of if they happen to have said ingredient already. 

-----

#### Domain Objects:
 * Ingredient: {name, Ingredient Type, unit-cost}
 * Recipe: {Ingredients: ratio}
 * Stash: {UserID, Ingredient list + amount}
 * Meal: {Recipe, Date, Contacts & Contact ingredient responsibilities, Place}

#### User Types:
 * Admin user: self-explanatory
 * Observer user: any un-signed-in user (give user a localized preview of what signed in users can do)
 * Regular user: signed in users may share Recipes and Meals with their contacts and delegate responsibilities to contacts who have said that they will be coming to a meal.

#### User Goals:

 * ##### Admin users: 
   + 
   + 
   + 
 * ##### Observer users:
   +
   + 
   + 
 * ##### Regular users:
   +
   + 
   + 

#### User-User relationships:

 * ##### Admin users: 
   + 
   + 
 * ##### Observer users:
   +
   + 
 * ##### Regular users:
   +
   + 

#### User-Object relationships:

 * ##### Admin users: 
   + 
   + 
 * ##### Observer users:
   + 
   + 
 * ##### Regular users:
   + 
   + 

#### Object-Object relationships

 * ##### Ingredient: 
   + 
   + 
 * ##### Recipe:
   + 
   + 
 * ##### Stash:
   + 
   + 
 * ##### Meal:
   + 
   + 