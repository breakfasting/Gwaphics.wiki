# Database Schema

## `users`
| column name       | datatype      | details                   |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `session_token`   | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* has one `avatar` association from `ActiveStorage`

## `designs`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `folder_id`       | integer       | not null, indexed, foreign key |
| `title`           | string        | not null                       |
| `description`     | string        |                                |
| `public`          | boolean       | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `bgable_id`       | integer       | not null, indexed, foreign key |
| `bgable_type`     | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* index on `[title, user_id], unique: true`
* `backgrounds` will reference both `images` and `shapes` via `bgable_id` and `bgable_type`
* has one `thumbnail` association from `ActiveStorage`

## `elements`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `design_id`       | integer       | not null, indexed, foreign key |
| `elementable_id`  | integer       | not null, indexed, foreign key |
| `elementable_type`| string        | not null, indexed              |
| `pos_x`           | float         | not null                       |
| `pos_y`           | float         | not null                       |
| `z_index`         | integer       | not null                       |
| `transparency`    | integer       | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |


* `elements` will reference `backgrounds`, `shapes`, `text` and `images` via `elementable_id` and `elementable_type`

## `shapes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `type`            | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `color`           | string        |                                |

* has one `thumbnail` association from `ActiveStorage`

## `text`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `font_family`     | string        |                                |
| `font_size`       | integer       | not null                       |
| `font_weight`     | integer       | not null                       |
| `color`           | string        |                                |

* has one `thumbnail` association from `ActiveStorage`

## `images`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `imageable_id`    | integer       | not null, indexed, foreign key |
| `imageable_type`  | string        | not null, indexed              |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `crop_top`        | float         |                                |
| `crop_bottom`     | float         |                                |
| `crop_left`       | float         |                                |
| `crop_right`      | float         |                                |

* `images` will reference both `stock_photos` and `uploaded_images` via `imageable_id` and `imageable_type`

## `stockphotos`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `description`     | string        |                                |
| `thumb_url`       | string        | not null                       |
| `url`             | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |

## `uploaded_images`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `uploader_id`     | integer       | not null, indexed, foreign key |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `uploader_id` references `users`
* index on `[title, uploader_id], unique: true`
* has one `image` association from `ActiveStorage`
* has one `thumbnail` association from `ActiveStorage`

## `folders`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `name`            | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `owner_id` references `users`

## `tags`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed, unique      |
| `design`          | boolean       | not null                       |

## `tag_connections`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `tag_id`          | integer       | not null, indexed, foreign key |
| `taggable_id`     | integer       | not null, indexed, foreign key |
| `taggable_type`   | string        | not null, indexed              |

* index on `[tag_id, taggable_id, taggable_type], unique: true`
* `tag_connections` will reference both `designs` and `stockphotos` via `taggable_id` and `taggable_type`

## `likes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `likeable_id`     | integer       | not null, indexed, foreign key |
| `likeable_type`   | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

* `likes` will reference both `stock_photos` and `designs` via `likeable_id` and `likeable_type`
* index on `[user_id, likeable_id, likeable_type], unique: true`

## TBD
undo history(should be in front end?), how would I associate Active Storage