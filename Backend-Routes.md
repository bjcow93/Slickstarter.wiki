## HTML
`GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` (create new user)
### `session`
* `POST /api/session` (login)
* `DELETE /api/session` (logout)
### `projects`
* `GET /api/projects/:id` (project show page)
* `POST /api/projects` (create new project)
* `PATCH /api/projects/:id` (update project)
* `DELETE /api/projects/:id` (delete project)
### `categories`
* `GET /api/categories/:id` (category show page - shows projects for the given category)
* `GET /api/categories` (category index page)
### `backings`
* `POST /api/backings` (create new backing)
* `DELETE /api/backings/:id` (cancel/delete a backing)
### `rewards`
* `GET /api/projects/:project_id/rewards` (shows all rewards for a given project)
* `POST /api/projects/:project_id/rewards` (create a new reward)
* `DELETE /api/projects/:project_id/rewards/:id` (delete a reward)