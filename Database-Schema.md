# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null pg_trgm index         |
| `img_url`            | string    | not null                       |
| `description`        | text      | not null                       |
| `story`              | text      | not null                       |
| `category`           | text      | not null pg_trgm index         |
| `goal`               | integer   | not null                       |
| `pledged_amount`     | integer   | not null, default: 0           |
| `public`             | boolean   | not null, default: false       | 
| `creator_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`  

## `backings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `project_id`      | integer   | not null, indexed, foreign key |
| `reward_id`       | integer   | indexed, foreign key           |
| `pledge_amount`   | integer   | not null, default: 0)          |              
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `project_id` references `projects`  
+ `reward_id` references `rewards`
+ index on `[:user_id, :reward_id], unique: true`

## `rewards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `requirement`     | integer   | not null, default: 0           |
| `description`     | text      | not null                       |
| `project_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`
______________________________________________________________________________
# BONUS: Subcategories, Follows
______________________________________________________________________________
## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `follower_id`     | integer   | not null, indexed, foreign key |
| `project_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`
+ `follower_id` references `users`

## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `supercategory_id`| integer   | indexed, foreign key           |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `supercategory_id` references `categories`

## `categorizings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `category_id`     | integer   | not null, indexed, foreign key |
| `project_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`
+ `category_id` references `categories`