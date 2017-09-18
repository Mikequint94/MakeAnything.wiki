# Routes

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the specific user's information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - logs in a user
+ `DELETE /api/session` - logs out a user

### `projects`
+ `GET /api/projects` - returns all or relevant projects (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns single project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project

### `steps`
+ `GET /api/steps` - returns all or relevant steps (filtered by `data`/`params`)
+ `POST /api/steps` - creates a step
+ `PATCH /api/steps/:id` - edits a step
+ `DELETE /api/steps/:id` - deletes a step

### `comments`
+ `GET /api/comments` - returns all or relevant comments (filtered by `data`/`params`)
+ `POST /api/comments` - create a comment
+ `DELETE /api/comments/:id` - delete a comment

---

## Frontend Routes
+ `/login` - login page
+ `/signup` - signup page
+ `/` - project feed, homepage
+ `/explore/:search_query` - search page
+ `/member/:username` - user profile
+ `/projects/new` - create a project
+ `/projects/:project_name` - project show
+ `/projects/:project_name/edit` - edit a project