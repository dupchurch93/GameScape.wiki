## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route



## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access GoodCooks**.

### Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo GoodCooks**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access GoodCooks without having to go through
the trouble of creating a new account**.

...Questions and Acceptance Criteria

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

...Questions and Acceptance Criteria

## See all the Recipes

As a **logged-in user**, I want to **see all the recipes in GoodCooks**, so that I can **view individual recipes, rate recipes, and save recipes**.

### Questions
- Will the user need to be logged in to see the recipes?
  - Users can see recipes whether logged in or logged out
- What routes should we use for viewing all the recipes?
  - User will view all recipes at the `/recipes` route
- What will happen when the user clicks on a recipe?
  - User will be directed to the `recipe/:id` route for the recipe
- What happens when the user saves the recipe?
  - The recipe is added the `To Cook` cupboard
- What route will this call when the user saves the recipe?
  - This will call the `POST /api/recipes/:id/cupboard/toCook` route
- What happens if the recipe is already saved in the `To Cook` or `Cooked` cupboards?
  - The button would display which cupboard was already located and display a drop down if they wished to change it
- What happens when the user leaves a rating for a recipe?
  - The recipe will have a rating added to it for the number of stars the user clicks
- What route will this call when the user rates the recipe?
  - This will call the `POST /api/recipes/:id/ratings/` route
- What happens if the has already rated the recipe?
  - The user's current rating will be displayed next to the recipe and they can edit it if they choose to

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/recipes` route
   - **Then** there will be recipes to view, but I will not be able to rate or save recipes.
2. **When** I click on a recipe link
   - **Then** I will be redicted to that recipe's page of route `/recipes/:id`.
3. **When** I try to save or rate a recipe
   - **Then** there will be a popup message that say `Please login or sign up in order to save or rate recipes`.
3. **Given** that I am a user that is logged in
   - **When** I click on a recipe link
   - **Then** I will be redicted to that recipe's page of route `/recipes/:id`.
4. **When** I try to save a recipe
   - **Then** I will be redicted to that recipe's page of route `/recipes/:id`.

## Add recipe to a Cupboard
As a user, I want to be able to add a recipe to my cupboard.

### Questions
- Will the the user need to be logged in to see their cupboards?
  - Yes
- How many cupboards will a user have?
  - The user will have 3 cupboards: cooked, uncooked, favorited
- How can a user add a cupboard?
  - The user will just need to push a button that says something along the lines of "Add to Cupboard".

### Acceptance Criteria

1. **Given** that I'm a **logged-in user**, and
   - **When** I'm on the  route `/recipes/:id`
   - **Then** there will be a button to add the recipe to a cupboard
1
## Delete recipe from a Cupboard
As a **logged-in user**, I want to be able to delete a recipe to my cupboard.

### Questions
- What routes should use to add recipes to a cupboard?
  - adding later
- Is this action recoverable?
  - yes, recipes can be added back to a users cupboard

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
   - **When** I'm on the  route `GET /cupboards/:id`
   - **Then** there will be a button to delete the recipe from a cupboard

## Create a Rating

As a **logged-in user**, I want to **create a rating via a form at the bottom of the
recipe page**, so that I can **tell others my thoughts on the recipe**.

### Questions

- Will the user need to provide a star rating and a text rating?
  - No. Only a star rating is required. The user may leave the text field blank.
- How can a user leave a rating?
  - The user can leave just a star rating by clicking the stars below each recipe, or leave a full review.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
   - **When** I'm on the `/recipes/:id` route
   - **Then** there will be five empty stars to give a rating and/or a button to submit a full review.
2. **When** I try to leave a review without providing a star rating
   - **Then** at the top of the form, I will see a red message
     `A star rating is required to submit a rating.`
3. **Given** that I have already left a review on a recipe
    **When** I try to update the review and
    **When** I am on the `/recipes/:id/ratings`
      - **Then** I will see an edit button that reads
        `Edit your rating.`

## Edit a Rating

As a **logged-in user**, I want to **be able to edit my own rating that I created
and show others that I edited it**, so that I can **better convey my thoughts
and let others know that my thoughts may have changed**.

As a **logged-in user**, I want to **see if ratings that other users made have
been edited**, so that I can **see if there was a difference in their original
rating**.

  ### Questions

  - What if the user already has a review written?
    - A user can update their star rating and written review.
  - What if the user has a star rating but no text rating?
    - A user may update their rating, which includes adding text.
  - What is the user deletes all their text?
    - A user can remove their text review
  - What if a user wants to remove their star rating?
    - A star rating is required; if the user wants to remove the star rating they must
      delete their rating entirely.

  ### Acceptance Criteria

    1. **Given** that I'm a user who is logged in and
      - **When** I'm on the `/recipes/:id/ratings` route
      - **Then** there will be my previous star rating displayed under the recipe.
    2. **When** I try to change my star rating on the recipe
      - **Then** I will see the star rating change in the UI as I hover
          over the new score and
        **Then** I will see a success message
        `Star rating updated.`
    3. **Given** that I have already left a review on a recipe
        **When** I am on the `/recipes/:id` or `/profile/ratings`
        **When** I want to edit my rating
          - **Then** I will see an edit button that reads
            `Edit your rating.`
    4. **Given** that I have already left a review on a recipe
        **When** I am on the `/recipes/:id` or `/profile/ratings`
        **When** I have submitted my updated rating
          - **Then** I will see my rating successfully updated with an edited flag and the message
            `Rating sucessfully updated.` or an `error`

## Delete a Rating

As a **logged-in user**, I want to **be able to delete my own rating**, so that I
can **retract my thoughts from the rest of the users so none of the users in
GoodCooks can see it anymore, including myself**.

 ### Questions

  - What if a user wants to remove only their star rating?
    - A star rating is required; if the user wants to remove the star rating they must
      delete their rating entirely.
  - Is this action recoverable?
    - No, this action is permanent, and the

## Save a Recipe to a Cupboard

As a **logged-in user**, I want to **be able to like a recipe**, so that I
can **convey my appreciation for a recipe to all other users**.

...Questions and Acceptance Criteria

## Move a Recipe to another Cupboard

As a **logged-in user**, I want to **be able to like a recipe**, so that I
can **convey my appreciation for a recipe to all other users**.

...Questions and Acceptance Criteria

## Favorite a Recipe

As a **logged-in user**, I want to **mark a recipe as favorite**, so that I
can **mark this as a good recipe and one to use at a later date**.

- What happens when the user clicks the favorite button?
  - The recipe is marked as a favorite and saved in the `saved` cupboard
- What happens if the recipe is already in the `saved` cupboard?
  - The recipe is updated to show favorited as true


## Unfavorite a Recipe

As a **logged-in user**, I want to **be unfavorite a recipe**, so that I
can **retract my appreciation for a recipe and no longer see the recipe listed under my favorites cupboard**.

### Questions

- What if the user unfavorites a recipe that is saved in another cupboard?
  - The user can still view the unfavorited recipe in those cupboards.
- What if the user wants to re-add the recipe to favorites?
  - The button changes to mark the recipe as a favorite again after unfavorite is clicked.
- What is the user unfavorites all their recipes?
  - The user's favorited cupboard will be empty.

### Acceptance Criteria

1. **Given** that I'm a user who is logged in and
    - **When** I'm on the `/cupboards/favorited` route
    - **Then** there will be a button to unfavorite the recipe next to each recipe.
    - **When** I try to unfavorit the recipe
    - **Then** I will see the unfavorite button change back to mark as favorite.
3. **Given** that I have deleted all recipes from the favorited cupboard and navigate back to it
    - **When** I am on the `/cupboards/favorited`
    - **Then** I will see a message that states to favorite recipes to add to this cupboard.

## User Profile Page

As a **logged-in user**, I want to **be able to see all the recipes that I
created**, so that I can **browse through all my thoughts I shared with the
other users on GoodCooks**.


### Questions

- What will the user have access to from his homepage?
  - The user will see his cupboards, a few random random recipes to try, and other cooking related news.
- What cupboards will the user see?
  - The user will have links to the 4 default cupboards: all saved recipes, cooked recipes, uncooked recipes, and favorited recipes.
- What recipes will the user see upon logging in?
  - The user will see 4 random recipes to try out when logging in. These change upon refresh.
- What if the user wants to logout?
  - The user will have a logout button on the navbar should they wish to log out.
- What route is the homepage using?
  - The homepage uses the '/' root directory. If the user is not logged in then this will just contain the random recipes to try withou the ability to add them to cupboards or rate.

### Acceptance Criteria

1. **Given** that I'm a logged-in user and
   - **When** I'm on the `/` route
   - **Then** I will see all my cupboards, recipes, and cooking news.
2. **When** I click on any of my cupboard links
   - **Then** I will be sent to the corresponding `/cupboards` route.
3. **When** I view the recipes section of the home page
   - **Then** I will see 4 random recipes with the ability to go to their page, save them, or rate them.
4. **When** I click on the logout button
   - **Then** I will be logged out and shown the homepage again without the welcome user message and access to cupboards or rating/saving recipes.
