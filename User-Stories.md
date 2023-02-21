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

## BLICKR

### Create a photo

* As a logged in user, I want to be able to upload a photo.
  * When I'm on any page there will be a button to upload a photo:
    * I can give the photo a title with a brief description of it as well as a location where the photo was taken..

### View photos

* As a logged in _or_ logged out user, I want to be able to view all photos.
  * When I'm on the `/explore` page:
    * I can view the all the photos posted by others and myself.
  * When I’m on the ‘/photos/:photoId’ page I will be able to see a big sized photo of the photo along with: name of photo, description, location + date  it was taken and all the comments of the photo

### Edit photo

* As a logged in user, I want to be able to edit my description by clicking an Edit button on the photo detail page (‘photos/:photoId’)

### Delete Photo

* As a logged in user, I want to be able to delete my photo on the ‘/photos/:photoId’ page by clicking a Delete button.


### Create a comment

* As a logged in user, I want to be able to post comments on photos.
  * When I'm on the `/photo/:photoId` page:
    * I can write and submit a comment on the photo.
      * So that I can share my thoughts on the photo.

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view all comments that the photo has.
  * When I'm on the `/photo/:photoId` page:
    * I can view the all the comments a photo has.
      * So that I can read and interact with the thoughts of others in the blickr community.

### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment anywhere that comment appears. Would generally also be on the ‘/photos/:photoId’ url as well.


### Deleting Comments

* As a logged in user, I want to be able to delete my comment on the photo (‘/photos/:photoId’) by clicking a Delete button associated with the comment.


