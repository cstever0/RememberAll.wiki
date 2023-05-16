
![Updated Schema 2](https://github.com/cstever0/RememberAll/assets/117415433/731fdd4f-8837-4c39-8212-989f57a41fc5)


# Backend Routes

## Users

`GET /api/users`
  * Returns the information for all users

`GET /api/users/:id`
  * Returns the information of the user with the specified id

## Sessions

`GET /api/auth`
  * Returns the information for the current user

`POST /api/auth/signup`
  * Creates a new user account

`POST /api/auth/login`
  * Logs in the user

`DELETE /api/auth`
  * Logs out the current user

## Tasks

`GET /api/tasks`
  * Returns the information for all tasks

`POST /api/tasks`
  * creates a new task

`GET /api/tasks/:id`
  * Returns the information for a task specified by id

`PUT /api/tasks/:id`
  * Edits the information of one task specified by id

`DELETE /api/tasks/:id`
  * Deletes the task with a specific id

## Projects

`GET /api/projects`
  * Returns the information for all projects

`POST /api/projects`
  * Creates a new project

`GET /api/projects/:id`
  * Returns the information for a project specified by id

`PUT /api/projects/:id`
  * Edits the information for a project specified by id

`DELETE /api/projects/:id`
  * Deletes the project with a given id

