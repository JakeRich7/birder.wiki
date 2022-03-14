Birder is a website for birdwatchers!

Very similar to, and modeled after websites 'ebird.org' and 'audubon.org'
(Not a clone, but inspired by).

## Required:

### User Authentication
 * Users can sign up, log in, and log out
 * Users can use a demo log in for trial use
 * Users can discover, but cannot add or edit sightings or comments without authentication

### Heroku
 * Hosting and full deployment on Heroku

## Features:
### 1. Discover Page & Individual Bird Species Page (Read Only)
 * Any user may use the discover feature, which displays all birds in our database
 * Any user may use visit an individual bird species page, which displays all data, including sightings and comments, of that specific type of bird 

### 2. Sightings (CRUD)
 * Logged in users can add sightings
 * Logged in users can update their sightings
 * Logged in users can delete their sightings
 * All users can view all sightings

### 3. Comments (CRUD)
 * Logged in users comment on other users sightings
 * Logged in users can update their comments
 * Logged in users can delete their comments
 * All users can view all comments

### 4. Search
 * Logged in user can search by name or by scientific name

### 5. Google Maps API
 * All users, when on an individual bird species page, can view a google map that has markers of all sightings of that bird species