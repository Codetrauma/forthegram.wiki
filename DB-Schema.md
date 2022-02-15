Link to Database: [dbdiagram]

# Users

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| username           | string    | not null, unique
| email              | string    | not null, unique      |
| hashed_password    | string    | not null              |
| first_name         | string    | not null              |
| last_name          | string    | not null              |
| profile_pic        | string    | not null              |

# Posts

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| user_id   | int | not null
| caption | text | |

# Post_likes

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| user_id | integer | not null |
| post_id | integer | not null |

# Photos

| column name        | data type | details               |
| ------------------ | --------- | --------------------- |
| id                 | integer   | not null, primary key |
| photo              | string    | not null              |
| post_id            | integer   | not null  |

[dbdiagram]: https://dbdiagram.io/d/61da17a8f8370f0a2ee712dc