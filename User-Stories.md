## Home
* Any user may visit the home/splash page '/'.

## USERS
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for a user account via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful submission of the signup form.
      * So that I can then use the websites full functionality as an authenticated user.
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except for my password).
        * So that I can try again without needing to refill the entire form

### Login
* As a registered and unauthorized user, I want to be able to log into the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful submission of the log-in form.
      * So that I can then use the websites full functionality as an authenticated user.
    * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except for my password).
        * So that I can try again without needing to refill the entire form

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button labeled 'Demo User' that when clicked will log me in as a demo user
  * So that I can test the website's features and functionality quickly, without needing to enter credentials

### Log Out
* As a logged in user, I want to log out via an easy to find log out button located on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page
      * So that I can easily log out and keep my information secure

## Discover
_**Read**_
* All users may visit website and view birds, bird descriptions, and sightings of these birds
### Search
* All users may search, to immediately filter bird by name or scientific name
  * So that the user can have an quick, and smooth user experience
### Maps
* When on the /discover/:birdId page:
  * Users can see a google map, with all sightings of birds being marked on the map

## MyBirder
* As a logged in user, I want to have access to a 'mybirder' button on the navigation bar, that will redirect me to the URL '/mybirder'
  * So that I may see bird sighting posts, and all comments associated with my sightings
  * And update, and delete bird sighting posts associated with my userId

### Sightings
_**Create**_
* As a logged in user:
  * I would like to be able to add bird sightings, when on the '/discover/:birdId' page
    * So that others may see and comment on my sightings

_**Read**_
* Any user may see all sightings from all users, when on the discover page
* Authenticated users may also see all of their own sightings when on the '/mybirder' page

_**Update**_
* As a logged in user:
  * I would like to be able to update my bird sightings, when on the '/mybirder' page OR when on the '/discover/:birdId' page
    * So that I can have more control over the contents of my sightings

_**Delete**_
* As a logged in user:
  * I would like to be able to delete my sightings, when on the '/mybirder' page OR when on the '/discover/:birdId' page
    * So that I can have more control over the all of my sightings

### Comments
_**Create**_
* As a logged in user:
  * I would like to be able comment on others users sightings, when on the '/discover/:birdId' page
    * So that this website can have a stronger feel of community

_**Read**_
* Any user may see all comments from all sightings, when on the '/discover/:birdId' page

_**Update**_
* As a logged in user:
  * I would like to be able to update my comments, when on the '/discover/:birdId' page
    * So that I can have more control over the contents of my comments

_**Delete**_
* As a logged in user:
  * I would like to be able to delete my comments, when on the '/discover/:birdId' page
    * So that I can remove comments that I later would like to retract or simply discard

## About
* Any user may visit the about page '/about'
  * So that they may learn about the birder!
  * Also so that they may be able to access links to my github and linkedIn