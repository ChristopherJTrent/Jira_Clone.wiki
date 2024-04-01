Jira is a project management platform that allows users to organize their work into projects, epics, and tasks.

### 1. Hosting

### 2. New Account creation, login, and a guest/demo account

* Backend (1 day)
    * users can sign up for an account
    * users can log in and log out
    * a demo account (email: demo@example.com, password: 1Demonstration!) will be provided for showing the functionality of the site (This account will have minimal permissions)
* Frontend (2 days)
    * Users must log in in order to access any pages except '/'
    * Users are shown a login form when they press the "sign in" button
    * Users are shown a signup form when they press the "sign up" button
    * Users have a profile page that allows them to edit their information
         * This page will also allow them to Download and Delete their user information (Regulatory requirement - CA CCPA)
### 3. Projects (2 days)

* A logged-in user can create a project
* Logged-in users can join projects as collaborators
* Users can only see projects of which they are a member. 
### 4. Epics (3 days)

* A collaborator on a project can add an Epic to that project
* Epics act as groupings for smaller tasks inside a project
* Each project starts with an "Untagged" Epic that all tasks are assigned to if they don't have an explicit parent
* Epics will be displayed to the user as a "Kanban board", which is a 3-column layout that organizes tasks into "To-do", "In-Progress", and "Done" 
### 5. Tasks and Issues (3 days)

* A task can be assigned to a parent Epic to associate a smaller unit of work with a larger feature.
* An issue can be raised and attached to an Epic to denote a problem with existing functionality.
### 6. Notifications (3 days)

* When a user is invited to join a project as a collaborator, they will be sent an email. 
> N.B. This functionality is only available when the invitee is already a user of the site.
* When an issue is raised on an epic that a user is assigned to, that user will receive an email.
* Users can unsubscribe from email notifications
    * This can be done from the user profile page
    * Each email sent will also include a one-click unsubscribe link. (Reg. Req., see: CAN-SPAM act)
### 7. Production README (6 hours)