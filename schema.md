# Postgres Database Schema
## `users`
|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed(unique)|
|`email`|string|not null, indexed(unique)|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed(unique)|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `projects`
|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed|
|`description`|string||
|`owner_id`|integer|not null, foreign_key|
* A project title is unique in the scope of its owner. I.E. An owner can't make two projects with the same name.  
    This will be implemented as `t.index [:title, :owner_id], unique: true`
* `owner_id` is a foreign key to `users`

## `epics`
|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed|
|`description`|string||
|`project_id`|integer|not null, foreign_key|
* An epic's title is unique within the scope of its project.
* `project_id` is a foreign key to `projects`
## `tasks`
|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`description`|string||
|`status`|`(todo|in_progress\|complete)`|not null, default(false)|
|`type`|string|not null|
|`parent`|reference|not null, polymorphic|

* type must be (`issue`|`task`|`checklist_item`)
* title is unique within the scope of its epic
* `parent` is a polymorphic foreign key that points to either an `epic` or another `task`
    * When pointing to an `epic`, it represents that this object is either a task or an issue
    * when pointing to a `task`, it means that this object represents a sub-task

## `memberships`
|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`member_id`|integer|not null, foreign key|
|`project_id`|integer|not null, foreign key|

* `member_id` is a foreign key pointing to `users`
* `project_id` is a foreign key pointing to `projects`

## `active_registrations`
|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`email`|string|not null|
|`registration_token`|string|not null, unique|

* registration_token is a randomly generated string that acts to verify a user's email address.