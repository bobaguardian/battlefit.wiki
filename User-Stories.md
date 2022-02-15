# User Stories


### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, password, and optionally add a profile image
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

### Login
 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my email and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password


### Demo User
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
           * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	 * While on any page of the site:
		 * I can log out of my account and be redirected to the splash page.
			 * So that I can easily log out to keep my information secure.


### Exercises
* C: As a logged in user, I want to see an add exercise button
  * Upon clicking the button, I want to see a form to enter details for that exercise: name, muscle group, description (optional), image (optional)
  * Upon submission, I should be able to see my new exercises added to the list of exercises organized by muscle group and an alert saying it was added
    * So that I can add a custom exercise that I do not see in the list of exercises already

* R: As a logged in user, I want to see a list of exercises organized by muscle groups
  * Upon clicking the exercises link on the navigation bar, I want to see a list of exercises
  * Upon clicking on a specific exercise, I want a modal to pop up of that exercise's details

* U: As a logged in user, I want to be able to update exercises that I've created.
  * Upon clicking the exercises link on the navigation bar, I want to see a list of exercises
  * I want to be able to see an edit button on specific exercises that I've created.
    * Upon clicking the edit button, I want to see a popup modal of a prefilled form for me to edit the exercise
       * So that I can make changes to the custom exercise I created earlier.

* D: As a logged in user, I want to see a remove button next to each of my exercises
  * Upon clicking the button, and submitting a confirmation, I should see that the exercise was removed from the list of exercises
    * So that I can remove exercises I no longer need

### Logs
* C: As a logged in user, I want to see an add a log button so that I can add an exercise log for that day
  * Upon clicking the button, I want to see a form to enter details for the log: select an exercise and unit, comment (optional), image (optional), date (optional, default=today)
  * Upon submission, I should be able to see my new log added to the list of logs
    * So that I can add a log record to keep track of what exercises I did for that day.
  * Upon a failed submission, I would like to see exactly what I need to fix in the form fields.


* R: As a logged in user, I want to see a list of logs of exercises I've done
  * Upon clicking logs link on the navigation bar, I want to see a list of exercises ordered by most recent date
  * Upon clicking on a specific log, I want a modal to pop up of that log's details

* U: As a logged in user, I want to be able to update logs that I've created.
  * Upon clicking the logs link on the navigation bar, I want to see a list of my logs
  * I want to be able to see an edit button next to each log.
    * Upon clicking the edit button, I want to see a popup modal of a prefilled form for me to edit the log
       * So that I can make changes to the logs I created earlier.

* D: As a logged in user, I want to be able to delete my logs
  * Upon clicking the logs link on the navigation bar, I want to see a delete button next to each log
  * Upon clicking the button, and submitting a confirmation, I should see that the log was removed from the list of logs
    * So that I can remove logs that I've made before.

# BONUS

## Friends

## Battles

## Monster Dex