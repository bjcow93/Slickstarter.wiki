## `Users`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null
`email` | string | not null, unique
`session token` | string | not null, unique
`password digest` | string | not null

## `Categories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null
`category_id` | integer | 

## `Projects`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | not null
`description` | text | not null
`title` | string | not null, unique
`category_id` | string | not null
`funding goal` | integer | not null
`total pledged` | integer | not null
`end_date` | datetime | not null

## `Projects-Categories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`projectId` | integer |
`categoryId` | integer |

## `Backings`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | not null
`project_id` | integer | not null
`pledge_amount` | integer | not null
`reward_id` | integer | not null

## `Rewards`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`project_id` | integer | not null
`require_pledge_amount` | integer | not null
`title` | string | not null
`description` | text | not null

## `Comments`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`user_id` | integer | not null
`project_id` | integer | not null
`body` | text | not null
