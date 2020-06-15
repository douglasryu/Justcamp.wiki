## BackEnd EndPoints
### Users
* POST /users - creates a new user
* POST /users/session - creates token to authenticate and login user

***
### Camps
* GET /camps - returns all campsites information
* GET /camps/:campId - returns campsite information

***
### Reservations
* POST /reservations/ - creates a new reservation
* GET /reservations/:userId - returns all reservations for a given user

***
### Reviews
* POST /reviews/ - creates a new review
* GET /reviews/:userId - returns all reviews for a given users
