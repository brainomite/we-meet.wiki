# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `user`
+ `POST /api/user` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `groups`
+ `GET /api/groups` - returns relevant groups (filtered by `data`/`params`)
+ `GET /api/groups/:id` - returns a group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id` - edit a group
+ `DELETE /api/groups/:id` - remove a group

### `groupUsers`
+ `GET /api/groupUsers` - returns relevant groupUsers (filtered by `data`/`params`)
+ `GET /api/groupUsers/:id` - returns a groupUser
+ `POST /api/groupUsers` - creates a groupUser
+ `PATCH /api/groupUsers/:id` - edit a groupUser
+ `DELETE /api/groupUsers/:id` - remove a groupUser

### `events`
+ `GET /api/events` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/events/:id` - returns event
+ `POST /api/events` - creates a event
+ `PATCH /api/events/:id` - edit a event
+ `DELETE /api/events/:id` - remove a event

### `eventUsers`
+ `GET /api/eventUsers/:id` - returns a eventUser
+ `POST /api/eventUsers` - creates a eventUser
+ `PATCH /api/eventUsers/:id` - edit a eventUser
+ `DELETE /api/eventUsers/:id` - remove a eventUser

Note: user does not include a `GET` route because  relevant user data will be sent via groupUsers and eventUsers routes
Note: eventUsers does not include a `GET` route because  relevant user data will be sent via event routes
