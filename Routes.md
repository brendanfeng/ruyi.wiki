## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information for specific user, including backed/followed projects
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns project, # of backers, # of follows, and all rewards associated with project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - update a project
+ `DELETE /api/projects/:id` - remove a project

### `rewards`
+ `POST /api/rewards` - creates a reward
+ `DELETE /api/rewards` - deletes a reward

## Frontend Routes
+ `/` - project list, separated by category
+ `/login`
   + dropdown from header
+ `/signup`
   + signup is a modal linked to in login dropdown
+ `/projects/:projId` - project show page
+ `/discover` - search filtered page - will show projects based on categories and/or search terms
+ `/projects/create` - create a project
+ `/projects/:projId/edit` - update a project

___________________________
# BONUS: Follows, Subcategories

## API Endpoints

### `follows`
+ `POST /api/rewards` - creates a reward
+ `DELETE /api/rewards` - deletes a reward

### `categories`
+ `GET /api/categories/` - returns all categories and 5 projects per category
+ `GET /api/categories/:id` - returns a category and 10 projects per category