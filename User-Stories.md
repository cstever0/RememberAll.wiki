# Users

## Sign Up

* New users will be able to create a user account with the sign up form
  * The `/signup` form will have:
    * Input fields to enter an Email, Username, a Password and Confirm Password
    * Should log the user in on successful account creation
  * Invalid data will include:
    * Emails must be a valid email
    * Usernames or Emails that are not unique

## Log In

* Users that have an existing account can log in to their account through the log in form
  * The `/login` from will have:
    * Input fields for email and password
    * Should log the user in on successful submission
  * Invalid data will include:
    * any email that does not have an associated user account
    * any email/password combination that do not match the user's stored credentials

## Demo User

* Any new visitor will have access to a provided demo user to explore the the site's functionality

## Log Out

* Any user that is currently logged in to their account will have access to the `/logout` button
  * On a successful submission the user will be logged out of their account and redirected to the landing page

# Tasks

## Create Tasks

* A logged in user will be able to create tasks that they wish to keep track of or schedule
  * While on the Tasks page the user will have the access to the create a task form
  * The Create Task Form will have:
    * Input fields for a Name, Description, and Scheduled Time
    * A submission button to create the task
    * A cancel button to abort creating a new task
* Once a task is created the user should be redirected to a list of all their tasks

## Update Tasks

* A task that has been created by the currently logged in user can be updated through the `/edit` task form
  * The edit task form will have the same fields as the create task form
    * The difference should be that the edit task form is populated with the already created tasks information to update

## Delete Tasks

* A task that has been created by the currently logged in user can be removed through the `/delete` task form
  * The delete task form should allow the user to remove a completed task from their list of tasks
  * The user should also be able to delete any upcoming/past tasks they no longer wish to keep track of

# Projects

## Create Projects

* A logged in user can create Projects to better organize related tasks
  * While on the Projects Page the user will be able to see a list of the Projects they have created
  * The user will also have access to the `/new` project form:
    * Like the other create forms it will have an input field for name
    * There will also be the confirm and cancel creation submission buttons
* A successful Project Creation should direct the user to the new created Projects Page

## Updating Projects

* A project that has been created by the user can be updated using the `/edit` project form
  * The `/edit` project form will have the same input fields and buttons as the create project fields
    * Like the edit task form this form will have the previously populated information
* A project will also have a the ability to add a task to the project
  * This will allow the user to keep track of multiple tasks that may be related to one Project
  * The user will also be able to remove any tasks they no longer wish to include in the Project

## Deleting Projects

* A project that has been created by the user can be deleted using the `/delete` project form
  * The delete project form should allow the user to delete any projects they may have completed or no longer wish to track
  * The delete project form should not delete any uncompleted tasks that may have been assigned to the project