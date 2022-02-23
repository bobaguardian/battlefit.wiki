This web app uses the following API routes.

# Exercises
* Any user can see a list of all exercises and exercises organized by muscle group
  * `GET /api/exercises`
  * `GET /api/exercises/:muscleGroup`
* A logged in user may add, edit, or delete their own exercise
  * `POST /api/exercises`
  * `PUT /api/exercises/:exerciseId`
  * `DELETE /api/exercises/:exerciseId`
* A logged in user can see a list of exercises created by a any specific user
  * `GET /api/users/:userId/exercises`

## Logs
* A logged in user may get, add, edit, and delete their logs.
  * `GET /api/logs`
  * `POST /api/logs`
  * `PUT /api/logs/:logId`
  * `DELETE /api/logs/:logId`

## Muscle Groups
* Any user can see a list of all muscle groups on the site
  * `GET /api/muscles`

## Battles
* A logged in user can create, and update their battles
  * `POST /api/battles/` - to generate a battle with a random monster with random exercises (from default and user exercises)
  * `DELETE /api/battles/:battleId/exercises/:exerciseId` - to remove an exercise from a battle
  * `PUT /api/battles/:battleId` - to update the defeated attribute on a battle to True

## Monsters
* Any user can see all the monsters on the site
  * `GET /api/monsters`

