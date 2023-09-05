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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` pages to allow me to visit the site as a guest without signing up.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page so that I can easily log out to keep my information secure.

## CapStones

### Create CapStone

* As a logged in user, I want to be able to create new capstones.
  * When I'm on the `/capstones/new` page:
    * I can fill out a form with the information to submit my capstone such as its name, capstone's logo/image, URL, github repo, what app I am cloning and the description

### Viewing CapStones

* As a logged in _or_ logged out user, I want to be able to view a selection of all CapStones
  * When I'm on the `/capstones` page:
    * I can view all of the capstones from within 6 months ago (freshest at the top, oldest a the bottom, organized by name).

* As a logged in _or_ logged out user, I want to be able to view a specific CapStone and its associated author and github links.
  * When I'm on the `/capstones/:capstoneId` page:
    * If I am the creator of the capstone, I can see the constructive criticism left from other users.

### Updating CapStones

* As a logged in user, I want to be able to edit my capstones by clicking an Edit button associated with the capstone 
  * When I'm on `/capstones/:capstonesId`:
    * I can click "Edit" to make permanent changes to the capstones I have posted.
      * So that I can fix any errors I make in my capstones listing or update any screenshot images of the site.

### Deleting CapStones

* As a logged in user, I want to be able to delete my CapStone by clicking a Delete button associated with the CapStone 
  * When I'm on `/capstones/:capstonesId`:
    * I can click "Delete" to permanently delete a capstone I have posted.
      * So that when I realize I shouldn't have publicly announced/released my capstone I can remove it

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new Reviews.
  * When I click on the URL for accessing the user's site, I should be prompted with if I want to leave a review:
    * I can fill out a form with the information to create a new review such as a description of the review
  * I also have an option to leave a review from clicking the 3 icons of the post in the upper right hand corner if I don't want to click the URL for security reasons

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews a restaurant has 
  * When I'm on the `/capstones/:capstonesId` page:
    * I should be able to see all the reviews for a given capstone, including their description and rating, and who it was made by

### Updating Reviews

* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the capstone
  * When I'm on the `/capstones/:capstonesId` my review should have an edit button that pops up a modal that includes a form that is prepopulated with the current information to be edited:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
      * So that I can fix any errors I make in my Review.

### Deleting Reviews

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the capstone
  * When I'm on the `/capstones/:capstonesId` my review should have an delete button that pops up a modal that includes a confirmation to make sure the user really wants to delete their review:
    * I can click "Delete" to permanently delete a Review I have posted.