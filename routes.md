# Routes


###INCOMPLETE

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
+ `DELETE /api/steps/:id - deletes a step

### `comments`
+ `GET /api/comments` - returns all or relevant comments (filtered by `data`/`params`)
+ `POST /api/comments` - create a comment
+ `DELETE /api/comments/:id` - delete a comment

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - chirp feed, homepage
+ `/users/:userId` - user profile
+ `/chirps/new` - create a chirp
+ `/chirps/:chirpId` - chirp show
+ `/chirps/:chirpId/edit` - update a chirp