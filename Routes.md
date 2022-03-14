## Frontend Routes
* '/'
* '/login'
* '/signup'
* '/discover'
* '/mybirder'

## Backend Routes
### User Auth
* '/api/csrf/restore' [get]
* '/api/session' [get, post, delete]
* '/api/users' [post]
### discover
* '/discover' [get]
* '/discover/:birdId' [get]
### sightings
* '/sightings' [get, post]
* '/sightings/sightingId' [update, delete]
### comments
* '/comments' [get, post]
* '/comments/commentId' [update, delete]
