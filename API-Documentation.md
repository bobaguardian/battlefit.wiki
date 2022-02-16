This web app uses the following API routes.

# Exercises
* Any user can see a list of all exercises and exercises organized by muscle group
  * `GET /api/exercises`
  * `GET /api/exercises/:muscleGroup`
* A logged in user may add, edit, or delete their own exercise
  * `POST /api/exercises`
  * `PUT /api/exercises/:exerciseId`
  * `DELETE /api/exercises/:exerciseId`
* Any user can see a list of exercises created by a specific user
  * `GET /api/users/:userId/exercises`

## Logs
* A logged in user may get, add, edit, and delete their logs.
  * `GET /api/logs`
  * `POST /api/logs`
  * `PUT /api/logs/:logId`
  * `DELETE /api/logs/:logId`

