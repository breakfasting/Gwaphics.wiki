`users`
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

`designs`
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

`elements`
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

`shapes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `type`            | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |
| `color`           | string        |                                |

`text`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `font_family`     | string        |                                |
| `font_size`       | integer       | not null                       |
| `font_weight`     | integer       | not null                       |
| `color`           | string        |                                |

`stock_photos`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `title`           | string        | not null, indexed              |
| `url`             | string        | not null                       |
| `width`           | float         | not null                       |
| `height`          | float         | not null                       |


`folders`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `owner_id`        | integer       | not null, indexed, foreign key |
| `name`            | string        | not null, indexed              |
| `public`          | boolean       | not null                       |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

`tags`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `name`            | string        | not null, indexed, unique      |

`design_tags`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `design_id`       | integer       | not null, indexed, foreign key |
| `tag_id`          | integer       | not null, indexed, foreign key |

`likes`
| column name       | datatype      | details                        |
| ------------- |:-------------:| -----:|
| `id`              | integer       | not null, primary key          |
| `user_id`         | integer       | not null, indexed, foreign key |
| `likeable_id`     | integer       | not null, indexed, foreign key |
| `likeable_type`   | string        | not null, indexed              |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

## TBD
undo history, crop images 