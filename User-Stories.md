# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up modal.
  * When I'm on the `/login` page:
    * I would like to be able to click a 'sign up' button to render the sign up modal form.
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the '/login' page.

## Profiles

### Create a Profile 

* As a logged in user, I want to be able to post information on my profile page.
  * When I'm on the `/profile/current` page:
    * I can add images and text to customize my page.

### Viewing Profiles

* As a logged in user, I want to be able to view other users' profiles.
  * When I'm on the `/profiles` page:
    * I can search a list of other users' profiles.
      * I can also send a friend request to other users.

* As a logged in user, I want to be able to view a specific profile.
  * When I'm on the `/profiles/:id` page:
    * I can view the content of the profile.

### Updating profiles

* As a logged in user, I want to be able to edit my profile by clicking an Edit button.
  * When I'm on the `/locations/current` page:
    * I can click "Edit" to make permanent changes to my profile.

### Deleting Profiles

* As a logged in user, I want to be able to delete my profile by clicking a Delete button.
  * When I'm on the `/profiles/current` page:
    * I can click "Delete" to permanently delete my profile.

## Posts

### Create Posts

* As a logged in user, I want to be able to post new content (images and text).
  * When I'm on the `/posts/new` page:
    * I can create a new post that people can comment on and like.

### Viewing posts

* As a logged in user, I want to be able to view a selection of the most recently posted posts.
  * When I'm on the `/posts` page:
    * I can comment on and like posts.

### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the posts anywhere that post appears.
  * When I'm on the `/posts` or `/posts/:id` page:
    * I can click "Edit" to make permanent changes to posts I have posted.
      * So that I can fix any errors I make in my events.

### Deleting posts

* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
  * When I'm on the `/posts` or `/posts/:id` page:
    * I can click "Delete" to permanently delete a post I have posted (and associated comments).
 
## Events

### Create events
* As a logged in user, I want to be able to post new events.
  * When I'm on the '/events/new' page:
    *I can create new events that people can rsvp to.

### Viewing events
* As a logged in user, I want to be able to view all events.
  * When I'm on the /events page:
    * I can search the events by event title and date.

* As a logged in user, I want to be able to view a specific event and its associated information.
  * When I'm on the /events/:id page:
    * I can view the content of the event, as well as the number of associated users rsvp'd.

### Updating Events
* As a logged in user, I want to be able to edit my events by clicking an Edit button associated with the event.
  * When I'm on the /events/:id or events/current page:
   * I can click "Edit" to make permanent changes to events I have posted.

### Deleting Locations
* As a logged in user, I want to be able to delete my events by clicking a Delete button associated with the event anywhere that event appears.
  * When I'm on the /events, /events/:id or /events/current pages:
   * I can click "Delete" to permanently delete an event I have posted (and associated rsvp's)