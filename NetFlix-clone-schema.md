## users
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## movies
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null, unique, indexed      |
| `description`     | text      | not null, not null             |
| `image`           | ???       | not null,                      |
| `video`           | ???       | not null,                      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## genres
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null, unique, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## user-movies-watchlist
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `movie_id`        | integer   | not null, foreign key          |
| `user_id`         | integer   | not null, foreign key          |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## movies_by_genres 

| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `movie_id`        | integer   | not null, foreign key          |
| `genre_id`        | integer   | not null, foreign key          |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## comments
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`            | text      | not null, not null             |
| `user_id`         | integer   | not null, foreign key          |
| `movie_id`        | integer   | not null, foreign key          |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


