## `users`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null
`email` | string | not null, indexed, unique
`session_token` | string | not null, indexed, unique
`password_digest` | string | not null

* index on email, session_token
* users have many projects
* users have many backings

## `categories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null, indexed

* index on name
* a category has many projects

## `projects`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | foreign key, not null, indexed
`description` | text | not null
`title` | string | not null, unique, indexed
`funding_goal` | integer | not null
`total_pledged` | integer | not null
`start_date` | datetime | not null
`end_date` | datetime | not null

* index on user_id, title
* projects belong to a user
* a project has many backings
* a project belongs to many categories
* a project has many rewards

## `projectsCategories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`project_id` | integer | foreign key, not null, indexed
`category_id` | integer | foreign key, not null, indexed

* index on project_id, category_id

## `backings`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | foreign, key, not null, indexed
`project_id` | integer | foreign key, not null, indexed
`pledge_amount` | integer | not null

* index on user_id, project_id
* backings belong to a user
* backings belong to a project

## `rewards`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`project_id` | integer | foreign key, not null, indexed
`required_pledge_amount` | integer | not null
`title` | string | not null
`description` | text | not null

* index on project_id
* a reward belongs to a project