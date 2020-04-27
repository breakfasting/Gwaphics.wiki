## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - Sign up

### `Session`

* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out

### `designs`

* `GET /api/designs` - Get designs for currentUser/folder/publicTemplates
* `GET /api/designs/:id` - Get specific design for Editor
* `POST /api/designs` - Create a new design
* `PATCH /api/designs/:id` - Update design or design meta data (does update include elements on the design?)
* `DELETE /api/designs/:id` - Remove specific design

### `elements`

* `GET /api/designs/:design_id/elements` - Get all elements on this design
* `GET /api/elements/:id` - Get all properties on the element (joins)
* `POST /api/elements` - Create an element (could it post to mutilple tables with one controller?)
* `PATCH /api/elements/:id` - Update an element
* `DELETE /api/elements/:id` - Delete an element

### `likes`

* `POST /api/likes` - Add like to a stockphoto/public design(template)
* `DELETE /api/likes/:id` - Remove like

### `tags`

* `GET /api/tags?design` - Get available tags for templates
* `GET /api/tags?stockphoto` - Get available tags for stockphotos

### `tag_connections`

* `POST /api/tags` - Add tag to a design
* `DELETE /api/tags/:id` - Remove tag

### `folders`

* `GET /api/folders` - Get folders for currentUser
* `POST /api/folders` - Create a new folder
* `PATCH /api/folders/:id` - Rename a folder
* `DELETE /api/folders/:id` - Remove folder
