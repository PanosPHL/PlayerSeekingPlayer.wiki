# Backend Routes

## Session

* PUT api/session
  * Logs in a user
* DELETE api/session
  * Logs out user

## Users

* GET api/users/{id}
  * Returns a user and their profile information based on their id
* POST api/users
  * Signs up a new user
* PUT api/users/{id}
  * Updates profile information about a user
* GET api/users/instruments/{id}
  * Returns a list of users who play a specific instrument
* GET api/users/styles/{id}
  * Returns a list of users who play a specific style of music

## Bands

* GET api/bands/{id}
  * Returns information about a band based on their id
* PUT api/bands/{id}/users/{id}
  * Adds a user to a band (extends and invitation AND accepts invitation)