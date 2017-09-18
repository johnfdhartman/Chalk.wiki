## API Routes
### `user` + `users`
* `GET /api/user/:id` returns specified user and lesson thumbnails
* `GET /api/users` returns users specified by `params`
* `POST /api/users` creates new user

### `lesson` + `lessons`
* `GET /api/lessons` returns lesson thumbnails specified by params
* `GET /api/lesson/:id` returns lesson and all rendering data
* `POST /api/lessons` saves new lesson to database
* `DELETE /api/lesson/:id` deletes a lesson

## Frontend Routes
* `/#/` displays the frontpage
* `/#/user/:id` shows the relevant user's profile
* `/#/all` displays the index page
* `/#/create` displays the create whiteboard
* `/#/lesson` displays the viewing whiteboard