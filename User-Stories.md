# User Stories

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a login page.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
      * Once logged in, I want to land on the '/feed' page to see my friends posts
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
* As unregistered user, I want to click a "create an account" link that directs me to the '/signup/ page


### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form page.
    * When I'm on the `/signup` page:
        * I will use a signup form presented on the '/signup' page.
        * When the page loads, I will see a form:
            * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
            * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
            * Once logged in, i want to land on the "/feed" page
            * I would also like an interactive demo of how the site works
        * When I enter invalid data on the sign-up form:
            * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
* As a registered and unauthorized user, I want to click a "log in" link that directs me to the '/login' page


### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user, with dummy cash to buy stocks.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged in user, I want to click an easy to find logout button via the navigation bar
  * While on any page of the site:
    * I can log out of my account and be redirected to the '/login' form page.
      * So that I can easily log out to keep my information secure.


## Search

### Create Search
* As a logged in user, I want to be able to search for an anime using the navigation bar
  * While on any page of the site:
      * I can search for an anime.

### View Search results
* As a logged in user, I want to view a list of anime aligned with my search
  * While in the search bar:
      * I can view about 5 anime aligned with my search.


## Anime Details
### View Anime Details
* As a logged in user, I can view a dedicated anime details page at '/details/:animeId"
    * While on an anime's id page:
        * I can read a description of the anime
        * I can see key anime details
        * I can view the anime's picture
        * Upon clicking the picture, i get redirected to the anime's 'My Anime List' page


### Comments on posts

### Creating a comment on a post
* As a logged in user, I can add a comment to my friends post

### Updating a comment on a post
* As a logged in user, i want to update my comments on a friends post at '/feed/:commentId'

### Deleting a comment on a post
* As a logged in user, I can remove a comment on a friends post '/feed/:commentId'

### Reading a comment on a post
* As a logged in user, i can view my comments on a friends post at '/feed/:commentId'


## Watchlist

### Creating a watchlist
* As a logged in user, I can create a watchlist from the users profile page.

### Reading a watchlist
* As a logged in user, I can view anime on a watchlist from the users profile page or a friends profile page.

### Updating a watchlist
* As a logged in user, I can add/remove anime on a watchlist from the anime's detail page or a friends post.

### Deleting a watchlist
* As a logged in user, I can remove a watchlist from the users profile page.


## User Profile 
* A newly registered user assumes an (empty) user profile with no anime on their page or watchlist

### Follow/Unfollow a user
* A logged in user can follow/unfollow a user


### Update User Profile
* As a logged in user, by adding anime to my watchlist, a post for each gets added with comments and likes
* As a logged in user, removing an anime from my watchlist will update my user profile with that anime removed

### View User Profile
* As a logged in user, my followers/following/post amount shows
* As a logged in user, I can update my profile picture
* As a logged in user, I can view my friends profile/watchlist

### Delete User Profile
* As a logged in user, my account is deleted once I delete my account via navigation