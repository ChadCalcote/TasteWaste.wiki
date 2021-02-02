# Schema for PostgresQL using SQLAlchemy ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string(40)    | not null, unique          |
| `email`           | string(255)    | not null, unique          |
| `photo`       | string(1000)    |          |
| `zip_code`        | string(10)    | not null          |
| `hashed_password` | string(255)    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- unique constraint on `username`
- unique constraint on `email`
- SQLAlchemy `Restaurants` `relationship` via `Reviews` table
- SQLAlchemy `Reviews` `relationship`
  
## `Restaurants`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`         | string(100)    | not null, unique               |
| `description`        | text      | not null                       |
| `photo`       | string(1000)    |           |
| `address`               | string(50)    | not null                       |
| `city`               | string(50)    | not null                       |
| `state`              | string(30)    | not null                       |
| `zip_code`           | integer   |                        |

| `long`           | integer   | not null                       |
| `lat`           | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

- unique constraint on `name`
- SQLAlchemy `Users` `relationship` via `Reviews` table
- SQLAlchemy `Reviews` `relationship`
  
## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`               | integer   | not null, foreign key         |
| `restaurant_id`               | integer   | not null, foreign key         |
| `body`     | text      | not null                       |
| `rating`         | integer   | not null           |
| `bags`         | boolean   | defaultValue=false             |
| `utensils`         | boolean   | defaultValue=false             |
| `napkins`         | boolean   | defaultValue=false             |
| `cups`         | boolean   | defaultValue=false             |
| `bowls`         | boolean   | defaultValue=false             |
| `straws`         | boolean   | defaultValue=false             |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `user_id` references `Users` table as a `foreign key`
- `restaurant_id` references `Restaurants` table as a `foreign key`
- SQLAlchemy `Users` `relationship`
- SQLAlchemy `Restaurants` `relationship`

## `Visual Representation of Schema`
![Database Schema Visual](<img src="https://raw.githubusercontent.com/ChadCalcote/DenVeg/main/react-app/src/resources/db.png"/>)
