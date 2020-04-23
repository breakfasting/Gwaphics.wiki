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
* (Refactor Schema do handle many to many, is `elements` the joins table?)
* (Shapes, text, uploaded_images, stock_images hava their own API)

### `likes`

* `POST /api/likes` - Add like to a stockphoto/public design(template)
* `DELETE /api/likes/:id` - Remove like

### `tags`

* `GET /api/tags?design` - Get available tags for templates
* `GET /api/tags?stockphoto` - Get available tags for stockphotos

### `tag_connections`

* `POST /api/designs/:design_id/tags` - Add a tag to design
* `DELETE /api/tags/:id` - Remove tag

### `folders`

* `GET /api/folders` - Get folders for currentUser

## QUESTIONS
do I store all static data(not available for CRUD) in the backend? 