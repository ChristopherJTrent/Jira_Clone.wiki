* `API`
    * `/users` ⇥ `UserController`
        * `GET` ⇥ `#index` - user list (for search)
		* `POST` ⇥ `#create`
		* `/:id`
			* `GET` ⇥ `#show`
			* `PUT/PATCH` ⇥ `#update`
			* `DELETE` ⇥ `#delete`
	* `/session` ⇥ `SessionController`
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
	
	
	