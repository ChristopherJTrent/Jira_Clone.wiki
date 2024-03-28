### HTML routes
`/` -> serves the react frontend

### API routes
* `/api`
    * `/users` ⇥ `UserController`
        * `GET` ⇥ `#index` - user list (for search)
		* `POST` ⇥ `#create`
		* `/:id`
			* `GET` ⇥ `#show`
			* `PUT/PATCH` ⇥ `#update`
			* `DELETE` ⇥ `#delete`
	* `/session` ⇥ `SessionController`
                * `GET` ⇥ `#show` - refreshes a user's session
		* `POST` ⇥ `#create`
		* `DELETE` ⇥ `#delete`
	* `/projects` ⇥ `ProjectController`
		* `GET` ⇥ `#index`
		* `/:id`
			* `GET` ⇥ `#show`
			* `POST` ⇥ `#create`
			* `PUT/PATCH` ⇥ `#update`
			* `DELETE` ⇥ `#delete`
			* `/tasks` ⇥ `TaskController` - tasks don't make sense outside the context of a project
				* `GET` ⇥ `#index`
			* `/epics` ⇥ `EpicController` - listing epics is also meaningless outside of a project
				* `GET` ⇥ `#index`
	* `/epics` ⇥ `EpicController`
		* `POST` ⇥ `#create`
		* `/:id`
			* `PUT/PATCH` ⇥ `#update`
			* `DELETE` ⇥ `#delete`
	* `/tasks` ⇥ `TaskController`
		* `POST` ⇥ `#create`
		* `/:id`
			* `PUT/PATCH` ⇥ `#update`
			* `DELETE` ⇥ `#delete`
The only routes that permit unauthenticated access are `/api/users/*` and `/api/session/*`. All other routes require a user to be logged in.