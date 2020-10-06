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
* PUT api/users/{id}/bio
  * Updates a user's biography
* PUT api/users/{id}/recordings
  * Updates a user's recordings on their profile
* PUT api/users/{id}/styles
  * Updates a user's styles on their profile
* PUT api/users/{id}/location
  * Updates a user's location on their profile
* PUT api/users/{id}/instruments
  * Updates a user's instruments that they play on their profile
* POST api/users/search
  * Returns a list of users based on the search criteria in the body of the request
* GET api/users/instruments/{id}
  * Returns a list of users who play a specific instrument
* GET api/users/styles/{id}
  * Returns a list of users who play a specific style of music
* GET api/users/{id}/bands
  * Returns all of the (public) bands for a given user

## Bands

* GET api/bands/{id}
  * Returns information about a band based on their id
* PUT api/bands/{id}/users/{id}
  * Adds a user to a band (extends and invitation AND accepts invitation)