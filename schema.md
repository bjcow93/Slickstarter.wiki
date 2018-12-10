## `Users`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`username` | string | not null, unique
`email` | string | not null, unique
`image_url` | string |
`about` | text | 
`session token` | string | not null, unique
`password digest` | string | not null

## `Projects`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`title` | string | not null, unique

## `Backings`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | not null
`project_id` | integer | not null
`pledge_amount` | integer | not null

## `Rewards`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`project_id` | integer | not null
`amount` | integer | not null

## `Comments`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | not null
`project_id` | integer | not null
`body` | text | not null
