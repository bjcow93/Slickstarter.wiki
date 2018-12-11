## Frontend Routes
### Main Components/Hierarchy:
* `Root`
  * `App`
    * `NavBar`
    * `Root`
    * `Footer`
### Routes and Rendered Components:
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `CreateUserForm`
* `/projects/:projectId`
  * `ProjectShow`
* `/categories/:categoryId`
  * `CategoryShow`
* `/categories` (explore)
  * `CategoriesIndex`
* `/projects/new`
  * `ProjectForm`
* `/projects/:projectId/edit`
  * `ProjectUpdate`
* `/projects/:projectId/rewards`
  * `RewardsIndex`
    * `RewardsIndexItem`
