```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "ChristopherJTrent",
                email: "ChristopherJTrent@outlook.com"
            },
            2: {
                id: 2,
                username: "DarrenEid",
                email: "DarrenEid@appacademy.io"
            },
            3: {
                id: 3,
                username: "AyceLacap",
                email: "aycelacap@appacademy.io"
            }
        },
        projects: {
            1: {
                id: 1,
                title: "Jira Clone",
                description: "How very recursive.",
                ownerId: 1 
            },
            2: {
                id: 2,
                title: "Pokedex",
                description: "Stores information about your collection",
                ownerId: 2
            },
            3: {
                id: 3,
                title: "Magian Tools",
                description: "Allows you to share your FF11 gearsets",
                ownerId: 1
            }
        },
        epics: {
            1: {
                id: 1,
                title: "Complete MVP docs",
                description: "Minimum viable product documentation is required to begin the project.",
                projectId: 1 
            },
            2: {
                id: 2,
                title: "Learn Elixir",
                description: "Phoenix, the web framework being used for this project, uses the Elixir language",
                projectId: 3
            },
            3: {
                id: 3,
                title: "Implement Gen2",
                description: "The pokedex only supports gen1 right now.",
                projectId: 2
            }
        },
        tasks: {
            1: {
                id: 1,
                title: "Frontend Routes and Components",
                description: "Write a design document detailing the frontend routing and display",
                type: "task",
                status: "in_progress",
                parentId: 1,
                parentType: "epic"
            },
            2: {
                id: 2,
                title: "auth",
                description: "auth/signup, auth/login",
                type: "checklist_item",
                status: "todo",
                parentId: 1,
                parentType: "task"
            },
            3: {
                id: 3,
                title: "user",
                description: "/:username, /:username/:projectName",
                type: "checklist_item",
                status: "todo",
                parentId: 1,
                parentType: "task" 
            },
        }
    },
    ui: {
        projectId: 1
    },
    errors: {
        login: {}
    },
    session: {currentUserId: 1}
}
```