# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information for specific user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
   + will be deprecated into a categories view after categories implementation
+ `GET /api/projects/:id` - returns project, returns all rewards associated with project, all categories
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - update a project
+ `DELETE /api/projects/:id` - remove a project

### `rewards`
+ `POST /api/rewards` - creates a reward
+ `DELETE /api/rewards` - deletes a reward

### `categories`
+ `GET /api/categories/` - returns all categories and 5 projects per category
+ `GET /api/categories/:id` - returns a category and 10 projects per category

---

## Frontend Routes
+ `/` - project list, homepage - will be categories view after implementation
+ `/login`
+ `/signup`
+ `/profile/:userId` - user profile
   + Note: create a project will be a modal that redirects to login if not signed in
+ `/projects/:projId` - project show page
+ `/projects/:projId/edit` - update a project
+ `/discover` - search filtered page - will show projects based on categories and/or search terms