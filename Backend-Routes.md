# Backend Routes
### `users`

* `GET /current`

* `POST /signup`

* `POST /login`

### `venues`

* `POST /`

* `GET /venues/:venue_id`
* `PUT /venues/:venue_id`
* `DELETE /venues/:venue_id`


### `comments`

* `GET /venues/:venue_id/comments`

* `GET /users/:user_id/comments`

* `POST /venues/:venue_id`

* `POST /users/:user_id/comments`

### `ratings`

* `GET /venues/:venue_id/ratings`

* `GET /users/:user_id/ratings`

* `POST /venues/:venue_id`

* `POST /users/:user_id`