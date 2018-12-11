## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users`
### `session`
* `POST /api/session`
* `DELETE /api/session`
### `projects`
* `GET /api/projects/:id`
* `POST /api/project`
* `PATCH /api/project/:id`
* `DELETE /api/project/:id`
### `categories`
* `GET /api/categories/:id`
### `backings`
* `POST /api/pledge`
* `PATCH /api/pledge/:id`
* `DELETE /api/pledge/:id`
### `rewards`
* `GET /api/projects/:id/rewards`
* `POST /api/projects/:id/rewards`
* `DELETE /api/projects/:id/rewards/:id`
* `PATCH /api/projects/:id/rewards/:id`
### `comments`
* `POST /api/projects/:id/comment`