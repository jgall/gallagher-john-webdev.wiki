My project is a Meal Planning WebApp. The majority of it is fairly self-intuitive to use in my opinion but below are some detailed instructions on how to do some basic tasks. 

-------------
My website has a full-fledged contact area that houses three different user-user relationships. (outgoing contact request, incoming contact request, and existing contacts)


#### A user related to another user,

Sign in via google (or to any other user i.e. alice). Go to profile via top right corner if necessary. Click manage contacts button. Add another contact by typing their username into the add contact box (i.e. bob). Go back to profile and sign out. Sign in as bob and accept the contact request by similar steps. 


#### A user searches for list of domain objects that match a criteria, 
As a signed in user go to the home page and search for a recipe in the top of the page. 


#### A user views details of a particular domain object listed in the search results,
Click on any result from the previous step (click the image).

#### A user views all domain objects related to the user, 

A user may go to their profile and then click the manage stash button to view/update/manage the ingredients that they have listed as owned. 

Users may also see their planned meals on the home page. 

#### A user views all other users related to the user,

Contact page via first step. 

#### A user related to a domain object,

Once bob has added alice back as a contact, when you create a meal you will see that your contacts populate in the contact input box selection. If you select bob from alice's screen (or alice from bob's) the meal will show up for both people and editing will effect both users screens. 

#### A domain object related to another domain object, 

Ingredients as listed in the user stash are the same mongo ingredients listed in recipes when searched for. Users can use this to plan which recipes they can make with the ingredients that they own at home. 

#### additional user role: if you sign in as bob, you will notice that he has an additional button in his profile that lets him create recipes

#### An admin creates a user

go to alice user profile -> click admin page button -> click user link in type selection -> click create under operation selection. Enter the information of the user you wish to create in the form of JSON. 

#### An admin lists all users

go to alice user profile -> click admin page button -> click user link in type selection -> click read under operation selection. Enter the information of the user you wish to create in the form of JSON. 

#### An admin edits/updates a particular user

go to alice user profile -> click admin page button -> click user link in type selection -> click update under operation selection. Enter the information of the user you wish to create in the form of JSON. 

#### An admin removes a user

go to alice user profile -> click admin page button -> click user link in type selection -> click delete under operation selection. Enter the ID of the user you wish to delete 