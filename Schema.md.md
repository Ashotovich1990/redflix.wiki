## users
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique, indexed      |

## movies
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null, unique, indexed      |
| `description`     | text      | not null,                      |
| `year`            | integer   | not null,                      |
| `maturity_rating` | string    | not null,                      |

## actors 
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null,                      |

## actors 
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `name`            | string    | not null,                      |


## castings
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `movie_id`        | integer   | not null, foreign key, indexed |
| `actor_id`        | integer   | not null, foreign key, indexed |


## user-movies-watchlist
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `movie_id`        | integer   | not null, foreign key, indexed |
| `user_id`         | integer   | not null, foreign key, indexed |

## movies_by_genres 

| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `movie_id`        | integer   | not null, foreign key, indexed |
| `genre_id`        | integer   | not null, foreign key, indexed |


## comments
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`            | text      | not null, not null             |
| `user_id`         | integer   | not null, foreign key, indexed |
| `movie_id`        | integer   | not null, foreign key, indexed |
