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

- index on `username`
- index on `email`
- index on `session_token`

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
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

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
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## `backgrounds`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `bgable_id`       | integer       | not null, indexed, foreign key |
| `bgable_type`     | string        | not null, indexed              |

## `shapes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `type`            | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `color`           | string        |                                |

## `text`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `font_family`     | string        |                                |
| `font_size`       | integer       | not null                       |
| `font_weight`     | integer       | not null                       |
| `color`           | string        |                                |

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

## `stockphotos`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `description`     | string        |                                |
| `url`             | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |

## `uploaded_images`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `uploader_id`     | integer       | not null, indexed, foreign key |
| `url`             | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## `folders`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `name`            | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## `tags`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed, unique      |

## `design_tags`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `design_id`       | integer       | not null, indexed, foreign key |
| `tag_id`          | integer       | not null, indexed, foreign key |

## `likes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `likeable_id`     | integer       | not null, indexed, foreign key |
| `likeable_type`   | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## TBD
undo history(should be in front end?), crop images 