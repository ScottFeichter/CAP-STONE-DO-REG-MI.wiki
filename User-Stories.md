# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Departments

### Create employee departments and academic departments

* As a logged in user, I want to be able to post new employee departments and academic departements.
  * When I'm on the `/new-employeeDepartment` or `/new-academicDepartment` page:
    * I can create and submit a new employment department or new academic department.
      * So that I can expand the categories for employees and teachers.

### Viewing employee departments and academic departments

* As a logged in user, I want to be able to view a selection of all employee departments or academic departments.
  * When I'm on the `/employeeDepartments` or `/academicDepartments` page:
    * I can view the ten most recently posted employeeDepartments or academicDepartments.
      * So that I can read and understand how employees and academics are categorized.

* As a logged in user, I want to be able to view a specific department and its associated employees or teachers.
  * When I'm on the `/employeeDepartments/:id` or `/academicDepartments/:id`page:
    * I can view the description of the department and it's members.
      * So that I can read and understand the nature of these departments.

### Updating employee departments and academic departments

* As a logged in user, I want to be able to edit my employeeDepartments or academicDepartments by clicking an Edit button associated with the department.
  * When I'm on the `/employeeDepartments`, `/employeeDepartments/:id`, or `/academicDepartments`, `/academicDepartments/:id` pages:
    * I can click "Edit" to make permanent changes to employeeDepartments or academicDepartments I have posted.
      * So that I can fix any errors I make in my employeeDepartments or academicDepartments.

### Deleting employee departments and academic departments

* As a logged in user, I want to be able to delete my employeeDepartments or academicDepartments by clicking a Delete button associated with the department.
  * When I'm on the `/employeeDepartments` or `/academicDepartments/`:
    * I can click "Delete" to permanently delete a department I have posted.
      * So that when I realize the department is no longer needed I can delete it.

## Employees including admins, staffs, and teachers

### Create employees including admins, staffs, and teachers

* As a logged in user, I want to be able to post new Employees including admins, staffs, and teachers.
  * For example when I'm on the `/admins` page:
    * I should be able to click on the "create admin" button.
    * I can configure and submit a new admin to the admins table.
    * So that I can organize employees groupings such as admins, staffs, and teachers to my liking.

### Viewing employees including admins, staffs, and teachers

* As a logged in user, I want to be able to view a selection of the most recent Employees including admins, staffs, and teachers on a FauxTweet.
  * For example, when I'm on the `/staffs` page:
    * I can view the ten most recently posted staff employees.
      * So that I can read and examine who belongs to this list and make changes as needed.

### Updating employees including admins, staffs, and teachers

* As a logged in user, I want to be able to edit my Employees including admins, staffs, and teachers by clicking an Edit button associated with the FauxTweet.
  * When I'm on the `/teachers/:id` page:
    * I can click "Edit" to make permanent changes to a teacher that I have posted.
      * So that I can fix any errors I make in my Employees tables including admins, staffs, and teachers.

### Deleting employees including admins, staffs, and teachers

* As a logged in user, I want to be able to delete admins, staffs, or teachers by clicking a Delete button associated with the employee.
  * When I'm on the `/staffs/:id` page:
    * I can click "Delete" to permanently delete a previously posted staff.
      * So that when an staff member is no longer with the organization we can remove them from the list.
