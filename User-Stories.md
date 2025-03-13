# User Stories

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a login link in the nav bar.
  * When I'm on the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
      * Once logged in, I want to land on the '/home' page to posted properties.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
* As unregistered user, I want to click a "Sign up" link that directs me to the signup modal


### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form modal.
    * When I'm on the signup modal:
        * I will use a signup form presented on the signup modal.
        * When the modal loads, I will see a form:
            * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
            * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
            * Once logged in, i want to land on the "/home" page
            * I would also like an interactive demo of how the site works
        * When I enter invalid data on the sign-up form:
            * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
* As a registered and unauthorized user, I want to click a "log in" link that directs me to the login modal.


### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the sign-up or log-in modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user, with a dummy property already listed.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged in user, I want to click an easy to find logout button via the navigation bar
  * While on any page of the site:
    * I can log out of my account and be redirected to the '/home'.
      * So that I can easily log out to keep my information secure.

## Spot Details
### View Spot Details
* As a logged in user, I can view a dedicated spot details page at '/spots/:spotId"
    * While on a spots's id page:
        * I can read a description of the spot
        * I can see key spot details
        * I can view the spot's picture

## Creating a Spot
* As a logged in user, I can click on the "Create a New Spot" link from the nav bar, or button (if I don't have any spots) after clicking the "Manage Spots" link on the nav bar
* After clicking on the "Create a New Spot" link/button, I will get redirected to "/spots/new" with a form to populate a spot


### Reviews on spots

### Creating a review on a spot
* As a logged in user, I can add a review to a spot's detail page
 * if I am not the owner of the spot and logged in

### Updating a review on a spot
* As a logged in user, i want to update my reviews on a spot.

### Deleting a review on a spot
* As a logged in user, I can remove a review on a spot

### Reading a review on a spot
* As a logged in user, i can view my reviews on a spot


## User Profile 
* A newly registered user assumes an (empty) user profile with no spot on their page

### Update User Profile
* As a logged in user, by adding a spot to my profile, I can update or remove that spot by clicking on the "Manage Spots" link in the nav bar
* As a logged in user, removing a spot by clicking on the "Manage Spots" link in the nav bar will update my user profile with that spot removed