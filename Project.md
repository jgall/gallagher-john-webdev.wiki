I (and my roommates) enjoy cooking food for ourselves and one another however struggle with the organization required to plan for and buy the ingredients for a shared meal. 

In short, I plan on creating a web-app that will allow me to collaborate with roommates and friends (or just for personal use) to plan out meals. This will involve creating recipes, creating "meals" (a recipe at a time) and sharing meals with friends. A meal will be able to be broken up into quantities of ingredients for each participant of the meal to purchase with a monetary amount to go with it or for a participant of the meal to claim ownership of if they happen to have said ingredient already. 

-----

#### Domain Objects:
 * Ingredient: {name, Ingredient Type, unit-cost}
 * Recipe: {Ingredients: ratio}
 * Stash: {UserID, Ingredient list + amount}
 * Meal: {Recipe, Date, Contacts & Contact ingredient responsibilities, Place, Discussion}

#### User Types:
 * Admin user: self-explanatory
 * Observer user: any un-signed-in user (give user a localized preview of what signed in users can do)
 * Regular user: signed in users may share Recipes and Meals with their contacts and delegate responsibilities to contacts who have said that they will be coming to a meal.

#### User Goals:

 * ##### Admin users: 
   + View pages not yet publicly released (i.e. beta pages).
   + Create Alerts for all users to see on the next opening of the app.
   + Write and publish posts to an Updates page that all users may visit.
   + Edit all data in user pages.
 * ##### Observer users:
   + Get an understanding of how the website would work if they were logged in.
   + Log in to an account.
   + Register for an account.
 * ##### Regular users (Essentially two user roles as they may be an owner or a contributor to a meal and can see/may only perform certain actions based off of what type of user they are in relation to the meal being viewed):
   + Create Recipes.
   + Register/add owned ingredients.
   + Share recipes with friends/contacts.
   + Share Meal Invites with friends/contacts.
   + Accept Meal Invites.
   + Claim ingredients in a recipe as owned/contributing.

#### User-User relationships:

 * ##### Admin users: 
   + Admins share all relationships with regular users.
 * ##### Observer users:
   + No relationships until signed in.
 * ##### Regular users:
   + Regular User -> Regular User (contact invitation)
   + Regular User <-> Regular User (contacts)
   + Regular User -> Regular User (Transparent Contact: can see user's Ingredient Stash)

#### User-Object relationships:

 * ##### Admin users: 
   + Admin users may create and have ownership over updates posted to the updates page
 * ##### Observer users:
   + May create temporary meals that will not be stored past page-refresh in a demo-app
   + ^ The above creates all regular user-object relationships without a backend
 * ##### Regular users:
   + User -> Ingredient (users have a list of commonly used ingredients associated with them for autocomplete purposes)
   + User <-> Stash
   + User -> Recipe (users have a list of commonly used Recipes associated with them for autocomplete purposes)
   + User <-> Meal (Ownership)
   + User -> Meal (Shared in meal)
   + User <-> Meal (Accepted meal)
   + User -> Meal:Ingredient (suggested ownership of ingredient of meal)
   + User <-> Meal:Ingredient (Responsibility for ingredient quantity of meal)
#### Object-Object relationships

 * ##### Ingredient: 
   + Ingredient <-> Recipe 
   + Ingredient <-> Stash
 * ##### Recipe:
   + Ingredient <-> Recipe 
   + Recipe <-> Meal
 * ##### Stash:
   + Ingredient <-> Stash
 * ##### Meal:
   + Recipe <-> Meal
   + Meal <-> Discussion (discussion is a comment thread under a meal regarding logistics)

API's usage ideas: Autocomplete recipe and ingredient information using https://www.programmableweb.com/api/food Spoontacular. Integrate Google Contacts to allow users to invite people from their google contacts list to the app to be their app-contacts.