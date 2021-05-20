## Index
* ```GET /``` - populate all instruments

## Sessions
User authorization
* ```GET /api/session``` - get/restore current session
* ```POST /api/session``` - login user via credentials
* ```DELETE /api/session``` - logout user/clear session user

## Users
* ``` POST /api/users``` - signup/create new user
* ``` GET /api/users/:id/baps``` - get beaches and parks

## HomePage
* ```GET /api/baps``` - get all beaches and parks
* ```GET /api/baps/:id``` - get one beach and/or park
* ```POST /api/baps``` - create a new beach and/or park
* ```PUT /api/baps/:id``` - edit beach and/or park
* ```DELETE /api/baps/:id``` - delete a beach and/or park(including comments and ratings)
* ```POST /api/baps/:id/comment``` - create a new comment on a beach and/or park
