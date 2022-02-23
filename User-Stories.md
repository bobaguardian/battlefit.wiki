# Users
## Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, password, and optionally add a profile image
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

## Login
 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my email and password
            * I would like the website to log me in and redirect me to the home dashboard page which by default is a list of exercises by muscle group
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password


## Demo User
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
           * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
 * As a logged in user, I want to log out via an easy to find log out button on the side panel.
	 * While on any page of the site:
		 * I can log out of my account and be redirected to the splash page.
			 * So that I can easily log out to keep my information secure.


# Exercises
* C: As a logged in user, I want to see an add exercise button on the `/exercises` and My Exercises page.
  * Upon clicking the button, I want to see a form to enter details for that exercise: name, muscle group, description (optional), image (optional)
  * Upon submission, I should be able to see my new exercises added to the list of exercises on the My Exercises page.
    * So that I can add a custom exercise that I do not see in the list of exercises already

* R: As a logged in user, I want to see a list of exercises organized by muscle groups
  * Upon clicking the exercises link on the navigation bar, I want to see a grid of muscle groups 
    * Upon clicking on a muscle group, I want to be redirected to a page listing the exercises belonging to that muscle group.
      * So that I can browse exercises by the muscle groups
  * I also want to see a My Exercises button on the side panel.
    * Upon clicking the button, I want to be redirected to a page displaying exercises I created
    * So that I can easily see the exercises I've created
  * I can access another user's exercises by adding "/users/:id" to the URL
    * So that I can see a list of another user's exercises
    * If that user doesn't exist, I want to be redirected to a 404 error page with a way to return to the home page

* U: As a logged in user, I want to be able to update exercises that I've created.
  * I want to be able to see an edit button on specific exercises that I've created on the `/exercises` and My Exercises page.
    * Upon clicking the edit button, I want to see a popup modal of a prefilled form for me to edit the exercise
       * Upon successful submission of the form, I want to be redirected to My Exercises and see my updated exercise in the list
         * So that I can make changes to the custom exercise I created earlier.

* D: As a logged in user, I want to see a remove button next to each of my exercises on the `/exercises` and My Exercises page.
  * Upon clicking the button, I should see that the exercise was removed from the list of exercises
    * So that I can remove exercises I no longer need

# Logs
* C: As a logged in user, I want to see an add a log button next to each exercise so that I can add a log for that exercise
  * Upon clicking the button, I want to see a form to enter details for the log: specify a unit type and enter a unit count, comment (optional), image (optional), date (optional, default=today)
  * Upon submission, I should be able to see my new log added to the list of logs on `/logs`
    * So that I can add a log record to keep track of what exercises I did.
  * Upon a failed submission, I would like to see exactly what I need to fix in the form fields.


* R: As a logged in user, I want to see a list of logs of exercises I've done on the `/logs` page.
  * Upon clicking logs link on the navigation bar, I want to see a list of exercises ordered by most recent date
    * So that I can read previous logs that I've submitted.

* U: As a logged in user, I want to be able to update logs that I've created.
  * Upon clicking the logs link on the navigation bar, I want to see a list of my logs
  * I want to be able to see an edit button next to each log.
    * Upon clicking the edit button, I want to see a popup modal of a prefilled form for me to edit the log
       * So that I can make changes to the logs I created earlier.

* D: As a logged in user, I want to be able to delete my logs
  * Upon clicking the logs link on the navigation bar, I want to see a delete button next to each log
  * Upon clicking the button, I should see that the log was removed from the list of logs
    * So that I can remove logs I no longer want.


# Battles
* C: As a logged in user, I want to battle a monster by exercising.
  * I should see a Battle link on the navigation bar and upon clicking it be redirected to the `/battle` page.
  * On this page, I want to be able to generate a new battle with the click of a button
    * So that I can start a battle with a new random monster.

* R: As a logged in user, I want to see my current battle by clicking on the Battle link in the navigation bar.
  * On this page, I want to see the monster I'm battling, it's HP and a list of exercises I need to complete.
    * So that I know what monster I'm fighting, how much health it has left, and what exercises left I need to do in order to defeat the monster.

* U: As a logged in user, I want to be able to deal damage to the monster I'm battling
  * On the battle page, I want to see exercises that I can log in order to deal damage.
  * Upon submitting a log for each exercise, I want to see the HP of the monster decrease.
    * So that I can deal damage to the monster
    * Once the HP of the monster hits 0, I want to see a victory message indicating I've defeated the monster, and a generate battle button to battle another monster
       * So that I can defeat the monster and have the option to fight another monster.


# Monster Dex
* R: As a logged in user, I want to see all the monsters I've encountered in my battles.
  * I want to see a Monster Dex button on the side panel that should redirect me to `/monster-dex`
  * On this page, I want to see all the monsters I've encountered.
    * Upon clicking on a specific monster, I want to be redirected to a Monster details page displaying the Monster's name, image, number, level, and description
      * So that I can read information about the monster I've encountered
      * I also want to be able to see a list of battle records that I have with the specific monster
        * So that I can see the dates I've encountered and defeated that monster. 


# BONUS

## Friends
