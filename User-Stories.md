# Sign Up
As a user without a profile, I want to be able to create an account via a form, so that I can have full access to the website.

## Questions

### How does a user create an account?
* User will enter a username, email address, and password to create an account

### Will we confirm their password when they sign up?
* User will need to re-enter their password in a "confirm password" field

### What routes should we use for account creation?
- Sign up route will be "/login"

### Where should the user be redirected after account creation?
- User will be redirected to the the home page at "/"

### Will we allow OAuth authentication via a third party?
- Not yet -- maybe in a future story

### What happens if the username already exists in the database?
- Display the message "Username is already in use. Please try again."

### What happens if the email address already exists in the database?
- Display the message "Email address is already in use. Please try again."

### Should this story include allowing a user to reset their password?
- Not yet -- maybe in a future story

### Should logging in use session-based or use token-based authentication?
- We will use token-based auth for now

## Acceptance Criteria
### Given that I'm a new user and
* When I'm on the /login route
* Then there will be a create account form with a username, email and password field and a "Sign Up" button to submit the form.

### When I try to fill out the form with a duplicate username and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message displaying "Username is already in use. Please try again."

### When I try to fill out the form with a duplicate email and press Enter or press the "Sign Up" button
* Then at the top of the form, I will see a red message displaying "Email is already in use. Please try again."

### When I try to fill out the form with a valid username, email, and password and press Enter or press the "Sign Up" button
* Then I will be redirected to the homepage at "/"

### Given that I am a logged-in new user
* When I refresh the homepage at the / route
* Then I will still be logged in

### Given that I am a logged-out new user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route



# Log In
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
### Will the user enter a username or an email address to login?
* User will login via email and password

### What routes should we use for login?
* User will login via /login route

### Where should the user be redirected after login?
* User will be redirected to the "/" homepage

### Will we allow OAuth authentication via a third party?
Not yet -- maybe in a future story

### What happens if the user doesn't exist yet?
* Display the message Invalid Login :( please try again.

### What happens if the user enters the wrong password?
* Display the message Invalid Login :( please try again.

### Should this story include allowing a user to reset their password?
* Not yet -- maybe in a future story

### Should logging in use session-based or use token-based authentication?
* We will use token-based auth for now

## Acceptance Criteria
### Given that I'm a logged-out user and
* When I'm on the /login route
* Then there will be a login form with an email and password field and a "Login" button to submit the form.

### When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

### When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.

### When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
* Then I will be redirected to the homepage at the / route.

### Given that I am a logged-in user
* When I refresh the homepage at the / route
* Then I will still be logged in

### Given that I am a logged-out user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route



# Demo User
As a first-time user who just wants to demo GoodGames, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access GoodGames without having to go through the trouble of creating a new account.
## Questions
### Will the user be able to have access the site without creating an account?
* Users can click on demo login button to access site without creating an account.
### Will the demo user have all functionality of a normal, logged in user?
* Users will be able to interact with the site as a normal, logged in user would.

## Acceptance Criteria
### Given that I am a user without an account and want to access GoodGames.com 
* When I am redirected to the login page
* Then I will be able to click on the "Demo User" button to access the site without creating an account.
### Given that I am a demo user and have logged in as a demo user
* When I try to do everything that a normal user can do
* Then I will be able to complete those actions.



# Logout
As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.
## Questions
### Will users be able to log out anywhere on the site?
* Users will be able to logout along any route via a button in the navigation bar.
### How will the user be able to logout successfully?
* Users will be have the ability to click on a button in the navigation bar to successfully log out.
### Where will the user be redirected after they have logged out?
* Users will be redirected to the login page on the "/login" route 

## Acceptance Criteria
### Given that I am a logged-in user and 
* When I am on any route and want to log out of my account 
* Then there will be a navigation bar with a log out button
### When I click on the logout button
* Then I will be redirected to the "/login" route and successfully logged out of my account.



# See All Games
As a logged-in user, I want to be able to see all of the games and their user ratings in a grid on the homepage, so that I can see all games on GoodGames and how other users have rated them.

## Questions
### Where would a user go to see all games?
* User would go to the "/" route to see a grid of all games.

### If a user is not already at the "/" route, how would they see all games?
* User would click on "See All Games" button in nav bar to redirect to "/" (home page).

### How are all of the games presented to the user?
* The games at the "/" route will be presented in a grid



# View User Profile
As a logged-in user, I want to be able to view my customized profile information, so that I can see all games that I have played and their statuses.

## Questions
### Where can a user go to view their profile information from any path?
* Users can click on a "My Account" button in the nav bar on any page and be redirected to "/account/:id"

### Where can a user see their current shelves/game statuses?
* Users will have a preview grid on their profile page to display played, currently playing, and want to play columns with games for each underneath each column header.
* Users can click on each shelf to redirect them to the respecitve shelf page/path.



# Edit User Shelves
As a logged-in user, I want to be able to edit my shelves, so that I can update games that I have played and their statuses.

## Questions
### How does a user add games to their shelves?
* Users will navigate to a game profile they want to add and click on a dropdown menu to choose which shelf they want to add the game to.

### How does a user delete games from their shelves?
* Users, while on their profile page, can click on the shelf page that they want to edit where they can click on a delete button.

### How does a user move the game from one shelf to another?
* Users, while on their profile page, can click on the shelf page that they want to edit where they can click on the shelf column dropdown and select the new shelf to move the game.



# Add a Game Rating
As a logged-in user that is at a game profile page, I want to vote, so that I can recommend or not recommend a game to other users.

## Questions
### How would a user give a rating to a game?
* Users would click on a "yes would recommend" or "no would not recommend" button on the game profile page.



# View Ratings Given
As logged-in user, I want to be able to see the overall rating for a game, so that I know how others feel about a game.

## Questions
### How would a user view a game rating?
* On the home page "/", all games will have their rating next to their title.
* On a game profile page, the game rating will be present next to the game title.



# Edit/Delete Ratings
As a logged-in user, I want to be able to edit/remove my rating from a game, so my rating changes or does not show up anymore.

## Questions
### How would a user edit/delete their rating?
* On either the home or game profile page, user will be able to toggle their yes/no vote to be unclicked.



# Add a Game Comment
As a logged-in user that is at a game profile page, I want to be able to add a comment, so that I can share my thoughts and opinions on the game.

## Question
### How would a user create a comment?
* Users can add their comment into a text box on the game profile page, and click on the "add comment" button to have their comment posted.



# View Game Comments
As a logged-in user, I want to be able to view all comments for that game.

## Questions
### Where would a user view the comments for a given game?
* Users can navigate to the game profile, and will be able to see a preview of the most recent comments on the game profile page
* Users can navigate to the game profile, and can click a button to view all comments at /games/id/comments

### Where would a user view all of their comments for any game?
* Users will be able to click a button in the nav bar to bring them to their "My Comments" page.



# Edit or Remove Game Comment
As a logged-in user current at their "My Comments" page, I want to be able to click on a button, so that I am able to edit or remove the comments I have given.

## Questions
### How would a user remove a comment?
* Users can click on a "Delete Comment" button next to each comment they have made to remove it.

### How would a user edit a given comment?
* Users will see an edit button for each comment that when clicked, displays a form box to edit the content of their existing comment.
