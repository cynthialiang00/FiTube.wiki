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

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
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
    * I can log out of my account and be redirected to the home page displaying all videos.
      * So that I can easily log out to keep my information secure.

## FiTube: Videos

### Create Videos
* As a logged in user, I can upload new videos.
    * From the navigation bar I can click a button that says "Create" that opens up a modal
        * the modal allows me to upload my videos and fill out the fields that describe my video
         * so that I can share my videos with the web

### View Videos
* As a logged in _or_ logged out user, I can view a home page of everyone's videos, as well as view a specific video and its details
    * When I'm on the `/` page: I can see links to every video with their thumbnail, title, creator, views, and timestamp of creation
    * When I'm on the `/videos/:videoId` page: I can see the specific video, title, views, creation date, description, likes/dislikes of the video
        * I can watch the video through a video player and play, pause on demand
        * I can see other videos on the right side of the page in the same format as the home page


### Edit Videos
* As a logged in user, I can edit my videos
    * When I'm on the `/manage` page I can see all my videos with their thumbnail, title, description, views, number of comments, and likes/dislikes
        * When I click on the video I am directed to a `/manage/:videoId` page where I can edit the details of my video
* I cannot manage or edit any other user's videos

### Delete Videos
* As a logged in user, I can delete my videos
    * When I'm on the `/manage` page I can see all my videos with their thumbnail, title, description, views, number of comments, and likes/dislikes
        * When I click on the "Delete forever" button next to the video I want to delete I can delete my video
        * A modal will pop up with confirmation that I want to delete that video

### Video Likes/Dislikes
* As a logged in _or_ logged out user, I can see how many likes/dislikes are associated with a video

* As a logged in user, I can add to (only 1 of) the likes/dislikes of a video not my own

* As a logged in user, I can delete to (only 1 of) the likes/dislikes of a video not my own

## FiTube: Comments

### Create Comment
* As a logged in user, I can post comments on videos.
    * When I'm on the `/videos/:videoId` page, under the video details, I can add a public comment to the comment section.


### View Comments
* As a logged in _or_ logged out user, I can view all the comments for each video
    * When I'm on the `/videos/:videoId` page: I can see the comments for that video
        * I can see the comments for the video, ordered by latest at the top


### Edit Comments
* As a logged in user, I can edit my comments
    * When I'm on the `/videos/:videoId` page: I can edit my comments

### Delete Videos
* As a logged in user, I can delete my comments
    * When I'm on the `/videos/:videoId` page: I can delete my comments

### Comment Likes/Dislikes
* As a logged in _or_ logged out user, I can see how many likes/dislikes are associated with a comment

* As a logged in user, I can add to (only 1 of) the likes/dislikes of a comment not my own

* As a logged in user, I can delete to (only 1 of) the likes/dislikes of a comment not my own