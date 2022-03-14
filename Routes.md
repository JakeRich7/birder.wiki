## Frontend Routes
* '/'
* '/login'
* '/signup'
* '/discover'
* '/mybirder'
* '/about'

## Backend Routes
### User Auth
* '/api/csrf/restore' [get]
* '/api/session' [get, post, delete]
* '/api/users' [post]
### Discover
* '/discover' [get]
* '/discover/:birdId' [get]
### Sightings
* '/sightings' [get, post]
* '/sightings/sightingId' [update, delete]
### Comments
* '/comments' [get, post]
* '/comments/commentId' [update, delete]
