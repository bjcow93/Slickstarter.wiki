## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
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
* `GET /api/categories`
### `backings`
* `POST /api/pledge`
* `PATCH /api/pledge/:id`
* `DELETE /api/pledge/:id`
### `rewards`
* `GET /api/projects/:project_id/rewards`
* `POST /api/projects/:project_id/rewards`
* `DELETE /api/projects/:project_id/rewards/:id`