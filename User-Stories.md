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
    * I would like the website to log me in upon successful completion of the login-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login-up form:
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

## Posts

### Create Post

* As a logged in user, I want to be able to post new Story Post.
  * When I'm on the `/new-post` page:
    * I can write and submit a new Post.
      * So that I can share a story with the whole world.

### Viewing Posts

* As a logged in user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the `/` page:
    * I can view the ten most recent Posts.
      * So that I can read and comment to Post.

* As a logged in user, I want to be able to view a specific Post and its associated Comments and Likes.
  * When I'm on the `/:id` page:
    * I can view the content of the Post, as well as the associated Comments and Likes.
      * So that I can read and interact with the Post and Comments.

### Updating Posts

* As a logged in user, I want to be able to edit my Post by clicking an Edit button associated with the Post anywhere that Post appears.
  * When I'm on the `/`, `/:id`, or `/profile/:id` pages:
    * I can click "Edit" to make permanent changes to my Posts.
      * So that I can fix any errors I made in my Posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my Post by clicking a Delete button associated with the Post anywhere that Post appears.
  * When I'm on the `/`, `/:id`, or `/profile/:id` pages:
    * I can click "Delete" to permanently delete my Post.
      * So that when I realize I don't want to Post that Story anymore, I can remove it.

## Comments

### Create Comments

* As a logged in user, I want to be able to create a Comment to a Post.
  * When I'm on the `/:id` page:
    * I can write and submit a new Comment.
      * So that I can reply to a Post with a Comment.

### Viewing Comments

* As a logged in user, I want to be able to view a specific Post and its associated Comment and Likes.
  * When I'm on the `/:id` page:
    * I can view the content of the Post, as well as the associated Comment and Likes are ordered by date, oldest being at the top.
      * So that I can read and interact with the Posts and Comments.

### Updating Comments

* As a logged in user, I want to be able to edit my Comments by clicking an Edit button associated with the Comments anywhere that Comment appears.
  * When I'm on the `/` or `/:id` pages:
    * I can click "Edit" to make permanent changes to Comments I have posted.
      * So that I can fix any errors I make in my Comments.

### Deleting Comments

* As a logged in user, I want to be able to delete my Comments by clicking a Delete button associated with the Comments anywhere that Comment appears.
  * When I'm on the `/` or `/:id` pages:
    * I can click "Delete" to permanently delete a Comment I have posted.
      * So that when I realize I don't want to Comment that Post anymore, I can remove what I wrote before.


## Photos

### Create Photo

* As a logged in user, I want to be able to create or add a Photo to my Post.
  * When I'm on the `/:id` page:
    * I can create a new Photo and add it to my Post.
      * So that the Post can have relevant Photo applied to it.

### Viewing Photo

* As a logged in user, I want to be able to view a specific Photos from a Post.
  * When I'm on the `/:id` page:
    * I can view the content of the Photo, as well as the associated Post.
      * So that I can read and interact with the Photo and Posts.

### Delete Photo

* As a logged in user, I want to be able to delete a Photo off of a Post.
  * When I'm on the `/:id` page:
    * I can view the Photo and remove it from the Post.

## Likes

### Create Likes

* As a logged in user, I want to be able to create a Likes on a Post.
  * When I'm on the `/:id` page:
    * I can create a Like on a Post.
      * So that I can Like a specific Post.

### Delete Likes

* As a logged in user, I want to be able to delete a Like off of a Post that I had previously Liked.
  * When I'm on the `/:id` page:
    * I can view the Like and remove it from the Post.
      * So that I can stop Liking that Post.
