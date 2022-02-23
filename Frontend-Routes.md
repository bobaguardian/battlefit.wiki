# User-facing routes

## if user session does not exist
### `/`
* Splash page for logged out user
* Displays log in and sign up buttons that open modals


## if user session exists
### `/exercises` and `/`
* List of muscle groups

### `/exercises/:muscleGroup`
* List of exercises in that specified muscle group

### `/logs`
* List of user's logs organized by date (most recent)

### `/battle`
* The battle page where a user can participate in battling a monster

### `/users/:id`
* A list of exercises of that specified user

### `/monster-dex`
* A list of all monsters the logged in user has encountered

### `/monsters/:id`
* The monster detail page of a monster a user has encountered with a list of battle records
* If a user tries to go to a monster they haven't encountered, they're redirected to a 404 page



