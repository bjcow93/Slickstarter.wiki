## `users`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null
`email` | string | not null, unique
`sessionToken` | string | not null, unique
`passwordDigest` | string | not null

## `categories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`name` | string | not null

## `projects`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`userId` | integer | not null
`description` | text | not null
`title` | string | not null, unique
`fundingGoal` | integer | not null
`totalPledged` | integer | not null
`startDate` | datetime | not null
`endDate` | datetime | not null

## `projectsCategories`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`projectId` | integer |
`categoryId` | integer |

## `backings`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`userId` | integer | not null
`projectId` | integer | not null
`pledgeAmount` | integer | not null
`rewardId` | integer | not null

## `rewards`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`projectId` | integer | not null
`requiredPledgeAmount` | integer | not null
`title` | string | not null
`description` | text | not null

## `comments`
column name | data type | details
----------|-----------|-----------
`id` | integer | primary key
`userId` | integer | not null
`projectId` | integer | not null
`body` | text | not null
