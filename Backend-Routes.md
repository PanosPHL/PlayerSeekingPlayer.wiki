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
* PUT api/users/{id}/profile
  * Updates a user's profile information
* POST api/users/search
  * Returns a list of users based on the search criteria in the body of the request
* GET api/users/instruments/{id}
  * Returns a list of users who play a specific instrument
* GET api/users/styles/{id}
  * Returns a list of users who play a specific style of music
* GET api/users/{id}/bands
  * Returns all of the bands for a given user

## Bands

* GET api/bands/{id}
  * Returns information about a band based on their id
* POST api/bands
  * Creates instance of band
* POST api/bands/{id}/users/{id}
  * Extends an invitation to a user for a band
* PUT api/bands/{id}/users/{id}
  * Confirms the user either accepts or declines a band invitation